---
layout: post
title: "The cleanup exited 0 and five load balancers kept billing"
description: "A teardown loop that iterates over an empty array is valid bash, exits 0, and prints done. Command substitution had eaten the list. The harness that lost them was the one I wrote to catch exactly this."
---

I wrote a test harness that creates a handful of load balancers in a few different shapes,
runs assertions against them, and deletes them on the way out. It ran. It printed `done`.

Five internet-facing load balancers were still up, and they bill by the hour whether or not
anything ever talks to them.

Nothing failed. No command returned non-zero. `set -euo pipefail` was on and had nothing to
say, because there was no error — the script did every single thing it was written to do.

## The mechanism

The harness collected resource ARNs as it went, so the exit trap would know what to delete:

```bash
ALBS=()

mk_alb() {
  local n
  n=$(aws elbv2 create-load-balancer ... --query 'LoadBalancers[0].LoadBalancerArn' --output text)
  ALBS+=("$n")
  printf '%s' "$n"
}

A1=$(mk_alb "shape-one")
A2=$(mk_alb "shape-two")
```

`$(...)` runs its contents in a **subshell**. The subshell gets a copy of the parent's
variables, `ALBS+=("$n")` appends to the copy, and when the subshell exits the copy goes with
it. The parent's `ALBS` is still empty.

Every other part of that function worked exactly as intended. The load balancer was created.
The ARN was printed. `A1` received a valid ARN and every assertion downstream ran against a
real resource and passed. The only thing that didn't survive was the bookkeeping, and the
bookkeeping is the only part nothing else depended on — until the end.

Then:

```bash
cleanup() {
  for arn in "${ALBS[@]}"; do
    aws elbv2 delete-load-balancer --load-balancer-arn "$arn"
  done
  echo "done"
}
trap cleanup EXIT
```

A `for` loop over an empty array iterates zero times. That is not an error. The function
returns 0, the trap completes, the script exits clean, and the last thing on your screen is
the word `done`.

## Why nothing caught it

Walk the layers and every one of them is telling the truth:

| layer | reported | actually |
|---|---|---|
| `create-load-balancer` | success, valid ARN | correct — it created them |
| the test assertions | passed | correct — they ran against real resources |
| `set -euo pipefail` | nothing | correct — nothing failed |
| the cleanup loop | completed, exit 0 | correct — it did exactly zero iterations |
| `echo "done"` | done | done *what* is not specified |

There is no lie anywhere in that table. Each layer reports on the thing it is responsible for,
and every one of them succeeded at its own job. The end state — *are there load balancers
still running* — is not any layer's responsibility, so nobody checked it.

This is the failure I keep writing about, and it is the reason I think the usual defensive-bash
advice is aimed slightly to the left of the problem. `set -euo pipefail` protects you from
commands that fail. It has nothing to say about a command that succeeds at doing nothing.

## The part I'd rather not include

This was the harness I wrote to exercise a tool whose entire premise is that a completed
operation is not a proven outcome.

I had written the thesis down. I had shipped a binary that returns a distinct exit code for
*"the change applied and nothing was proven."* And then I wrote a cleanup routine whose success
signal was that the loop finished.

I don't think that makes the thesis weaker. I think it's the strongest evidence for it I have.
This class of bug is not caught by knowing about it. Knowing about it is what I had. It is
caught by a check that asks the environment a question, and I hadn't written one, because the
loop looked obviously correct — and it *was* obviously correct. It was correctly iterating
over nothing.

## What actually fixes it

**Create and print in the function; record in the caller.** The subshell can return a value,
so let it:

```bash
mk_alb() {
  aws elbv2 create-load-balancer ... --query 'LoadBalancers[0].LoadBalancerArn' --output text
}

A1=$(mk_alb "shape-one"); ALBS+=("$A1")
A2=$(mk_alb "shape-two"); ALBS+=("$A2")
```

Slightly uglier, and the append now happens where the variable actually lives. The general rule
is narrower than "avoid subshells": **never mutate shared state inside a function you invoke
with `$(...)`.** If a function's job is to return a value, that is the only thing it can do.

**Make the teardown verify.** This is the part that generalizes past bash. A cleanup that
doesn't re-query is a no-op with good manners:

```bash
cleanup() {
  for arn in "${ALBS[@]}"; do
    aws elbv2 delete-load-balancer --load-balancer-arn "$arn"
  done

  local remaining
  remaining=$(aws elbv2 describe-load-balancers \
    --query "length(LoadBalancers[?contains(Tags[?Key=='harness'].Value, 'run-$RUN_ID')])" \
    --output text)

  if [ "$remaining" != "0" ]; then
    echo "TEARDOWN INCOMPLETE: $remaining load balancer(s) survived" >&2
    return 1
  fi
  echo "teardown verified: 0 remaining"
}
```

The difference between those two versions is not defensiveness. It's that the first one reports
on **what the script did** and the second reports on **what is true afterwards**. Only one of
those is the thing you actually care about, and it is never the one that's easier to write.

Note also that the verification asks a different question than the deletion did. The loop
deletes from a list; the check counts what exists. If it walked the same list, it would agree
with the loop for exactly the same wrong reason — an empty list deletes nothing and finds
nothing, and reports success twice.

**Sweep independently after any sandbox run.** Separate script, separate code path, counts by
resource type:

```bash
aws elbv2 describe-load-balancers --query 'length(LoadBalancers)'
```

A teardown grading its own homework is the same shape as the bug.

## The one-line version

`echo "done"` at the end of a cleanup loop is a statement about the loop, not about your
account. If the last thing your teardown does is print, it hasn't finished — it's stopped.
