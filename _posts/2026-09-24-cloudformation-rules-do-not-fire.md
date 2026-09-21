---
layout: post
title: "I put ten invalid parameters into a guarded CloudFormation template. All ten were accepted."
date: 2026-09-24
description: "The Rules section passes cfn-lint, passes validate-template, and enforces nothing on a plain CreateStack. Here is the measurement, with the control that proves the check could have caught it."
---

I had four CloudFormation templates with a `Rules:` block. Assertions on the parameters —
no `$Latest` for a version pin, no empty certificate ARN, no break-glass SSH from
`0.0.0.0/0`. They passed `cfn-lint`. They passed `aws cloudformation validate-template`.

Then I tried to break them on purpose, which is the only way to find out whether a guard
is a guard.

**Ten probes with deliberately invalid parameters. All ten created the stack.**

`$Latest`. `$Default`. An empty OIDC environment. An empty certificate ARN. An empty
hostname list. SSH open to the entire internet. Every one accepted, stack created,
exit 0.

## The part that makes it a finding rather than a bad afternoon

The controls were indistinguishable from the failures.

That is the tell, and it's the only reason I trust this result. If I had only run the ten
bad inputs and watched them succeed, the honest conclusion would have been "something in
my test setup is wrong" — which, four separate times in the same week, it had been. A CLI
parse error, a duplicate stack name, a diagnostic I'd thrown away. Each one produced a
result that looked exactly like a finding.

So the question is never "did the bad input get rejected." It's **"can this experiment
tell the difference between a working guard and a broken instrument?"** Here it could,
and the answer was that `Rules:` never fired at all.

## Why

AWS documents it, in a sentence that is easy to read past:

> assertions are evaluated when a **provisioned product** is created or updated

"Provisioned product" is Service Catalog vocabulary. `Rules:` is a Service Catalog feature
that lives in the CloudFormation template schema. Call `CreateStack` directly and nothing
evaluates it. Nothing errors either — that's the problem. An unenforced guard and an
enforced guard that passes look identical from the outside.

If you are using `Rules:` for guardrails outside Service Catalog, you do not have
guardrails. You have a comment with unusual syntax.

## What actually works

Parameter-level constraints. Same templates, real enforcement, measured the same way:

| parameter value | constraint | result |
|---|---|---|
| `$Latest` / `$Default` | `AllowedPattern: '^[0-9]+$'` | **REFUSED** — "failed to satisfy constraint" |
| `1` | same | **ACCEPTED** — the control |
| `''` | `MinLength: 1` | **REFUSED** — "must contain at least 1 character" |

`AllowedPattern` also works on `CommaDelimitedList`, which I assumed it wouldn't and
checked anyway. An empty member is refused with *"Each value of parameter … failed to
satisfy constraint."*

To reject `0.0.0.0/0` without regex lookahead, require a first octet of 1–255:

```
^([1-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.([0-9]{1,3}\.){2}[0-9]{1,3}/([0-9]|[1-2][0-9]|3[0-2])$
```

## A second thing fell out of this

While fixing the templates I hit the inverse failure:

```
cfn-lint                                  -> exit 0, zero output
aws cloudformation validate-template      -> Template format error:
    Following functions are not supported in the Rules block: [Fn::Join]
```

**The linter is not the oracle. The service is.** `cfn-lint` returned a clean exit on a
template CloudFormation itself rejects. Worth knowing which intrinsics are legal in
`Rules` if you use it at all: `And`, `Contains`, `EachMemberEquals`, `EachMemberIn`,
`Equals`, `If`, `Not`, `Or`, `RefAll`, `ValueOf`, `ValueOfAll`, `Ref`. Not `Fn::Join`,
not `Fn::Sub`, not `Fn::Select`.

## The Terraform equivalent, since I checked that too

Not all three of Terraform's assertion mechanisms do the same job, and the difference
matters:

| | when it runs | on failure |
|---|---|---|
| `validation` on a variable | before anything is created | refuses the input — cheapest |
| `postcondition` | at apply, needs `self` | **prevents the resource** |
| `check` block | at plan | **warns only** |

Measured, with a control: SSH from `0.0.0.0/0` exited 1 with *Resource postcondition
failed* and the rule was **absent from state**. The control — SSH from `10.0.0.0/8` —
applied 8 resources cleanly. So `postcondition` genuinely prevents rather than reporting
after AWS has already created the thing.

The catch that caught me: three of four assertions I'd written read `var.*` — their own
inputs — rather than the created resource. An assertion that compares a value you passed
in to the value you passed in is a round trip, not a check. It passes forever.

## The rule I took away

**Never record a guard as working until it has fired on a bad input and a control has
passed on a good one.**

A guard that has only ever been given valid input has told you nothing, and it will keep
telling you nothing right up until the day it matters. Both halves are required — the
failure proves it can fail, the control proves the failure meant something.
