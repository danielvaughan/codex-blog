---
title: "Cyber Refusal Fallback: How Codex Now Escapes Its Own Safety Filter"
date: 2026-12-21T14:00:00+00:00
last_modified_at: 2026-12-25T10:08:06Z
tags:
  - codex-cli
  - safety
  - daybreak
  - cyber-policy
  - refusal
  - fallback
  - v0.180.0-alpha
  - guardian-v3
  - false-positive
  - community-report
copy_edited: true
---
# Cyber Refusal Fallback: How Codex Now Escapes Its Own Safety Filter

PR #69251, merged into the v0.180.0 alpha stream on 18 December 2026, introduces the first concrete engineering response to the Daybreak false-positive arc: when a `cyber_policy` refusal fires, Codex can now automatically fall back to an alternative model for one retry, without requiring the user to intervene.[^1] The fix is in alpha only. As of 21 December, users on v0.179.0 stable remain fully exposed to the same FP pattern that has accumulated 21-plus days of community reports.

**Scope.** This article is based on the PR description as summarised in the December 21 weekly KB update and the December changelog sweeps. I did not read PR #69251, issue #69240, or any of the linked Daybreak FP issues directly. All mechanistic descriptions are inferred from summary descriptions and the broader Guardian architecture as documented in earlier KB material. Claims are labelled as inference where appropriate.

## The problem the fix addresses

The Daybreak false-positive cluster began in late November 2026. It describes a pattern in which GPT-6.3 Astra's `cyber_policy` safety classifier triggers on entirely legitimate development tasks, refusing to assist and providing no retry path.[^2]

The affected domains are broad and have widened with each week of reports. By December 21, confirmed false-positive domains include C++ firmware development, defensive security research, pull-request reviews after long context, Ruby compiler review (19 consecutive blocks, documented in issue #69240), CUDA inference-engine debugging, CI/CD integration testing in isolated VMs, Apache Airflow regression testing, local C++ correctness audits, and medieval manuscript analysis involving the Voynich manuscript.[^3]

The common thread is not content that resembles offensive tooling. It is content that includes enough technical depth or enough domain-adjacent vocabulary — compiler internals, infrastructure scripts, cryptographic analysis — that the classifier fires on intent signals it cannot accurately distinguish from genuine cyber-threat prompts.

Before PR #69251, there was no programmatic escape hatch. The refusal was final. Users either restarted the session with a less capable model selected explicitly, tried rephrasing the prompt, or gave up. The `cyber_policy` gate did not offer a retry on a different model; it simply stopped.

## What the fallback does

PR #69251 adds a one-time model fallback triggered by an eligible `cyber_policy` refusal. When the classifier fires and determines the refusal is eligible for the fallback path, Codex automatically retries the refused request on an alternative model — without the user needing to do anything.[^4]

The description says "one-time." This is a meaningful constraint. It means the fallback is a single automatic retry per refusal event, not an open-ended bypass loop. If the alternative model also refuses, the user is back to the original failure mode. The intent appears to be to handle the class of false positives where the refusal fires on the primary model but would not fire on a less restrictive alternative — the gap between GPT-6.3 Astra's calibration and that of an older or less safety-tuned model.

The word "eligible" is also load-bearing. Not every `cyber_policy` refusal triggers the fallback. Some subset of refusals — presumably those the system can identify as more likely to be false positives, based on signals in the session or the request — qualify. The eligibility criteria are not described in the available summaries.

## Guardian v3 and the broader safety overhaul

PR #69251 arrived alongside a larger Guardian v3 safety overhaul that merged in a single session on the evening of December 18, comprising six PRs (#69232–#69245).[^5]

The Guardian v3 changes, as summarised, centralise transcript tracking, replay actor history in shadow reviews, limit evidence to user intent rather than ambient session content, budget transcript evidence for incoming review mail, and preserve the transcript cursor when forking reviewers. These are architectural changes to how Guardian accumulates and weights evidence before making a refusal decision.

The significance is directional: the changes suggest that at least part of the Daybreak FP problem was Guardian considering too much ambient context — session history, file content, prior tool calls — when evaluating the safety of a specific prompt. By limiting evidence to user intent and preserving transcript cursor state across forks, Guardian v3 narrows the evidence window, which should reduce the rate at which legitimate prompts inherit guilt by association from surrounding context.

This is not a confirmed root-cause analysis. It is an interpretation of the PR descriptions that is consistent with what the community has reported — that refusals often fire after long sessions, in the context of large PRs or complex codebases, and rarely on the same prompt in a fresh short session.

## Why the fix is alpha-only

PR #69251 merged into the v0.180.0 alpha stream. v0.180.0 had reached alpha.8 by December 18; no stable release has shipped since v0.179.0 on December 17.[^6]

The gap between alpha and stable matters for a safety-system change. The fallback mechanism introduces a path where a refused request reaches a second model rather than terminating. If the eligibility criteria are miscalibrated, the fallback could inadvertently route genuinely unsafe requests past a refusal that was correct. A conservative release strategy — shipping to alpha first, monitoring for eligibility errors, then promoting to stable — is defensible even if frustrating for users who have been blocked for three weeks.

That said, the community's position is documented: 21-plus days without a stable fix while the FP cluster has expanded to include academic research on historical documents is a credibility problem. The fallback arriving in alpha on day 21 is better than nothing, but the people it most needs to help — stable-channel users on corporate or managed machines who cannot or will not install alpha builds — remain unprotected.

## What users on stable can do now

**Keep sessions short.** The FP pattern fires more reliably in long sessions with large accumulated context. Sessions under approximately 300K tokens are substantially less likely to trigger the classifier on legitimate prompts. This is a workaround, not a fix, but it is the most reliably effective mitigation available on stable.

**Split large PR reviews.** The PR review case — documented in several Daybreak FP reports — involves sending a large diff as context. Breaking a large review into smaller focused passes reduces the per-request context burden and lowers the probability of the classifier firing on accumulated vocabulary.

**Stage security-adjacent prompts separately.** Prompts that mention security tooling, infrastructure test code, or cryptographic operations are more likely to trigger the classifier regardless of intent. Where possible, keep those prompts in a separate session from the main development work, so that a refusal does not interrupt unrelated task flow.

**Switch to GPT-6.2 Sol for sessions that repeatedly block.** GPT-6.3 Astra carries the most aggressive `cyber_policy` calibration in the current model family. GPT-6.2 Sol has a more conservative safety posture but significantly lower FP exposure in the documented domain list. For work that repeatedly triggers refusals with Astra, switching models for the duration is a faster mitigation than the workarounds above.

**Install v0.180.0 alpha if the work is critical.** For users who cannot afford the productivity loss from repeated FP blocks, the alpha channel is accessible. The fallback fix ships with Guardian v3, which is the most substantive safety overhaul in the December cycle. The risk of alpha instability is real — particularly given the per-turn token budget fix and daemon reconnect changes also in this alpha cycle — but for users already losing hours to FP blocks on stable, the tradeoff may be worth it.

## Open questions

The PR description does not answer several questions that matter for understanding the long-term fix:

**What determines eligibility?** The one-time fallback applies only to "eligible" refusals. If the eligibility gate is narrow — covering only a small proportion of FP cases — the practical improvement on stable will be modest even after the fix lands. The community needs transparency on what qualifies.

**Which alternative model receives the retry?** The fallback routes to "an alternative model." Whether that is a fixed model, a user-configurable preference, or a dynamically selected alternative is not described. This matters for users who have specific model constraints from their organisation.

**Is Guardian v3 sufficient without the fallback?** Guardian v3's architectural changes may reduce the FP rate independently of the fallback mechanism. If so, the fallback is a last-resort safety net for a problem that Guardian v3 mostly solves. If not, the fallback is the primary fix and Guardian v3 is an infrastructure improvement. The distinction affects how quickly users on stable can expect relief.

## Relationship to the broader December arc

The cyber-refusal fallback and Guardian v3 are the first named engineering responses in the Daybreak FP arc. They arrive on day 21 of a cluster that began before the November 30 weekly update, expanded through December 7 and December 14, and reached its widest documented scope this week.

The fix is real. The timeline is longer than the community's patience. The question going into the Christmas and New Year break is whether v0.180.0 stable — which would bring the fix to all users — ships before mid-January, or whether the January KB sweep opens with the same watch-list item it has carried since the week of November 30.

---

[^1]: PR #69251 (December 18 2026): cyber-refusal one-time fallback, merged into v0.180.0 alpha stream. Summarised in the December 21 weekly KB update; not read directly.
[^2]: The Daybreak false-positive cluster is documented across the November 30, December 7, December 14, and December 21 weekly KB updates.
[^3]: Issue #69240 (December 2026): 19 consecutive `cyber_policy` blocks during Ruby compiler review with GPT-6.3 Astra. Issue #69481: medieval manuscript analysis (Voynich manuscript) refused. Surfaced in the December 21 weekly KB sweep; not read directly.
[^4]: PR #69251 description as summarised in `notes/2026-12-21-weekly-kb-update.md` section 4.
[^5]: Guardian v3 overhaul: PRs #69232–#69245, merged December 18 evening 2026. Summarised in `notes/2026-12-21-weekly-kb-update.md` section 4.
[^6]: Codex v0.180.0 alpha cycle opened December 17 2026; reached alpha.8 by December 18. v0.179.0 stable shipped December 17 2026 at 22:51 UTC. See `articles/2026-12-18-codex-v0179-stable-sidebar-toggle-vim-copy-sandbox-retry-approval-cloud-pins.md`.
