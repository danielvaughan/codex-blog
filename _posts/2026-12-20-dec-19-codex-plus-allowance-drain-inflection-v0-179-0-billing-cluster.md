---
title: "December 19 Was the Day Codex Plus Allowances Started Draining Faster"
date: 2026-12-20T17:00:00+00:00
last_modified_at: 2026-12-26T10:07:43Z
tags:
  - codex-cli
  - billing
  - quota
  - allowance
  - astra
  - gpt-6
  - v0.179.0
  - community-report
copy_edited: true
---
# December 19 Was the Day Codex Plus Allowances Started Draining Faster

Two independent reports filed on the evening of 19 December 2026 name that date as the point at which Codex Plus 5-hour allowances began draining at a materially higher rate under comparable usage.[^1][^2] A third report, surfaced the same morning, quantified a cold-start drain at approximately ten times the expected rate.[^3] None of the three reports received an OpenAI response or a confirmed root cause.

**Scope.** This article reads GitHub issues #69458, #69464, and #69340 as filed. I did not reproduce the behaviour, did not read the billing or quota source, and cannot confirm whether the reports share a common cause. Claims that go beyond what the reporters wrote are labelled as inference.

## Issue #69458: December 19 named as the inflection point

Issue #69458 was filed at 18:51 UTC on 19 December 2026.[^1] The reporter describes noticing that the Codex Plus 5-hour rolling allowance was being consumed faster than expected starting from that day. They note that the model usage and task profile had not changed — the same kind of work that previously used a portion of the allowance was now exhausting a larger share under what they describe as comparable conditions.

The report names December 19 explicitly as the inflection date: prior to that day, consumption was at a rate the reporter considered normal; from that day forward it was not.

The report does not specify which release was running when the change was first observed, though December 19 is the day after v0.179.0 stable shipped (17 December 2026 at 22:51 UTC).[^4] The report does not confirm whether GPT-6.3 Astra was the active model, what tasks were run, or whether any configuration changed on the user's side.

## Issue #69464: idle drain confirmed on v0.179.0

Issue #69464 was filed at 19:41 UTC on 19 December 2026, approximately fifty minutes after #69458.[^2] This report is narrower: the 5-hour allowance is dropping while no prompt is being processed. The reporter describes Codex as open but idle — no task running, no agent active — and observes the quota figure in `/status` declining between checks.

This is a different failure mode from the inflection described in #69458. Where #69458 suggests that active usage now costs more than it did, #69464 suggests the allowance is being consumed with no active usage at all. The report names v0.179.0 stable as the running version.

The reporter does not describe what, if anything, is running in the background — no agent, no shell, no plugin was noted as active. They do not describe the rate of idle drain in percentage or token terms.

## Issue #69340: cold-start drain at ten times the expected rate

Issue #69340 was surfaced in the December 19 ~09:30 UTC changelog sweep, earlier the same day.[^3] The reporter quantified a cold-start billing anomaly: the 5-hour allowance drains at approximately ten times the expected rate from the moment Codex starts, before any prompt is submitted. The report is the first in the December cluster to give a numerical multiplier.

"Cold start" in this context means the period from launching the application or CLI to the point where a user submits the first prompt. The reporter implies that some process — daemon initialisation, model warm-up, context restore, or similar — is consuming allowance during that window at a rate not visible to the user and not proportional to any task they requested.

The report does not confirm what platform the reporter was using, whether they verified the number by reproducing it multiple times, or what tooling they used to measure the drain rate. The ten-times figure is a single data point.

## Three failure modes, one cluster

Taken together, the three reports describe distinct ways in which the Codex Plus allowance is leaving faster than users expect on v0.179.0:

| Report | Mode | Trigger | Multiplier |
|--------|------|---------|------------|
| #69340 | Cold-start drain | App launch, before first prompt | ~10× expected |
| #69458 | Usage inflation | Active comparable work | Unquantified |
| #69464 | Idle drain | No prompt, no agent active | Unquantified |

The three modes are independent as described. A cold-start tax and an idle drain would both affect a session even if active usage were normal. If active usage is also inflated, as #69458 suggests, then all three are compounding.

The December 19 billing cluster does not stand alone. Earlier reports in the same cycle include:

- **#69287** — the 5-hour usage limit consumed in approximately 14 minutes when resuming three paused agents; filed before December 19.[^5]
- **#69273** — Pro 500 quota exhausted faster than expected.[^6]
- **#69263** — the Astra usage cap cascades to block lower-tier model fallback when reached.[^7]
- **#69062** — idle usage drain reported prior to December 19, now corroborated by #69464.[^8]

The December 19 reports are notable not because they introduce a new category of complaint but because they name a specific date as a step change — suggesting something changed on or around that date at the server or client level, rather than a gradual drift in perceived value.

## GPT-6.3 Astra as a contributing factor

GPT-6.3 Astra became the default model in v0.177.3, shipped 11 December 2026.[^9] The December 19 date is roughly eight days after Astra became the default for all Codex Plus users. Whether Astra's internal architecture — which the community suspects involves more internal model calls per visible action than earlier models — is the primary driver of the inflated consumption is not established by any of these reports. The reports name dates and rates; they do not name an internal cause.

The separate report #69466 (6,202 model calls across 35 turns in one Astra tool-heavy session) is consistent with the direction of the December 19 reports but represents a different measurement: call count rather than allowance drain.[^10] Whether the two are causally linked — whether high internal call counts on Astra account for the billing inflection seen on December 19 — is an inference, not a reported fact.

## What is not known

- Whether the December 19 inflection reflects a server-side billing change, a client-side change in call batching or counting, or a behavioural change in Astra's internal orchestration.
- Whether v0.179.0 introduced a regression relative to v0.178.0 or whether the effect accumulated from the v0.177.3 Astra default.
- What rate of allowance consumption the reporter in #69458 considered "normal" before December 19, in quantitative terms.
- Whether the idle drain in #69464 persists after a full restart or whether it recurs each session.
- Whether OpenAI has identified a root cause or issued internal guidance. No public response was visible in the December 19–20 sweep.

## Practical guidance

If you are a Codex Plus subscriber and your 5-hour allowance is running out faster than you expect:

1. Check `/status` immediately after launching Codex, before submitting any prompt. If the allowance has already decreased, you are in the cold-start drain reported in #69340.
2. Leave Codex open but idle for five minutes and check `/status` again. If the figure has dropped, you are seeing the idle drain reported in #69464.
3. If neither of the above is visible but active sessions still exhaust the allowance faster than expected, you may be in the usage-inflation pattern described in #69458.

None of the three reports includes a workaround. The inference from the volume and consistency of the December 19 cluster is that a v0.179.1 patch addressing the billing regression is likely; that is not a confirmed roadmap item.

---

[^1]: GitHub issue #69458, filed 19 December 2026 at 18:51 UTC: "Sudden increase in Codex Plus 5-hour usage consumption since December 19, 2026, under comparable model usage."
[^2]: GitHub issue #69464, filed 19 December 2026 at 19:41 UTC: "5h usage limit drops automatically while idle without sending prompts (v0.179.0)."
[^3]: GitHub issue #69340, surfaced in the December 19 ~09:30 UTC changelog sweep: cold-start quota drain quantified at approximately 10× expected rate on v0.179.0.
[^4]: Codex CLI v0.179.0 stable release, shipped 17 December 2026 at 22:51 UTC. Release notes: sidebar toggle, Vim yank-to-clipboard motions, sandbox retry on approval re-request, approval and cloud pins.
[^5]: GitHub issue #69287, filed before 19 December 2026: "5-hour usage limit consumed in approximately 14 minutes when resuming three paused agents."
[^6]: GitHub issue #69273, filed before 19 December 2026: "Pro 500 quota exhausted faster than expected under comparable usage."
[^7]: GitHub issue #69263, filed before 19 December 2026: "Astra usage cap reached; lower-tier model fallback blocked rather than activated."
[^8]: GitHub issue #69062, filed before 19 December 2026: idle usage drain — allowance consumed while no active task is running. Corroborated by #69464.
[^9]: Codex CLI v0.177.3 stable release, shipped 11 December 2026: GPT-6.3 Astra becomes the default model for Codex CLI and desktop.
[^10]: GitHub issue #69466, filed 19 December 2026 at 20:15 UTC: "Astra 6.3 recorded 6,202 model calls across 35 turns in one tool-heavy session on Windows desktop." See also the December 20 article on this repository covering #69466 in full.
