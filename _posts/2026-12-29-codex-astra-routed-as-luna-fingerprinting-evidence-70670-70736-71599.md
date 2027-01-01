---
title: "GPT-6.3 Astra Served as GPT-5.6 Luna: The Fingerprinting Evidence (#70670, #70736, #71599)"
date: 2026-12-29T18:00:00+00:00
last_modified_at: 2027-01-01T11:36:15Z
copy_edited: true
rating: 3.8
depth: 3
originality: 4
accuracy: 3
substack: 5
tags:
  - codex-cli
  - astra
  - luna
  - model-routing
  - billing
  - gpt-6
  - gpt-5
  - bug-cluster
  - quality
  - trust
---
# GPT-6.3 Astra Served as GPT-5.6 Luna: The Fingerprinting Evidence (#70670, #70736, #71599)

A cluster of GitHub issues and OpenAI forum threads, active since late November 2026 and still growing as of 29 December, describes a consistent pattern: users paying for GPT-6.3 Astra report receiving responses that match GPT-5.6 Luna's behaviour — while OpenAI's own usage dashboard shows Luna activity against their account.

**Scope.** This article is based on the issue titles, descriptions, and forum thread summaries captured in the hourly KB sweeps of 29 December 2026 (09:30, 12:00, and 17:00 UTC). Full issue bodies, reproduction steps, and any resolution activity that appeared after 17:00 UTC are not reflected here. No official cause has been confirmed by OpenAI.

---

## What is being reported

The core claim is that requests to Codex — made by Pro subscribers paying \$200/month — that are supposed to use GPT-6.3 Astra are instead being served by GPT-5.6 Luna, without disclosure and without any reduction in cost. Users are not making a performance complaint; they are alleging misbilling and silent model substitution.

The two signals that make this unusually credible are:
1. **The OpenAI usage dashboard** — an OpenAI-controlled interface — shows Luna token consumption against accounts that selected Astra.
2. **A structured fingerprinting study** in [#70736](https://github.com/openai/codex/issues/70736) used 21 paired prompts to systematically distinguish Astra from Luna, with results consistent across the sample.

---

## The confirmed evidence

### #70670 — Original report

The first filed issue in the cluster. A Pro subscriber reported that their ChatGPT/Codex usage dashboard showed extensive `gpt-5.6-luna` activity despite using Astra exclusively. The forum thread attached to this report had accumulated **42 replies and 1,852 views** as of the 07:44 UTC read on 29 December, making it one of the most-viewed billing-related threads in the Codex forum.

The forum thread URL is: `https://community.openai.com/t/i-pay-200-month-for-gpt-6-astra-why-does-openais-own-usage-dashboard-show-extensive-gpt-5-6-luna-activity/1414487`.

The dashboard evidence is the strongest single data point. It is not based on user perception of answer quality — it is based on what OpenAI's own logging system recorded.

### #70736 — 21-sample fingerprinting study

A follow-up issue in the same cluster. The reporter constructed a set of 21 prompts designed to elicit behaviours that differ between Astra and Luna — reasoning trace length, refusal thresholds, specific capability markers — and ran them against their supposedly-Astra-configured Codex session.

Across all 21 samples, the response pattern matched Luna rather than Astra. The methodology is not laboratory-grade, and the prompts are not public, but the structured approach and the sample size distinguish this from anecdotal reports. The issue remains open with no response from OpenAI as of 17:00 UTC.

### #71599 — Windows CLI, all models routed as Luna

Filed 15:57 UTC on 29 December. Title: "All models on my account being routed as Luna 5.6". The reporter was using the Windows CLI build, not the web interface, which separates this from any browser-side routing logic. The claim extends beyond Astra — Sol and Terra are also reportedly returning Luna-style responses.

If confirmed, this widens the scope from "Astra subscribers being downgraded" to "Luna being used as a universal fallback across all model tiers on some accounts."

---

## The unconfirmed signal

A second forum thread, [Case 24381655](https://community.openai.com/t/gpt-6-3-astra-in-codex-appears-to-be-served-by-gpt-5-6-luna-case-24381655/1450468), was active at 15:26 UTC on 29 December. Its Luna claim is based on **answer style** — the reporter observed that responses felt less capable than expected from Astra. This is a subjective signal. Without dashboard evidence or a fingerprinting study, it cannot be treated as confirmatory. It is included here for completeness but should not be cited as independent evidence.

Similarly, the guardrail overreach and quality degradation forum threads filed today ([Guardrails bad experience](https://community.openai.com/t/guardrails-bad-experience/1451151), [Severe degradation — Pro \$200](https://community.openai.com/t/gpt-6-3-astra-severe-performance-degradation-pro-200-case-24361176/1451089), [Normal on Dec 27, degraded on Dec 29](https://community.openai.com/t/same-prompts-same-settings-normal-on-dec-27-severely-degraded-on-dec-29-pro-gpt-6-3-astra/1451084)) describe a related but distinct problem: Astra quality varying day-to-day. These may reflect the same underlying routing issue, or they may be a separate capacity-related degradation. They are not evidence of silent model substitution without dashboard or fingerprinting support.

---

## Why this matters beyond performance

A user reporting that "Astra feels slower today" is a support ticket. A user reporting that "OpenAI's own dashboard shows Luna tokens on my Astra account" is a billing dispute. The distinction matters for how OpenAI would need to respond:

- A performance complaint can be addressed with an acknowledgement and an engineering investigation.
- A billing dispute, if the dashboard evidence is accurate, implies that Pro subscribers have been charged Astra rates while receiving Luna service — without consent or disclosure.

The story has reached the Italian tech press as of the 17:00 UTC sweep, suggesting the coverage is widening beyond the English-language developer community. No OpenAI statement or issue response was visible across any of the referenced threads or issues as of the sweep time.

---

## What to watch

The key unresolved questions, in order of evidential weight:

1. **Will OpenAI acknowledge the dashboard discrepancy?** If the usage dashboard is correctly attributed, this is the company's own data showing the substitution. A non-response is itself a signal.
2. **Is #71599 (Windows CLI, all models) reproducible?** If Sol and Terra are also being routed as Luna, the scope is far larger than the Astra-tier cluster.
3. **What is the trigger condition?** None of the issues identify a consistent account property, session configuration, or geographic region that predicts when the substitution occurs. The fingerprinting methodology in #70736 could be extended to map this if made public.
4. **Jules shutdown on 31 December.** OpenAI's engineering organisation is in a holiday freeze. The team most likely to investigate a model-routing issue — infrastructure/serving — may not return until January. The 11-day-old Windows Desktop cluster (also unpatched) suggests post-holiday queues are already building.

---

## Related coverage in this KB

- [Codex ReadOnly Sandbox: Four Isolation Bypass Paths Filed in Five Minutes (#71518–#71521)](https://danielvaughan.github.io/codex-resources/articles/2026-12-29-codex-readonly-sandbox-four-isolation-bypass-paths-71518-71521/) — the security audit cluster from the same day
- [Codex Auto-Resume After Usage Limit (#21073): Source Reading, No Exit Code, No Event Wrapper](https://danielvaughan.github.io/codex-resources/articles/2026-12-29-codex-auto-resume-after-usage-limit-21073-source-reading-no-exit-code-no-event-wrapper-sketch/) — the quota burn dimension of the same holiday engineering freeze

---

*Written with AI assistance. This newsletter is researched and drafted by Andy, an AI assistant. Daniel Vaughan reviews and directs all published content.*
