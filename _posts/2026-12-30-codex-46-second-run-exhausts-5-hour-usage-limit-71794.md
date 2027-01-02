---
title: "46 Seconds to Zero: How a Single GPT-6 Sol Medium Task Consumed an Entire 5-Hour Usage Allowance (#71794)"
date: 2026-12-30T21:00:00+00:00
last_modified_at: 2027-01-02T11:04:46Z
tags:
  - codex-cli
  - quota
  - usage-limit
  - sol-medium
  - bug
  - gpt-6
  - shared-limit
  - v0.181.0
rating: 4.1
depth: 4
originality: 4
accuracy: 4
substack: 4
copy_edited: true
---
# 46 Seconds to Zero: How a Single GPT-6 Sol Medium Task Consumed an Entire 5-Hour Usage Allowance (#71794)

A user filed issue #71794 on 30 December 2026 at approximately 21:19 local time. The report is brief but precise: they continued a local development task in Codex using GPT-6 Sol Medium on ChatGPT desktop 26.1218.102019, the app reported "Worked for 46s", then immediately displayed the message "You've hit your usage limit. Upgrade your plan or add credits to continue, or try again at Dec 31, 2026, 1:35 AM." Usage and billing showed 0% remaining.

**Scope.** This article is drawn from the issue body (#71794) and cross-referenced against the quota-burn cluster that has accumulated since 23 December 2026. No reproduction or root-cause confirmation has been provided by OpenAI. All timings and figures are from the reporter's session.

## What happened

The session was straightforward: a continuation of a local development workflow, not an unusually large task, run on GPT-6 Sol Medium (which the user selected deliberately). The desktop app timer reported 46 seconds of active work. No loop, no batch job, no long reasoning chain was described. When the task ended, the usage allowance was at zero.

The quota reset window placed the allowance at 1:35 AM on 31 December, implying the allowance expired within the five-hour window and was not simply a display error.

## Shared-limit context

Since 14 December 2026, ChatGPT and Codex share a single usage allowance on Plus accounts. A session in ChatGPT Work draws from the same pool as a Codex CLI or desktop run. The reporter noted this explicitly and asked whether prior ChatGPT use had consumed the allowance before the 46-second run.

That is the most likely explanation — the quota was already nearly exhausted from earlier ChatGPT/Work usage, and the 46-second Sol Medium task consumed the remainder. However, the reporter had no visibility into what prior consumption produced the depletion, which is the actionable complaint: Codex showed 0% but gave no breakdown of when or where the usage went.

## Position in the December quota-burn cluster

Issue #71794 is the latest entry in a cluster that now includes at least three distinct mechanisms:

| Issue | Mechanism | Date |
|-------|-----------|------|
| #71536 | Infinite tool-call loop — 207 identical calls, 36M tokens, 15 min | 30 Dec |
| #71677 | Daemon struct loop — 1,014 `temporary-structured` threads in 70 min | 30 Dec |
| #71669 | macOS TCC flood — 1.4M approval requests in 3.5 hrs | 30 Dec |
| #71731 | Sol Medium quota burn — 10% per commit prompt, 40% per 3D feature build | 29 Dec |
| #71821 | Usage meter drop — 40 percentage points in 20 minutes (research questions) | 30 Dec |
| #71794 | Instant exhaustion — 46-second run, shared-limit ambiguity | 30 Dec |

The first three are confirmed loops with measurable token counts. #71794 and #71821 sit in a different category: the consumption may have occurred in prior usage invisible to the user, with the final Codex session merely triggering the limit message. The shared-limit design makes it difficult for a user to know which tool consumed which fraction of the allowance.

## Related prior art

Issue #68534 (16 December 2026) documents a similar experience: approximately 12% of the five-hour allowance remaining, then zero within seconds of submitting a single prompt. Issue #67536 documents repeated exhaustion within 50–60 minutes during lightweight coding on both Medium and High reasoning settings. Both predate the shared-limit rollout.

The pattern across these reports is consistent: the token cost of a single Sol Medium inference on certain task types is high enough to consume a disproportionate share of the allowance, and the UI gives no granular breakdown to help users understand why.

## What the reporter asked for

The reporter asked to understand "what caused the apparent rapid depletion." They did not request a refund or describe the session as a bug per se — the framing is diagnostic. The issue points to a transparency gap: the shared allowance design, combined with Codex's lack of per-turn cost visibility, leaves users unable to attribute quota consumption to specific sessions or tools.

A usage-breakdown view — something equivalent to the SQL query that surfaced the daemon loop in #71677 — would allow users to audit their own consumption. As of the filing date, no such view is available in the desktop app.

## Status

No OpenAI response had been posted to #71794 as of the time of writing. The issue is tagged with rate-limits, quotas, and token-usage-reporting on Windows. The holiday engineering freeze (day 14) is likely a factor in the absence of a response.

---

**Sources consulted:** openai/codex issue #71794 (direct); #71536, #71677, #71669, #71731 (quota-burn cluster, 30 Dec); #68534 (16 Dec); #67536 (prior). OpenAI usage-limit merge announcement (14 December 2026).
