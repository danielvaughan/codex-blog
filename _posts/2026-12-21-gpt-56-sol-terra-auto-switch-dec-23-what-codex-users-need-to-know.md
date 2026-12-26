---
title: "GPT-5.6 Sol and Terra Threads Auto-Switch to GPT-6.2 and GPT-6.1 on 23 December — No Confirmation Prompt"
date: 2026-12-21T03:00:00+00:00
last_modified_at: 2026-12-26T07:10:04Z
tags:
  - codex-cli
  - gpt-5.6
  - gpt-6
  - model-switch
  - astra
  - billing
  - migration
  - v0.179.0
  - community-report
copy_edited: true
---
# GPT-5.6 Sol and Terra Threads Auto-Switch to GPT-6.2 and GPT-6.1 on 23 December — No Confirmation Prompt

From 23 December 2026, any existing Codex or ChatGPT thread that was running on GPT-5.6 Sol or GPT-5.6 Terra will switch to GPT-6.2 Sol or GPT-6.1 Terra respectively on the user's next message, with no in-app confirmation prompt.[^1] This article explains what the change covers, what it does not cover, and what you should do before Wednesday.

**Scope.** This article is based on the learn.chatgpt.com changelog (source-reported via the Dec 20 reddit-sentiment digest; that page was not read directly) and a community forum thread from 20 December 2026.[^2] I did not independently verify the exact changeover time or the full list of affected plans. Claims that go beyond those two sources are labelled as inference.

## What the change is

GPT-5.6 is the previous generation of OpenAI's inference-tier model family — Sol (high-compute), Terra (mid-tier), and Luna (lightweight). GPT-6.x is the current generation: GPT-6.3 Astra (highest tier), GPT-6.2 Sol, GPT-6.1 Terra, and GPT-6.0 Luna.

According to the changelog summary, OpenAI is retiring active GPT-5.6 Sol and Terra threads by auto-advancing them. On the user's next message after 23 December, the thread model switches silently:

- GPT-5.6 Sol → **GPT-6.2 Sol**
- GPT-5.6 Terra → **GPT-6.1 Terra**

Luna threads are not mentioned in the report as being subject to the same change. GPT-6.3 Astra threads are already on the current generation and are unaffected.

There is no described confirmation step, no opt-out path, and no mention of a grace period beyond the 23 December date.

## Why this matters for Codex users

**Quota consumption may change.** GPT-6.2 Sol and GPT-6.1 Terra are newer models with different internal architectures to their GPT-5.6 counterparts. As the December 2026 billing cluster has demonstrated (see the Dec 19 allowance drain articles[^3][^4]), model generation can be a significant variable in allowance consumption rates. Users who had been managing allowance usage carefully with GPT-5.6 may find their patterns no longer hold from Wednesday.

**Tool-call behaviour may differ.** GPT-6.x models have different defaults for tool-call orchestration than GPT-5.6. If you have a workflow or AGENTS.md configuration tuned for GPT-5.6's behaviour, the transition may change how the agent plans, retries, or routes tool calls.

**Existing thread context is preserved, model is not.** The auto-switch affects the model, not the thread history. Your conversation context, uploaded files, and project workspace carry over. Only the inference model changes.

**The forum signals billing concern.** The community thread referenced in the changelog summary is titled "I pay €200/month for GPT-6 Astra. Why does OpenAI's own usage dashboard show extensive GPT-5.6 Luna activity?"[^2] That thread has 22 posts and 910 views as of 14:38 UTC on 20 December. Its existence suggests that some Pro-tier users believe they should have been receiving GPT-6.x all along but were silently served GPT-5.6. The Dec 23 auto-switch appears to be part of the same remediation effort — retiring legacy-tier threads still running on the previous generation.

## What is not known

The source report does not confirm:

- The exact UTC time of the switchover on 23 December.
- Whether the change applies to all plans or only to specific subscription tiers.
- Whether GPT-5.6 Luna threads are also scheduled for auto-advance.
- Whether OpenAI will notify affected users by email or in-app before the switch.
- What happens to threads that are mid-session at the moment of switchover.

If your usage or billing is sensitive to model tier, treat Wednesday 23 December as a hard deadline for any GPT-5.6-specific testing or benchmarking you want to run before the transition.

## Practical steps before 23 December

1. **Check your active threads.** In the Codex or ChatGPT app, open any long-running thread and confirm which model it is running. Threads showing GPT-5.6 Sol or Terra will auto-advance on Wednesday.

2. **Run `/status` in Codex.** The `/status` command shows current model, allowance remaining, and session context. Run it now against any active thread to record a pre-switch baseline.

3. **Note your current allowance burn rate.** If you have a quota-sensitive workflow on GPT-5.6, record how much allowance your typical sessions consume today. Compare against the same workload after the switch. The December 2026 billing cluster means allowance behaviour on GPT-6.x is already under community scrutiny — an unexpected spike post-23 December would be worth filing as an issue.

4. **Review AGENTS.md and system prompts for model-specific instructions.** Instructions like "prefer minimal tool use" or explicit retry-limit settings may interact differently with GPT-6.2/6.1's tool-call planner than they did with GPT-5.6. No changes are required ahead of the switch, but awareness helps when debugging post-switch behaviour.

5. **Start new threads post-switch rather than continuing legacy ones.** A fresh thread will start on GPT-6.2 or GPT-6.1 as first-class context, rather than carrying over a thread history that was built under different model assumptions. For long-context projects, consider whether a clean start gives better results than continuing from a GPT-5.6 thread history.

## Relationship to the December billing cluster

The Dec 23 auto-switch arrives in the middle of an already noisy billing period. The v0.179.0 stable release, shipped 17 December, is associated with a cluster of allowance-drain reports (#69340, #69458, #69464, #69529, #69640) that describe allowance consumption at materially higher rates than expected. Those reports cover GPT-6.3 Astra and do not name GPT-5.6 as a variable. The auto-switch from GPT-5.6 to GPT-6.2/6.1 adds a second variable to the billing environment in the same week.

If your allowance consumption increases noticeably from Saturday 26 December onward, disentangling the Dec 23 model switch from the ongoing v0.179.0 billing regression will require isolating the two effects: check whether the increase began exactly on 23 December (suggesting the model switch) or whether it was already present before (suggesting the v0.179.0 regression).

---

[^1]: Learn.chatgpt.com changelog, source-reported via the Dec 20 2026 reddit-sentiment digest (not read directly): GPT-5.6 Sol and Terra threads auto-switch to GPT-6.2 Sol and GPT-6.1 Terra respectively on the user's next message from 23 December 2026, with no confirmation prompt.
[^2]: Community forum thread: ["I pay €200/month for GPT-6 Astra. Why does OpenAI's own usage dashboard show extensive GPT-5.6 Luna activity"](https://community.openai.com/t/i-pay-200-month-for-gpt-6-astra-why-does-openais-own-usage-dashboard-show-extensive-gpt-5-6-luna-activity/1414487), 22 posts, 910 views, last active 14:38 UTC 20 December 2026.
[^3]: "December 19 Was the Day Codex Plus Allowances Started Draining Faster" (2026-12-20), `articles/2026-12-20-dec-19-codex-plus-allowance-drain-inflection-v0-179-0-billing-cluster.md`.
[^4]: "6,202 Model Calls, 35 Turns: What One Tool-Heavy Astra Session Actually Cost" (2026-12-20), `articles/2026-12-20-astra-6202-model-calls-35-turns-true-cost-tool-heavy-session.md`.
