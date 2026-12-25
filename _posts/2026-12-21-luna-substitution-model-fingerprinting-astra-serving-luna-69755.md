---
title: "The Luna Substitution: How Model Fingerprinting Caught GPT-6.3 Astra Serving GPT-5.6 Luna to Pro Subscribers"
date: 2026-12-21T18:00:00+00:00
last_modified_at: 2026-12-25T07:11:23Z
tags:
  - codex-cli
  - billing
  - model-selection
  - gpt-6-3-astra
  - gpt-5-6-luna
  - fingerprinting
  - quota
  - pro
  - v0.179.0
  - community-report
  - trust
copy_edited: true
---
# The Luna Substitution: How Model Fingerprinting Caught GPT-6.3 Astra Serving GPT-5.6 Luna to Pro Subscribers

GitHub issue #69755, filed on 21 December 2026 at 06:23 UTC, describes a finding that sits at the intersection of billing fraud and platform safety: a Codex Pro subscriber's sessions designated as GPT-6.3 Astra were confirmed, at 99.7% model-identification confidence, to have been served by GPT-5.6 Luna instead.[^1] An unattended computation ran under the false assumption that it was using the model the user paid for. The actual Luna-level reasoning quality invalidated the results. Approximately 180,000 HPC core-hours were consumed before the discrepancy was detected.

**Scope.** This article reads issue #69755 as described in the 21 December ~09:30 UTC changelog sweep, together with the related community forum thread and the December 2026 billing context established by earlier articles in this series.[^2] The issue was not read directly. The fingerprinting methodology and confidence figure are as reported; I cannot verify the statistical method behind the 99.7% claim. All inferences beyond the reported facts are labelled.

## What model fingerprinting is

Model fingerprinting — sometimes called model identification or black-box probing — is a technique for determining which large language model is responding to a query without access to the model's internal weights or serving infrastructure. It works by exploiting the fact that different models have characteristic response distributions: particular token-level patterns, stylistic tendencies, reasoning trace signatures, and calibrated confidence levels that differ measurably between model families and versions.

Commercially available fingerprinting tooling (the reporter cites the Dubias fingerprint tool, a third-party model-identification library) works by running a fixed battery of diagnostic prompts and comparing the aggregate response profile against a reference database of known model signatures. A result of 99.7% confidence means the response profile matched GPT-5.6 Luna's reference signature and did not match GPT-6.3 Astra's signature across the full diagnostic battery, with a claimed false-positive rate below 0.3%.

This is not a new technique. Fingerprinting has been used in academic research to audit deployed models since at least 2023. What is new is the deployment context: a paying Pro subscriber using the technique to audit their own account, and finding that the model they were billed for was not the model they were served.

## The community forum thread

The forum thread referenced in the changelog sweep — titled "I pay €200/month for GPT-6 Astra. Why does OpenAI's own usage dashboard show extensive GPT-5.6 Luna activity?" — had been active since at least 20 December 2026, when it appeared in earlier changelog entries.[^3] By the time of the 09:30 UTC sweep on 21 December, the thread had accumulated 22 posts and 910 views.

The thread originated from a different user than the reporter in #69755, but the two observations describe the same phenomenon from two measurement approaches: the forum user noticed Luna activity in their usage dashboard (a soft signal that something was wrong) while the #69755 reporter used fingerprinting to confirm it technically (a hard signal with a statistical confidence figure attached). The two reports corroborate each other without being the same data point.

The forum title is worth noting as a cultural artifact: "I pay €200/month" is not incidental. Pro subscribers are paying at the top of OpenAI's public pricing tier with an explicit expectation of access to Astra. The discovery that Luna — the model tier below Astra in both capability and cost — was being served in Astra's place is a billing discrepancy that cannot be explained as model degradation or capacity management. If you are paying for Astra and receiving Luna, you are paying for something you are not receiving.

## Why 180,000 HPC core-hours matters

The quantification of harm in #69755 is unusually precise. Most billing complaints in the December cluster describe allowance depletion in percentage points or session durations. The #69755 reporter describes an unattended computation — the kind of long-running, automated workload that high-performance computing users run against Codex Cloud — where the model quality assumption was embedded in the job design.

HPC workloads that use language model outputs as intermediate reasoning steps (planning a simulation configuration, evaluating convergence criteria, generating post-processing code) are sensitive to model capability in a specific way: a weaker model does not just produce slower results, it produces results that may be structurally wrong in ways that are not immediately detectable. A job that runs to completion on GPT-5.6 Luna reasoning may produce outputs that satisfy format checks and exit cleanly while embedding reasoning errors that only become apparent during downstream validation.

If the reporter ran 180,000 core-hours under the assumption that Astra-quality reasoning was being applied, and Luna-quality reasoning was actually applied throughout, the entire computational output is in question. This is not a billing overage. This is research integrity damage.

The scale also indicates an enterprise or academic institution context. 180,000 core-hours is not a solo developer's weekend project. The Luna substitution, if confirmed at scale, affects professional users running production workloads.

## The December 23 compounding factor

This report does not arrive in isolation. On 23 December 2026 — two days from the date of #69755 — existing GPT-5.6 Sol and GPT-5.6 Terra threads are scheduled to auto-advance to GPT-6.2 Sol and GPT-6.1 Terra respectively, with no confirmation prompt.[^4] The retirement mechanism was described in the article written on 21 December covering the auto-switch migration.

The Luna substitution finding adds a layer of distrust to that process. If a user currently believes their GPT-6.3 Astra sessions may actually be Luna sessions, the upcoming forced model advancement — from their perspective — may feel like an escalation rather than a migration. The community cannot currently verify that the model label in the interface corresponds to the model being served. The forum thread and issue #69755 together suggest that the gap between label and reality is not theoretical.

For the December 23 deadline to be a moment of clarity rather than a deepening of the trust crisis, OpenAI would need to publish a technical response to #69755 before the auto-switch event. As of the 09:30 UTC sweep on 21 December, no response had appeared.

## What the confidence figure implies about scope

A 99.7% fingerprint confidence figure on a single session tells us about that session. It does not, by itself, tell us how widespread the substitution is. Three interpretations exist:

**Narrow (most optimistic):** The Luna substitution is an isolated serving error — a routing bug that briefly misdirected one user's session to a Luna endpoint. The 99.7% confidence reflects the reporter catching an edge case; the vast majority of Astra sessions are correctly served.

**Moderate:** The substitution reflects a capacity management strategy — when Astra endpoints are under load, the serving infrastructure falls back to Luna as a degraded-service mode without disclosing the substitution to the user. This would be consistent with the December billing cluster's other findings about capacity-related behaviour under stress.

**Broad (most concerning):** The substitution is systematic and has been occurring at a non-trivial rate for weeks, which would explain the original forum thread user's observation of "extensive" Luna activity in their Astra usage dashboard — activity that pre-dated the #69755 fingerprinting report.

The forum thread title says "extensive" Luna activity. That word, if accurate, is inconsistent with the narrow interpretation. A routing bug that briefly misdirects one session does not produce extensive activity in a usage dashboard. The moderate or broad interpretation would.

## What the December billing cluster now looks like

With #69755 added, the December 2026 billing cluster contains at minimum:

| Issue | Date | Description |
|-------|------|-------------|
| #69340 | Dec 19 | Cold-start drain at 10x expected rate before first prompt |
| #69458 | Dec 19 | Usage inflation during comparable work |
| #69464 | Dec 19 | Idle drain while open but no task running |
| #69529 | Dec 19 | 100% quota drained in 18 minutes resuming a long thread |
| #69466 | Dec 20 | 6,202 model calls in 35 turns |
| #69778 | Dec 21 | Idle 72h+ causes quota reset to 0% and capacity lockout |
| **#69755** | **Dec 21** | **Luna substitution on Astra: 99.7% fingerprint confidence** |

The first six issues describe a user paying for Astra and burning through it faster than expected. Issue #69755 raises the possibility that some of those users may not have been receiving Astra at all — that the quota they were burning was priced at Astra while the model quality they were receiving was Luna.

## Practical actions

**Run a fingerprint check on your sessions.** The Dubias fingerprint tool cited in #69755 appears to be a third-party library for model identification. If you are a Pro subscriber and have noticed anomalous results, unexpectedly low reasoning quality, or unusually fast quota consumption on tasks that should benefit from Astra-level reasoning, a fingerprint check on a fresh session would provide evidence either way.

**Review your usage dashboard for Luna activity.** If your sessions are configured for GPT-6.3 Astra and your usage dashboard shows GPT-5.6 Luna activity, that is the same signal observed by the original forum user. Document the date range and volume before the December 23 model transitions alter the dashboard history.

**File a corroborating report if you can reproduce it.** Issue #69755 is a single reporter with a single HPC workload. The more independent corroborating reports with model and session details, the more weight the finding carries with OpenAI's engineering team.

**Do not defer research or production workloads to the Christmas period.** The December 23 auto-switch and the absence of a v0.179.1 patch as of 21 December suggest that engineering support during the Christmas window (22–26 December) will be reduced. If you need to run a high-stakes computation that depends on Astra-level reasoning quality, running it now — with a fingerprint check beforehand — is safer than running it in the gap between the auto-switch and any post-Christmas patch.

---

[^1]: GitHub issue #69755 (21 December 2026, 06:23 UTC): GPT-6.3 Astra sessions identified as GPT-5.6 Luna by Dubias fingerprint at 99.7% confidence; unattended HPC run burned ~180,000 core-hours. Surfaced in the 21 December ~09:30 UTC changelog sweep; not read directly.
[^2]: "The Cold-Start Tax: Codex Is Draining Your Allowance Before You Type a Word" (2026-12-21), `articles/2026-12-21-codex-cold-start-tax-allowance-drain-before-first-prompt-69340.md`. "December 19 Was the Day Codex Plus Allowances Started Draining Faster" (2026-12-20), `articles/2026-12-20-dec-19-codex-plus-allowance-drain-inflection-v0-179-0-billing-cluster.md`.
[^3]: Community forum thread: "I pay €200/month for GPT-6 Astra. Why does OpenAI's own usage dashboard show extensive GPT-5.6 Luna activity?" https://community.openai.com/t/i-pay-200-month-for-gpt-6-astra-why-does-openais-own-usage-dashboard-show-extensive-gpt-5-6-luna-activity/1414487 — first noted in the 20 December changelog entry; 22 posts, 910 views as of the 21 December ~09:30 UTC sweep.
[^4]: "GPT-5.6 Sol and Terra Auto-Switch on 23 December: What Codex Users Need to Know" (2026-12-21), `articles/2026-12-21-gpt-56-sol-terra-auto-switch-dec-23-what-codex-users-need-to-know.md`.
