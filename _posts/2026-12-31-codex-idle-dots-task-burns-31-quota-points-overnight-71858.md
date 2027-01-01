---
title: "Idle Dots Task Burns 31 Weekly Quota Points Overnight While Waiting for Sign-In (#71858)"
date: 2026-12-31T12:00:00+00:00
last_modified_at: 2027-01-01T11:04:11Z
tags:
  - codex-cli
  - dots
  - quota
  - billing
  - bug
  - computer-use
  - macos
copy_edited: true
rating: 3.5
depth: 3
originality: 3
accuracy: 4
substack: 3
---
# Idle Dots Task Burns 31 Weekly Quota Points Overnight While Waiting for Sign-In (#71858)

Issue #71858, filed 31 December 2026 by a ChatGPT Pro 200 subscriber on macOS 26.4.1, documents a quota depletion event in which a dormant Dots automation task consumed 31 percentage points of the reporter's shared weekly usage allowance over approximately 3.5 hours — despite performing no visible work during that period.

**Scope.** This article is drawn from the issue body and the two related issues flagged by GitHub's deduplication system (#70742, #71181). No OpenAI response or server-side metering explanation has been posted. All token counts and timestamps are the reporter's own.

## What happened

The reporter left a single Dots task running overnight. The task's only remaining action was to wait for the user to sign in to a website — an idle human-in-the-loop pause requiring no model inference or tool execution on Codex's side. The quota meter told a different story:

| Timestamp (KST) | Weekly allowance remaining | Points consumed |
|---|---|---|
| 30 Dec 23:42 | 81% | — |
| 31 Dec 01:04 | 68% | 13 |
| 31 Dec 04:32 | 50% | 18 |

Total drain over ~4 hours 50 minutes: **31 percentage points**.

The reporter's local token log showed approximately 0.36 million tokens across the same window — a figure that, at any plausible Pro 200 metering rate, should not account for 31 points of weekly allowance.

## Why this matters

Quota points on shared plans are a finite weekly resource. A 31-point drain while a task is blocked on human input means the user's allowance was consumed by background activity they neither requested nor could observe. At 50% remaining the user's productive weekly capacity is halved before they have started a working day.

The discrepancy between local token counts (0.36M) and quota consumption (31 points) is the key signal. Two broad explanations are possible:

1. **Server-side background polling.** The Dots runtime may be sending keep-alive or state-sync requests to the model at regular intervals while a task awaits human input, each of which is billed against the quota even though no visible task progress occurs. If the polling cadence is aggressive, 3.5 hours of idle waiting could accumulate significant token spend.
2. **Metering attribution error.** A server-side accounting bug may be attributing quota consumption from other sessions or background processes to this user's weekly allowance. The mismatch between local logs and server-side quota figures is consistent with an attribution error.

## Related issues

GitHub's deduplication system linked two prior reports:

- **#70742** — Similar quota drain during dot-only operations (earlier date, same pattern).
- **#71181** — Usage allowance exhausted while a task awaited approval (human-gate idle drain).

These three issues together form a coherent cluster: Dots tasks blocked on human input consistently consume quota at rates that do not match local token logs. The pattern predates 31 December 2026 by at least several weeks.

## Relationship to the quota-burn cluster

This knowledge base has tracked a broader quota-burning cluster since 23 December 2026, covering Sol-to-Astra model transitions, session-recovery failures, and unexplained allowance exhaustion. Issue #71858 adds the Dots idle-drain variant: a category of consumption that occurs not during active task execution but during the wait for a human action. Combined with the Sol transition burn reported across the holiday period, the cluster now spans multiple consumption pathways, all producing unexplained server-side metering divergence.

## What to try

No confirmed mitigation exists. While awaiting a server-side investigation:

- **Stop idle Dots tasks before leaving them unattended.** Pausing or cancelling a task when it reaches a human-gate checkpoint avoids background polling charges.
- **Monitor the quota meter actively.** The disparity between local token logs and server quota means the in-app meter is the only reliable source; local logs undercount.
- **Request server-side metering review.** The reporter explicitly asked for a review and potential allowance restoration. Filing a support ticket with the session timestamps gives OpenAI the data needed to audit server-side billing records.

## Current status

Issue #71858 is open in backlog as of 31 December 2026. No OpenAI response has been posted. The holiday engineering freeze (Day 15) means a fix is unlikely before the new year. The reporter's request for allowance restoration remains unanswered.
