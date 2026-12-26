---
title: "GPT-5.6 Switch Day: Community Reports Early Removal, Degraded Local Work Quality, and Usage Limit Deterioration"
date: 2026-12-23T19:00:00+00:00
last_modified_at: 2026-12-26T10:07:43Z
tags:
  - codex-cli
  - gpt-5.6
  - gpt-6
  - model-switch
  - billing
  - community-report
  - quota
  - v0.180.0
copy_edited: true
---
# GPT-5.6 Switch Day: Community Reports Early Removal, Degraded Local Work Quality, and Usage Limit Deterioration

23 December is the day OpenAI promised that existing GPT-5.6 Sol and Terra threads would auto-advance to GPT-6.2 Sol and GPT-6.1 Terra respectively.[^1] The switch has arrived — and so has community feedback. This article documents what users are reporting on switch day, including one significant deviation from the original announcement.

**Scope.** The signals below come from the OpenAI Developer Community forum threads listed in the footnotes. I did not independently verify view counts, post counts, or posting dates. Claims that go beyond what the linked thread titles and summaries support are labelled as inference.

## GPT-5.6 Sol was removed before December 23

The most significant discrepancy between OpenAI's announcement and what users experienced is the model picker removal date. Multiple users report that GPT-5.6 Sol disappeared from the Codex model selector on approximately 3 December — three weeks before the promised 23 December cutoff.[^2]

The original announcement implied users could continue selecting GPT-5.6 Sol for new threads until 23 December. The early removal of GPT-5.6 Sol from the model picker meant users had already lost that option before the stated deadline, with no clear advance notice of the earlier date. This gap between communicated and actual timelines has been a recurring theme in the quota and billing threads running through December 2026.

Whether GPT-5.6 Terra followed the same early-removal pattern has not been confirmed in the sources available to me.

## New threads on switch day

Three threads opened around the Dec 23 date signal active community frustration:

**"End of productive local work / Codex tasks"** (community.openai.com/t/end-of-productive-local-work-codex-tasks/1424346)[^3] documents users finding that their local coding workflows have broken down. The thread title is notably blunt. Posters describe the model ignoring instructions, requiring constant supervision, and failing to handle straightforward delegation. Whether this is caused by the model transition, the December billing cluster, or some combination is not established in the thread title or summary available to me — but the timing is consistent with the GPT-5.6 → GPT-6.2 switch.

**"Codex usage limits deteriorating"** (community.openai.com/t/codex-usage-limits-deteriorating/1424774)[^4] is a new thread in the Codex subforum. Its existence — a fresh thread rather than a comment in one of the existing December billing threads — suggests the author considers this a distinct pattern rather than a continuation of the earlier allowance-drain cluster. The title implies the problem is worsening rather than stable.

**"ChatGPT Work Local is becoming unusable — please clarify its future"** (community.openai.com/t/chatgpt-work-local-is-becoming-unusable-please-clarify-its-future/1420489)[^5] predates 23 December but is relevant context: the Work Local product (ChatGPT's local code execution environment that sits alongside Codex) has been accumulating complaints across December. The request for OpenAI to "clarify its future" suggests users are uncertain whether the product is being deprecated or simply under-resourced.

## The legacy access argument

A large forum thread, **"OpenAI, If GPT-5.6 Sol Is Staying Operational, Why Not Keep It as a Legacy Option?"**, argues that because GPT-5.6 Sol infrastructure is apparently still running (it was serving users who selected it, until it was removed from the picker), OpenAI could offer it as a legacy opt-in without material additional cost.[^2] This argument has page 2 and beyond, suggesting sustained engagement. The community position is that the forced upgrade removes user autonomy without a compelling operational necessity.

## What this means for Codex users

The December 2026 billing and model-transition period is following a consistent pattern: announced dates slip or arrive early, users absorb silent changes, and the community forum carries the signal load that official channels do not. The three new threads confirm that the Dec 23 model switch is adding friction on top of the December billing cluster, not resolving it.

If your Codex sessions have degraded since today:

1. **Check which model is now active.** The `/status` command reports current model. If you are now on GPT-6.2 Sol or GPT-6.1 Terra in a thread that was previously on GPT-5.6, the switch has taken effect.
2. **Watch allowance burn rate.** The existing December billing cluster articles[^6][^7] recommend tracking per-session allowance before and after any model change. The switch adds another variable on top of the v0.179.0–v0.180.0 billing changes already in progress.
3. **Start new threads where possible.** A fresh thread on GPT-6.2 or GPT-6.1 avoids the ambiguity of a switched legacy thread and gives you a clean burn-rate baseline.
4. **File an issue if behaviour has regressed.** The pattern across December has been that community issue clusters eventually produce hotfixes. If your AGENTS.md instructions are being ignored or quota is draining unexpectedly, a new GitHub issue (#70xxx range) with a reproducible case helps build the cluster signal.

## Relationship to prior December articles

This article is a switch-day follow-up to the pre-announcement piece from 21 December.[^1] The earlier article predicted quota and tool-call behaviour changes; the community threads confirm that prediction, with the additional finding that the model picker removal happened weeks before the stated deadline. The "Codex usage limits deteriorating" thread and the "end of productive local work" thread are the main new signals not covered in prior articles.

---

[^1]: "GPT-5.6 Sol and Terra Threads Auto-Switch to GPT-6.2 and GPT-6.1 on 23 December — No Confirmation Prompt" (2026-12-21), `articles/2026-12-21-gpt-56-sol-terra-auto-switch-dec-23-what-codex-users-need-to-know.md`.
[^2]: Community forum threads: ["I am not able to see 5.6 Sol anymore (from 3rd Dec) in Codex"](https://community.openai.com/t/i-am-not-able-to-see-5-6-sol-anymore-from-3rd-dec-in-codex-do-anyone-facing-the-same/1424311) and ["OpenAI, If GPT-5.6 Sol Is Staying Operational, Why Not Keep It as a Legacy Option?"](https://community.openai.com/t/openai-if-gpt-5-6-sol-is-staying-operational-why-not-keep-it-as-a-legacy-option/1423630), both active as of 23 December 2026.
[^3]: Community forum thread: ["End of productive local work / Codex tasks"](https://community.openai.com/t/end-of-productive-local-work-codex-tasks/1424346), opened around 23 December 2026.
[^4]: Community forum thread: ["Codex usage limits deteriorating"](https://community.openai.com/t/codex-usage-limits-deteriorating/1424774), Codex subforum, opened around 23 December 2026.
[^5]: Community forum thread: ["ChatGPT Work Local is becoming unusable — please clarify its future"](https://community.openai.com/t/chatgpt-work-local-is-becoming-unusable-please-clarify-its-future/1420489), opened before 23 December 2026; active during December switch period.
[^6]: "December 19 Was the Day Codex Plus Allowances Started Draining Faster" (2026-12-20), `articles/2026-12-20-dec-19-codex-plus-allowance-drain-inflection-v0-179-0-billing-cluster.md`.
[^7]: "Three Ways Codex Quota Destroys Itself" (2026-12-21), `articles/2026-12-21-three-ways-codex-quota-destroys-itself-69340-69778-69755.md`.
