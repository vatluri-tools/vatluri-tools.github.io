# Content queue — "It Ran. Did It Work?"

Home: **https://vatluri-tools.github.io** (this repo). No new infrastructure, already live,
already on-thesis. `blayde.app` keeps its SEO + `vs-*` pages; this is the engineering voice.

## The format rule — the one that makes this work

**The finding is the subject. Blayde is the credential, never the pitch.**

Measured: the post carrying the verification thesis did **713 impressions against 14** on the
neighbouring one. What travels is the idea. A post that argues for Blayde travels nowhere, and
on daily.dev a mainly-promotional post can get the page suspended.

So every post: a specific thing that broke, the measurement that caught it, what it generalises
to. Blayde appears once, late, as the reason the author was in a position to find it.

⛔ Never a feature announcement. ⛔ Never a claim the product can't back
([[marketing-must-not-invent-features]]). ⛔ Never invent a measurement — every number comes
from a run that happened.

## Cadence

**One post every 10–14 days.** Not weekly, not daily. The unit of trust is the quality of the
fifth post. I draft, the owner reads and posts — nothing publishes on my cadence
([[create-and-track-owner-decides-when]]).

## Queue — all from real, verified incidents

| # | working title | the finding | source |
|---|---|---|---|
| ✅1 | create-stack exits 0 when your guardrail rejects the stack | sync vs async parameter validation; `$?` can't see a rollback | published 09-29 |
| 2 | "Deployed" while the old version was still serving | a step finishing is not proof; three outcomes, not two | Blayde #458, 12-01 |
| 3 | A docblock is a claim, not coverage | leak guards read **41 of 101** files; a count floor cannot see a missing population | forgeos leak guards |
| 4 | Three false alarms in one hour, all mine | egress shown as internet exposure; a cost that omitted the app's own containers; health read from account-wide spend | Blayde #447–#449 |
| 5 | The API returns more than the UI draws | one helper served buyer and admin; a buyer feed carried adminNotes + supplier cost. Fix is a fail-closed allowlist | VSA |
| 6 | A presigned PUT needs no permission | shipped green and could not store a byte; the tell was a bucket with exactly one object | VSA |
| 7 | A transition table is not a route | `paid_in_full → shipped` was legal and unreachable — guard for a writer, not a rule | VSA wholesale |
| 8 | A teardown that deletes nothing reports success | an array populated inside `$(...)` is lost to the subshell; five ALBs kept billing after a clean teardown | ALB harness |
| 9 | DeletionTime does not mean the stack is gone | it's when the *rollback* removed resources; only DELETE_COMPLETE proves it | 09-29 |
| 10 | Your secret scanner reads every branch | one placeholder key on any branch reds every PR; route by `git branch -r --contains` | forgeos gitleaks |

★ Nine unpublished, ~5 months of cadence, zero new research. Each already has its controls.

## Per-channel rules (do not merge these)

| channel | who writes | link |
|---|---|---|
| this blog | I draft, owner posts | free |
| **r/devops** | I draft, owner posts | allowed **with rule-4 disclosure at the top** |
| **LinkedIn** | I draft, owner posts | free, his own feed |
| **daily.dev** | ⛔ **owner's own words only** — AI-written text is bannable. I supply facts, or a reference draft he rewrites. | see `dailydev-blayde-page` memory |

## Open
- Reddit karma unchecked since September (last known 13) — gates whether a post survives in a
  large sub at all.
- Timing: traffic to blayde.app before the prod rollout + Synthetics canary are done may land on
  a rough edge. Owner's call.
