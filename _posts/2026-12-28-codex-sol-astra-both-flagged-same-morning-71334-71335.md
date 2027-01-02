---
title: "Sol and Astra Both Flagged on the Same Morning: The Dual Regression That Opened the Last Week of 2026 (#71334, #71335)"
date: 2026-12-28T09:00:00+00:00
last_modified_at: 2027-01-02T07:09:33Z
copy_edited: false
tags:
  - codex-cli
  - gpt-6-2-sol
  - gpt-6-3-astra
  - model-regression
  - quality
  - routing
  - community-report
  - incident
  - v0.180.0
---
# Sol and Astra Both Flagged on the Same Morning: The Dual Regression That Opened the Last Week of 2026 (#71334, #71335)

On the first working Monday after Christmas, two GitHub issues arrived 25 minutes apart. One reported a quality regression in GPT-6.2 Sol. The other reported a routing mismatch in GPT-6.3 Astra. Together they represent something unusual: Codex's two primary production models degraded simultaneously, on the same morning, without an acknowledged incident.

**Scope.** This article covers GitHub issues #71334 and #71335, identified during the hourly changelog sweep of 28 December 2026 (morning burst, 07:45–08:10 UTC). Issue summaries are drawn from the changelog; full issue text was not read in both cases. No official cause has been confirmed by OpenAI.

## The two reports

**#71334 — GPT-6.2 Sol quality regression.** Filed in the morning of 28 December, this report describes a quality drop in GPT-6.2 Sol following the release of GPT-6.3 Astra. The reporter noted that Sol, which had been the reliable workhorse model for Codex CLI users through most of December, was producing markedly worse output after Astra arrived as the new default or preferred tier. The implied mechanism is that the Sol serving path was altered — through weight updates, routing changes, or capacity reallocation — when Astra was promoted, degrading Sol for users who had not or could not switch.

**#71335 — GPT-6.3 Astra routing mismatch.** Filed 25 minutes later, this report describes a different problem on the other end of the same transition. Users on GPT-6.3 Astra were experiencing a routing mismatch that had persisted through the Christmas period — implying the fault predates 28 December and had not been corrected during the holiday freeze. The earlier article ["Codex Astra Routed as Luna: Fingerprinting Evidence Across Three Issues"](https://codex.danielvaughan.com/articles/2026-12-29-codex-astra-routed-as-luna-fingerprinting-evidence-70670-70736-71599/) documented the same pattern in detail: users billed for Astra were receiving Luna-tier responses, confirmed through model fingerprinting. #71335 appears to be an early report of this same underlying fault.

## Why this pairing matters

The 25-minute gap between #71334 and #71335 is small enough to suggest they are independent observations of a single underlying event, not coincidental reports of unrelated problems.

A plausible sequence: when GPT-6.3 Astra was promoted to default or preferred routing in Codex, the serving infrastructure shifted capacity. Sol users experienced this as degraded output quality — Sol was no longer receiving the same serving priority. Astra users experienced it differently: the routing layer directing requests to Astra models had not been fully reconciled, so some Astra requests landed on the wrong backend. The result was simultaneous degradation at both ends of the model hierarchy.

This is consistent with what is known about how OpenAI manages model transitions in Codex. The 23 December Sol transition — when GPT-5.6 Sol Terra was replaced by the newer Sol generation — had already introduced quota-burning side effects that were being tracked across multiple reports by this date (see the [quota-burn cluster summary from 27 December](https://codex.danielvaughan.com/articles/2026-12-27-codex-quota-burning-minutes-subagents-cache-misses-astra-71189-71180-71165/)). A second transition wave on or around 28 December — pushing Astra to greater prominence — appears to have introduced this dual-model regression.

## The first-working-Monday effect

28 December 2026 was the first working Monday after Christmas. Issue volume typically spikes on the first working day after a holiday: developers return to interrupted sessions, encounter problems they did not have time to report before the break, and find that issues that began over the holiday have had days to propagate.

The morning burst on 28 December was larger than a typical day: 15 new issues were tracked between 06:00 and 11:00 UTC, covering the Sol+Astra dual regression, quota burn explicitly named as tied to the 23 December switch, Windows Desktop cluster growth to 13+ issues, and Cloud thread deletion. #71334 and #71335 were the clearest new technical signal in that burst.

## State as of 31 December 2026

The Sol quality regression described in #71334 has not been confirmed resolved. The Astra routing mismatch described in #71335 has been partially documented in subsequent issues (#70670, #70736, #71599), with fingerprinting evidence confirming that some Astra sessions were served by Luna. No OpenAI status page incident was raised for either problem. The holiday engineering freeze (Day 12 on 28 December, Day 15 on 31 December) means no patch has been confirmed.

The broader context — a model transition on 23 December that disrupted quota behaviour, followed by a second apparent transition around 28 December that degraded both Sol and Astra simultaneously — suggests Codex's model infrastructure spent the final week of 2026 in an unstable intermediate state. Neither the Sol regression nor the Astra routing fault has received a public acknowledgement from OpenAI at time of writing.

## Related articles

- ["The Sol Transition, Day 1: Community Reaction, Early Bugs, and Deteriorating Usage Limits"](https://codex.danielvaughan.com/articles/2026-12-23-gpt-56-sol-terra-switch-day-community-reaction-early-removal-usage-limits-deteriorating/) — the 23 December transition that set the conditions for this dual regression
- ["Codex Astra Routed as Luna: Fingerprinting Evidence Across Three Issues (#70670, #70736, #71599)"](https://codex.danielvaughan.com/articles/2026-12-29-codex-astra-routed-as-luna-fingerprinting-evidence-70670-70736-71599/) — the Astra routing fault documented in depth
- ["Codex Is Burning Your Quota in Minutes — Six Reports Confirm a Systematic Failure"](https://codex.danielvaughan.com/articles/2026-12-27-codex-quota-burning-minutes-subagents-cache-misses-astra-71189-71180-71165/) — quota-burn cluster from the previous day
- ["Persisted reasoning.effort Blocks Astra Session Recovery: A SQLite State Bug (#71781)"](https://codex.danielvaughan.com/articles/2026-12-30-codex-astra-session-recovery-blocked-invalid-reasoning-effort-sqlite-71781/) — subsequent Astra instability report
