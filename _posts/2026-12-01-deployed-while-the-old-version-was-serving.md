---
layout: post
date: 2026-12-01
title: "My deploy said Deployed. ECS was still serving the old version."
description: "A step finishing is not proof that it worked. The fix is a third outcome — proven, failed, or not proven — and a refusal to print a status word until the real world agrees."
---

Last week a deploy I was watching reported **Deployed**. The containers were still running the
previous version.

Nothing had crashed. `terraform apply` returned. The task definition updated. The job exited 0.
Every step reported success, and every one of them was telling the truth about itself — a step
finishing is a fact about the step, not about the system.

I have spent most of thirty years on the other end of a pager from that sentence.

## The thing that makes this class of bug durable

A deploy pipeline is a chain of operations that each report on *their own completion*. Nothing in
the chain is responsible for the question you actually care about, which is whether a request
arriving from the internet now gets the new code.

So the honest status after `apply` returns isn't "deployed". It's **"I have no idea yet."** And
almost no tooling has a word for that, so it rounds to success.

Two states is the root of it. Pass and fail leaves nowhere to put *couldn't tell*, and
couldn't-tell is the most common outcome in a distributed system — the rollout is mid-flight, the
health check hasn't run, the load balancer is still draining. Forced into a binary, it lands on
pass, because the step that ran did run.

## What I changed

Three outcomes, and the third is not a warning:

- **proven** — the claim was checked against the real world and holds
- **failed** — checked, and it's wrong
- **not proven** — applied, and nothing was established

Not proven is a **failure**. A pipeline reads 0 as success, so a run that changed something and
proved nothing must not exit 0, however honest its log output was.

Then the rule that follows from it: **every status word is a claim and needs a source.**
Deployed, Removed, Healed, Fixed, Approved, Passed — none of them may be printed from the fact
that a step completed. Each has to be answered by the system it's a claim about. Deployed is
answered by asking the running service what version it's serving, not by asking the deployer
whether it finished.

That's what caught the ECS case. The deployer had done its job correctly; it just wasn't the
right witness.

## Why the deployer can't be the witness

This is the part that took me longest to see, and it's the same shape as something I got wrong
in public a couple of months ago.

I had CloudFormation templates with a `Rules:` block — parameter assertions, the sort of
guardrail meant to stop someone deploying with SSH open to the world. I fed them deliberately
invalid values. `create-stack` returned success every time. So I concluded the guardrail did
nothing, and wrote that up.

Then I looked at the stacks. They had rolled back, with my own assertion message in the event
log:

```
Parameter validation failed: assertion error: For a production environment,
the instance type must be t3.large. Rollback requested by user.
```

The guardrail had fired every single time. I had checked the exit code of the thing that
*requested* the change and treated it as a verdict on the change.

`create-stack` succeeding means CloudFormation accepted your request. For a `Rules:` assertion
the evaluation happens afterwards, during creation, and rejection surfaces as a rollback. So:

```bash
aws cloudformation create-stack ... && echo "guardrails passed"
```

is a lie for half of CloudFormation's own validation features. And it's worse than having no
guardrail — a missing one fails open and you find out, this one fails closed and reports open.

Same error both times. **The actuator cannot be the oracle.** If the thing that made the change
is also the thing you ask whether the change worked, you have measured its paperwork.

## The cheap version of this

You don't need a framework. You need one habit and one test case.

The habit: before any status word reaches a human, name what would have to be true in the world
for it to be honest, then go and ask the world that question. "Deployed" → what version is the
live service reporting? "Removed" → does a lookup by name now fail?

The test case: **a control that must fail.** An assertion that has only ever seen valid input has
told you nothing. In the CloudFormation run above, the row that made the result trustworthy
wasn't any of the invalid inputs — it was a constraint I already knew was enforced, included
purely to prove my harness could observe a refusal at all. My first attempt didn't have one. Ten
probes came back identical and I read it as a finding, because the finding was interesting.

Never record a guard as working until it has fired on a bad input *and* a control has passed on a
good one. The failure proves it can fail. The control proves the failure meant something.

---

*I build [Blayde](https://blayde.app/operate#heal), which deploys to your own AWS and holds itself
to the rule above — no status word is shown until the real world agrees with it. It is what caught
the deploy in the first paragraph, before a customer could.*
