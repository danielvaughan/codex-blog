---
title: "8.59x Reasoning Variance: Why Identical Prompts Can Cost 9x More Tomorrow"
date: 2026-12-21T19:00:00+00:00
last_modified_at: 2026-12-25T10:27:01Z
tags:
  - codex-cli
  - billing
  - reasoning
  - gpt-6-3-astra
  - quota
  - non-determinism
  - v0.179.0
  - community-report
copy_edited: true
---
# 8.59x Reasoning Variance: Why Identical Prompts Can Cost 9x More Tomorrow

GitHub issue #69758, filed on 21 December 2026 at 06:41 UTC, describes a finding that makes Codex Pro allowance budgeting structurally impossible for heavy users of GPT-6.3 Astra Max: the same three prompts, run in two separate fresh chats on the same day, consumed 8.59 times as many reasoning tokens in one chat as in the other.[^1] The prompts were identical. The chats were fresh (no prior context). The model tier was the same. The only variable was the session.

**Scope.** This article reads issue #69758 as described in the 21 December ~09:30 UTC changelog sweep. The issue was not read directly. The 8.59x multiplier is as reported; I cannot verify the measurement methodology, the specific prompts used, or whether the reporter controlled for factors such as system prompt variation, background plugin state, or time-of-day capacity differences. All inferences beyond the reported facts are labelled.

## What non-deterministic reasoning token consumption means

Large language model responses have always been non-deterministic in their text output — the same prompt run twice will usually produce different words. That is expected and generally acceptable. What is not expected is non-determinism in token consumption at the reasoning layer.

In Codex's model tier with Astra Max, the reasoning layer is the extended thinking process that runs before the visible response. Reasoning tokens are consumed internally — the user sees the output but not the reasoning trace — and they count against the allowance. The cost of a prompt to the user's quota is therefore: (input tokens) + (reasoning tokens) + (output tokens). Users can observe input and output tokens; reasoning tokens are opaque.

If reasoning token consumption is non-deterministic across fresh chats on identical prompts, there is no stable relationship between prompt complexity and session cost. A user who ran a task yesterday for X units of allowance cannot assume that running the same task today will cost X units. It may cost 8.59X.

## The 8.59x figure in context

The reporter describes using three prompts in each of two fresh chats — a small, controlled comparison. With three prompts, the variance is concentrated: the 8.59x ratio is not an average across dozens of tasks but a direct comparison of the same three prompts under identical declared conditions. That specificity makes the finding more striking than a vague "it costs more sometimes."

For calibration: if a standard fresh chat on a typical development task consumes one hour of the five-hour rolling allowance, an 8.59x variance means the same task could consume between roughly 35 minutes and five hours depending on which end of the distribution the session lands on. At the high end, a single task run would exhaust the entire allowance before the user submits a second prompt.

The December billing cluster has established other quantified data points for context: cold-start drain at 10x expected rate (#69340), 100% quota in 18 minutes resuming a long thread (#69529), and 6,202 model calls in 35 turns (#69466).[^2] The reasoning variance in #69758 adds a fourth quantified data point and extends the picture from "cost is high" to "cost is unpredictable."

## Why fresh chat matters

The reporter specifies fresh chats — sessions with no prior context. This is a methodologically important detail because it eliminates the most obvious explanation for cost variance: compaction. As a Codex session grows, context compaction compresses the history to fit within the context window. Compaction adds token overhead. A session that has been running for two hours and has been compacted multiple times will cost more per prompt than a fresh session, all else equal.

By using fresh chats for both runs, the reporter removes compaction as a confound. The variance in reasoning tokens they observed is not explained by session history. It is a property of the reasoning layer itself under identical input conditions.

This matters for diagnosis. A compaction-driven variance would be reproducible and predictable: longer sessions cost more per prompt, and the relationship is roughly monotonic with session length. A reasoning-layer variance that persists across fresh chats suggests something at the model or serving level — either stochastic reasoning depth, variable chain-of-thought length under the same input, or a serving-side factor such as capacity-driven reasoning budget adjustment.

## Three dimensions of cost unpredictability

The changelog sweep that surfaced #69758 makes an editorial observation worth reproducing: reasoning cost is now unpredictable across three independent dimensions simultaneously.

**Per-turn:** Issue #69758 describes 8.59x variance in reasoning tokens within a single fresh chat session, across three prompts. The cost of a single prompt exchange is not predictable before the prompt is submitted.

**Per-session:** Issue #69466 (20 December) describes 6,202 model calls in 35 turns — a runaway session cost that accumulated without the user anticipating it. Session-level cost cannot be extrapolated from per-turn cost.

**Per-cold-start:** Issue #69340 (19 December) describes a ~10x drain during the launch window before any user prompts. The baseline from which any session starts is itself variable.[^3]

The significance of these three being simultaneous is that they cannot be managed by any single mitigation. Watching cost per turn does not catch cold-start drain. Monitoring session total does not reveal per-turn variance before it has accumulated. Checking allowance before launch does not prevent per-session cost explosion. A Pro subscriber who monitors all three vectors simultaneously is doing so without tooling support — Codex does not currently expose reasoning token counts per turn or flag non-deterministic cost variance.

## The model tier as a factor

Issue #69758 specifically involves GPT-6.3 Astra Max — the highest reasoning effort tier. The "Max" designation in Astra indicates the extended reasoning budget: Codex is configured to use the full available reasoning capacity for each turn, rather than a medium or high effort level.

A reasoning model at Max effort will inherently use more reasoning tokens per turn than the same model at lower effort. But the 8.59x variance the reporter describes is not explained by effort level alone — the effort level was constant across both fresh chats. What varies is how many tokens the extended reasoning process consumed for the same input at the same effort level.

This raises a question the issue does not answer: does the variance narrow at lower effort levels (High, Medium)? If the 8.59x variance is specific to Max effort's fully open-ended reasoning budget, it would suggest that Astra Max's reasoning depth is highly sensitive to initial sampling conditions. If the variance exists at Medium effort as well, it would indicate a more fundamental unpredictability in the reasoning layer across all effort settings.

The practical implication: users who switch from Astra Max to Astra High or Medium as a cost-control measure may find that the variance persists, only at a lower absolute cost. Or they may find the variance collapses. Without data on lower effort levels, the choice is a guess.

## Practical response

**Measure your own variance.** The reporter in #69758 ran a controlled three-prompt comparison across two fresh chats. This is reproducible. Run your most expensive typical task in two or three sequential fresh chats and compare the allowance consumption per run. If you observe significant variation, you have corroborating data for the report.

**Use lower reasoning effort as a cost-floor experiment.** If you are using Astra Max for tasks that may not require extended reasoning (straightforward code generation, file edits, documentation), switching to Astra High or Medium reduces the absolute cost and may also reduce variance. The trade-off is in output quality for tasks that genuinely benefit from extended reasoning.

**Budget conservatively.** Until the variance mechanism is understood and either fixed or disclosed, budget as if each fresh chat might land at the high end of the distribution. If your work requires five sessions, budget as if each session may consume the full allowance — and treat anything remaining as a bonus rather than an expectation.

**File a corroborating report with your three-prompt comparison.** Issue #69758 is a single reporter with a specific finding. If additional reporters confirm 8x+ variance on fresh-chat identical-prompt comparisons, the statistical weight of the claim increases and the likelihood of a prioritised engineering response improves.

---

[^1]: GitHub issue #69758 (21 December 2026, 06:41 UTC): GPT-6.3 Astra Max used 8.59x as many reasoning tokens in one fresh chat as in another chat on the same three prompts. Surfaced in the 21 December ~09:30 UTC changelog sweep; not read directly.
[^2]: "Three Ways Your Codex Quota Can Destroy Itself (And None of Them Are You Typing)" (2026-12-21), `articles/2026-12-21-three-ways-codex-quota-destroys-itself-69340-69778-69755.md`. GitHub issue #69466 (20 December 2026): 6,202 model calls in 35 turns.
[^3]: "The Cold-Start Tax: Codex Is Draining Your Allowance Before You Type a Word" (2026-12-21), `articles/2026-12-21-codex-cold-start-tax-allowance-drain-before-first-prompt-69340.md`. GitHub issue #69340 (19 December 2026).
