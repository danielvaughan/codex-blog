---
title: "Your Codex Quota Can Now Jump Up as Well as Down — And Nobody Knows Why"
date: 2026-12-22T11:00:00+00:00
last_modified_at: 2026-12-25T11:06:37Z
tags:
  - codex-cli
  - quota
  - billing
  - sol
  - allowance
  - v0.179.0
  - community-report
  - model-routing
copy_edited: true
---
# Your Codex Quota Can Now Jump Up as Well as Down — And Nobody Knows Why

For several weeks, Codex users have been filing issues about allowance draining faster than expected. Cold-start quota consumption (#69340), idle resets to zero (#69778), and unexplained depletion during long sessions have all been documented. On 22 December 2026, a new dimension was added: the allowance is now moving in both directions without explanation. One user's quota jumped from 14 % to 49 % between sessions with no corresponding top-up event.[^1] At the same time, users who have migrated to Sol 6.2 are reporting that it burns through quota faster than Astra 6.3 did.[^2]

**Scope.** This article is based on two GitHub issues (#70044 and #70024) as summarised in the internal changelog sweep at ~09:30 UTC on 22 December 2026. The issues were not read directly. All figures are as reported by the users who filed the issues. The cause of the upward jump has not been confirmed by OpenAI.

## The upward jump: issue #70044

The allowance meter has always been expected to go in one direction: down. Users top up, the meter starts high, tasks consume it, the meter falls. The mental model is a fuel gauge.

Issue #70044 breaks that model. The reporter observed their allowance sitting at 14 % — low but not empty — and then, without initiating any top-up, watched it register at 49 % on the next session check. No purchase email arrived. No OpenAI support interaction occurred. The jump had no visible cause.

There are several possible explanations, none confirmed. OpenAI may have issued a service credit in response to a previous over-consumption report (the quota drain issues have been open and high-profile for weeks). The allowance calculation may have been corrected on the backend after a measurement error. Or the same non-determinism that has been draining allowances is capable of moving the meter in either direction, depending on some race condition in the quota accounting service.

The last possibility is the most troubling. If allowance is not a reliable counter — if it can move up or down independently of user actions or top-ups — then users cannot use it to reason about their actual consumption or remaining capacity. It becomes a rough indicator at best.

## Sol 6.2 burns faster: issue #70024

The second issue arrives with worse timing. Issue #70024 reports that GPT-6.2 Sol burns through the allowance faster than GPT-6.3 Astra did. Users have been switching to Sol 6.2 since it became available, and several are reporting that sessions which were sustainable on Astra are now depleting the allowance within hours.

This matters immediately because of the 23 December auto-switch. Any existing thread that is running on GPT-5.6 Sol or GPT-5.6 Terra will silently advance to GPT-6.2 Sol or GPT-6.1 Terra on the user's next message, with no confirmation prompt.[^3] Users who have never deliberately chosen Sol 6.2 will find themselves on it from Wednesday.

If Sol 6.2 genuinely burns allowance faster — either because it uses more reasoning tokens per turn, or because the quota accounting treats it differently — then the auto-switch will push users onto a more quota-intensive model without warning them that the economics have changed.

## What the combination means

A meter that can jump in either direction, combined with a model switch that changes the burn rate without user consent, is a difficult situation to reason about. Users who have built their workflows around a rough understanding of how long a given allowance lasts will need to recalibrate after 23 December. Users who were already filing quota drain issues should expect those issues to become harder to diagnose.

The practical advice is narrow but clear: before Wednesday, verify your current allowance level. If you are on a thread using GPT-5.6 Sol or Terra, expect the first message after the switch to land you on Sol 6.2 or Terra 6.1. If your allowance drops faster than expected in the following days, that is consistent with what issue #70024 reports, and filing a new issue with a before/after comparison is the most useful data point you can contribute.

---

[^1]: Issue #70044 — Allowance jumped UP from 14% to 49% unexpectedly (22 December 2026), as summarised in the internal changelog sweep at ~09:30 UTC.
[^2]: Issue #70024 — Sol 6.2 burns quota faster than Astra 6.3 did; users burning out allocations in hours (22 December 2026), as summarised in the internal changelog sweep at ~09:30 UTC.
[^3]: See: ["GPT-5.6 Sol and Terra Threads Auto-Switch to GPT-6.2 and GPT-6.1 on 23 December — No Confirmation Prompt"](https://danielvaughan.com/codex-resources/articles/2026-12-21-gpt-56-sol-terra-auto-switch-dec-23-what-codex-users-need-to-know/) (21 December 2026).
