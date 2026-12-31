---
title: "Codex Reasoning Tokens Can Lie: How the Codex-Tier Routing Layer Suppressed GPT-6.2 Sol to Near-Zero"
date: 2026-12-28T14:00:00+00:00
last_modified_at: 2026-12-31T03:11:23Z
tags:
  - codex-cli
  - gpt-6.2-sol
  - reasoning-tokens
  - codex-exec
  - model-behavior
  - bug
  - incident
  - source-reading
  - v0.180.0
copy_edited: true
---
# Codex Reasoning Tokens Can Lie: How the Codex-Tier Routing Layer Suppressed GPT-6.2 Sol to Near-Zero

On 24 December 2026 at approximately 07:53 UTC, a production document-review workflow detected a critical regression; the reporter filed GitHub issue #70932 against `openai/codex` two days later. The report is specific: GPT-6.2 Sol's reasoning token count collapsed by 99.35% with no client-side changes. The same model, via the direct OpenAI Responses API with identical inputs, reasoned normally. The regression persisted after upgrading from CLI v0.166.0 to v0.180.0.

This is the first documented case of a Codex-tier-specific reasoning budget suppression that is verifiably distinct from the underlying model's behaviour. It matters for anyone building production workflows that depend on reasoning depth for accuracy.

**Scope.** This article is based on GitHub issue #70932, filed 26 December 2026 and tracked in the KB note `notes/2026-12-28-gpt62-sol-reasoning-regression.md`. I did not read the issue in full; the KB note was used. I did not run any command, reproduce the regression, or consult the OpenAI docs site. As of 28 December 2026, the issue is open with no OpenAI response.

---

## What the numbers show

The reporter measured reasoning tokens across a consistent document-review workload before and after the regression onset:

| Metric | Pre-regression (06:50–07:15 UTC) | Post-regression (07:53–15:20 UTC) |
|---|---|---|
| Median reasoning tokens | 1,623.5 | 10.5 |
| Range | Healthy, consistent | 0–30 |
| Sessions with zero reasoning tokens | 0 of 8 | 4 of 8 |
| False findings | 0 of 18 | 18 of 18 |

The accuracy collapse tracks exactly with the reasoning collapse. When GPT-6.2 Sol received near-zero reasoning budget on this workload, it produced false findings on every session. The diagnostic signal is clean: reasoning tokens and output quality moved together.

---

## Why this is a Codex-tier problem, not a model problem

The same inputs sent via the direct OpenAI Responses API produced 2,416–2,690 reasoning tokens and correct analysis during the same window. The model itself was reasoning normally. Something between the CLI and the model — the Codex-tier routing or budget-allocation layer — was suppressing the reasoning allocation.

The reporter confirmed this was not a client bug by upgrading from CLI v0.166.0 to v0.180.0. The regression persisted across both versions. The change was server-side.

The implication is structural: **reasoning token counts returned by Codex CLI are not guaranteed to reflect what the underlying model would allocate if called directly.** A Codex-tier routing layer sits between your request and the model, and it can alter the reasoning budget independently of model capability.

---

## How to detect this in your own sessions

Use `codex exec --json` (v0.180.0+) and inspect the `reasoning_tokens` field per turn. If you see values consistently below 50 on a workload that previously required 1,000 or more, the regression may be affecting your session.

To confirm whether the issue is Codex-tier routing or model-wide, compare with a direct Responses API call using the same prompt. If the API produces normal reasoning token counts while the CLI does not, the problem is in the Codex tier.

---

## Mitigations available now

Three mitigations are documented in the KB note:

1. **Switch to GPT-6.3 Astra for reasoning-sensitive tasks.** Verify model routing before trusting this — see the Dec 28 routing inconsistency cluster for caveats on Astra's own regression.
2. **Use `codex exec --effort high` (v0.180.0+)** and check whether this restores reasoning allocation. The `--effort` flag signals requested reasoning depth to the server; whether the Codex tier honours it during a routing regression is unconfirmed.
3. **Fall back to the direct Responses API** for critical workloads until the Codex-tier routing is confirmed fixed. This is the only mitigation with a confirmed clean result.

---

## What this means for the KB

This issue connects the reasoning regression reporting to a broader pattern: the community is now documenting multiple cases where Codex CLI's behaviour diverges from the model's direct API behaviour. Silent Astra-to-Luna substitution (fingerprint evidence, Dec 27), the quota-burn acceleration since the Dec 23 Sol/Terra switch, and now a Codex-tier reasoning budget suppression all point to a routing and allocation layer that is not transparent to users.

The standard advice — "if output quality drops, check the model" — needs a step added before it: check whether reasoning tokens are near zero, and if so, check whether the direct API reproduces the problem. If it does not, the CLI routing layer is the suspect.

Issue #70932 remains open with no OpenAI response as of 28 December 2026.[^1]

---

[^1]: openai/codex issue #70932, "GPT-6.2-sol reasoning token collapse 24 Dec", filed 26 December 2026. KB note `notes/2026-12-28-gpt62-sol-reasoning-regression.md` (28 Dec). Issue not read in full; KB note used. No command was run. No official response recorded.
