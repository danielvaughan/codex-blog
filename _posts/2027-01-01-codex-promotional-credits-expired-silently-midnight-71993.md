---
title: "50,000 Promotional Credits Gone at Midnight: Codex Offers No Expiry Warning and No Grace Period (#71993)"
date: 2027-01-01T10:00:00+00:00
last_modified_at: 2027-01-01T11:36:15Z
tags:
  - codex-cli
  - billing
  - credits
  - promotional
  - transparency
  - community-report
  - incident
  - v0.180.0
copy_edited: false
rating: 3.0
depth: 3
originality: 3
accuracy: 4
substack: 3
---
# 50,000 Promotional Credits Gone at Midnight: Codex Offers No Expiry Warning and No Grace Period (#71993)

A Codex user woke on New Year's Day 2027 to find more than 50,000 promotional credits had vanished at midnight with no prior warning, no grace period, and no recovery path. Issue #71993, filed on 1 January 2027, is the clearest statement yet of a billing-transparency gap that surfaced in two related predecessor reports and appears to affect any user who received a promotional credit grant without an explicit, visible expiry date.

## What happened

The reporter held a promotional credit balance in excess of 50,000 credits — a meaningful working reserve by any measure. The credits expired at the turn of the year with no advance notification: no email, no in-app banner, no countdown in the usage dashboard, and no grace period after midnight. The balance was simply zero on the morning of 1 January 2027.

The reporter's requests are specific and reasonable:

- A **grace period** after expiry — even 24–48 hours — to allow users to consume credits before they are forfeited.
- **Visible expiry dates** on every promotional credit grant, surfaced in the usage dashboard alongside the balance.
- **Advance reminders** — email or in-app — at a meaningful interval before credits expire (7 days and 1 day were suggested).

None of these features currently exist. Promotional credits in Codex carry no visible timestamp, and the usage dashboard does not distinguish promotional credits from standard subscription allowance. The result is that expiry is functionally invisible until after the fact.

## Related issues

Two predecessor reports add context:

**#71987** documents a related billing-transparency failure filed in the same period: the usage dashboard labels a significant portion of consumption as "Unknown", making it impossible for users to understand where their allowance is going. This issue contributes to the same broad failure: the dashboard tells users what they have, but not how it is being consumed or when it will stop being available.

**#71873** — filed earlier in December 2026 — raised the general problem of promotional credits carrying no expiry signal. #71993 is a concrete instance of exactly the harm #71873 predicted: a user plans around a credit balance that disappears without warning.

Together, the three issues describe a billing system that withholds three categories of information users need to make rational decisions: **what is being consumed** (hidden background processes, "Unknown" usage), **how much remains** (no real-time breakdown), and **when it expires** (no visible date, no reminder).

## Context: a billing-heavy week

Issue #71993 is not isolated. It arrives at the end of a December 2026 in which billing transparency was the most consistent source of community frustration. The shared ChatGPT/Codex allowance rollout in mid-December generated the highest-engagement bug thread in the OpenAI Developer Community (56 comments, #67784), with Pro subscribers reporting weekly allowances exhausted within hours of a reset. Community tools — PromptBill, Codexometer, WorkLedger — emerged specifically because the official dashboard could not answer basic questions.

Promotional credit expiry adds a new dimension to that picture. Where the shared-allowance problems involve credits being consumed faster than expected, #71993 involves credits being destroyed entirely on a schedule the user was never shown. The financial impact is potentially larger: a user who paced their usage against a remaining balance they expected to hold for weeks or months had no mechanism to detect that the balance had an expiry at all.

## What to do if you are affected

There is no current recovery path. Promotional credits that have expired are not reinstated under any documented policy, and no OpenAI response to #71993 has been posted as of the time of writing. The practical steps available are:

- **File a support ticket** referencing #71993. If a significant balance was lost, a ticket creates a record. Reinstatement is not guaranteed but is the only path to escalation.
- **Check remaining credits before any known expiry boundary.** End-of-month, end-of-quarter, and year-end transitions are the likeliest expiry triggers for promotional grants. Without a visible date, treating these dates as expiry candidates is the safest assumption.
- **Monitor community threads.** If OpenAI introduces a grace-period policy or visible expiry dates, the developer community will surface it before official documentation is updated.

## What a fix looks like

The three requests in #71993 are a minimum viable change, not a stretch goal. Expiry dates on credit grants are a standard feature of every billing system that offers promotional balances. The implementation cost is low; the user-experience impact is significant.

A more complete fix would also address the broader dashboard-transparency gap surfaced in #71987 and throughout December 2026: a breakdown of consumption by source (Codex CLI, Desktop background pings, MCP startup, "Unknown"), running totals against each credit type, and export capabilities for users who need to audit their own usage. Until those features exist, users with promotional balances are operating without the information they need to protect them.

## Current status

Issue #71993 is open as of 1 January 2027. No OpenAI response has been posted. Related issues #71987 and #71873 are also open with no official response. The v0.181.0 stable release — the most plausible vehicle for billing-dashboard improvements — has not shipped. The first working week of January 2027 is the earliest plausible window for any movement.

[^1]: Issues covered in this article: #71993 (1 January 2027, promotional credits expired silently at midnight), #71987 (usage dashboard "Unknown" consumption), #71873 (promotional credits carry no visible expiry date). All three are open with no OpenAI response as of the time of writing.
