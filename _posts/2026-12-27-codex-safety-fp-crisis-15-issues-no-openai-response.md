---
title: "Codex's Safety Filter Has Been Stuck On for 15 Issues — And OpenAI Has Said Nothing"
date: 2026-12-27T21:00:00+00:00
last_modified_at: 2027-01-01T07:08:15Z
copy_edited: true
tags:
  - codex-cli
  - safety
  - false-positive
  - content-policy
  - cybersecurity
  - community-report
  - incident
  - v0.180.0
---
# Codex's Safety Filter Has Been Stuck On for 15 Issues — And OpenAI Has Said Nothing

The Codex safety filter is triggering on legitimate development work. It has been doing this for at least seven days. The cluster has now grown to 15 or more independent GitHub issues, covering tasks ranging from payment-flow review to 68k emulator development to basic CRUD APIs. OpenAI has not acknowledged the problem.

**Scope.** This article is based on GitHub issues tracked in the hourly changelog sweep across 20–27 December 2026, including #71249, #71250, #71206, #71193, #71177, #71186, #71167, #71214, and related reports. Issues were not read in full; titles and summaries were used. All descriptions reflect what reporters filed. No official cause has been confirmed by OpenAI.

## What the filter is doing

The safety filter — applied both in the Codex CLI and in Codex Cloud — is producing cybersecurity warnings and content-policy blocks during sessions that contain no security-relevant code or intent. The problems split into two distinct failure modes.

**False positives on first trigger.** A developer runs a normal session — reviewing a payment flow, writing a CRUD API, building a retro computing emulator. At some point in the session, Codex issues a cybersecurity notice, declines to continue, or silently changes its output. The session is interrupted. The developer rewrites the prompt, removes anything that could look suspicious, tries again. The block fires again. After several retries they abandon the task.

**False positives that persist across the entire session.** This failure mode is materially worse. Issue #71193 documented a Codex CLI `/review` command triggering a cyber_policy notice mid-session during legitimate payment-flow analysis — and the notice reappearing across all nine follow-up turns in the same session, even after the conversation had moved to a completely different topic. The filter latched on to something in the initial trigger and refused to release it. Starting a new session was the only escape.

## The shape of the cluster

The 15+ issues span multiple days, platforms, and task types:

**Retro computing (#71250):** A developer building a 68k emulator — Motorola 68000-era assembly, no network access, no modern security surface — received repeated cybersecurity false positives. The model appears to have pattern-matched on assembly-level code or memory-manipulation primitives and triggered the filter regardless of context.

**Payment flow review (#71206):** The Codex CLI `/review` command flagged a standard payment processing code review as a cybersecurity concern. The developer was reviewing their own application code, not attempting to exploit anything.

**Persistent goal stall on macOS (#71167):** Codex on macOS entered a state where the safety filter prevented progress on a persistent goal, with no clear trigger and no mechanism to resume. This issue arrived on what internal tracking notes as day seven of the cluster.

**Keyword-triggered silent censorship (#71214):** A second independent reporter documented Astra injecting policy guardrails into generated output based on keyword matching, without disclosure. The model did not refuse — it silently rewrote its own output to remove content the filter had flagged. The developer noticed only because the generated code differed from what had been requested.

**Cybersecurity cluster (multiple):** Issues #71177 and #71186 on 27 December describe two additional independent reports of legitimate development tasks blocked as security violations. These add to a core cluster that had already reached 12 issues before today's sweep.

## Why session-persistent FPs are a different category of problem

A one-off false positive is an annoyance. The developer rewrites the prompt, the session continues. It is a friction cost, not a capability loss.

A session-persistent false positive is a different problem. If the filter latches on a trigger and applies it to every subsequent turn in the conversation, the session becomes permanently degraded. The developer cannot move past the block without starting a new session and re-establishing all the context they had accumulated. For a long Codex session — the kind that builds up tool calls, file context, and task state over dozens of turns — that is a complete loss.

The session-persistent failure mode documented in #71193 (nine consecutive follow-up turns all blocked after a single trigger) suggests the filter is not evaluating each turn independently. Something in the conversation state — possibly the original flagged message, possibly a model-side state flag — is being carried forward and influencing subsequent responses. This is a design question as much as a bug.

## Keyword injection without disclosure

Issue #71214 raises a separate concern. The reporter documented Astra silently rewriting generated output based on keyword triggers — not refusing the request, but producing different output from what was asked, with no indication that any filtering had occurred. A second independent report on the same day corroborated this behaviour.

Silent output modification is harder to detect than an outright refusal. A developer who does not read generated code carefully may not notice the change. The only way to catch it is to compare the output against the stated requirements. For users who trust that Codex produces what it says it will produce, silent injection is a reliability problem in a category different from the visible-FP cluster.

## What developers are doing

The practical workarounds that have emerged from the community:

**Rephrase and retry** is the first response, but it fails for session-persistent FPs and for tasks where the subject matter cannot be easily rephrased without losing specificity.

**Start a new session** resets the filter state but loses accumulated context. For long sessions this is a significant cost.

**Switch to Claude Code** has appeared explicitly in several reports, and was named directly in the Christmas Day audio-guardrails thread (HN, 427 points). Users who cannot get Codex to complete a task are increasingly naming Claude Code as the alternative they switched to.

**File an issue** is the only channel for making the problem visible. As of this writing, 15 or more issues span this cluster. OpenAI has not acknowledged it on any of them.

## The absence of an OpenAI response

It has been at least seven days since the first issues in this cluster were filed. The cluster has grown to 15 or more. The failure modes have expanded from simple first-trigger FPs to session-persistent blocks and silent output modification. No official response has appeared on any of the tracked issues.

This is not unusual for a holiday period — engineering teams are smaller over Christmas week. But the cluster size, the duration, and the progression from one failure mode to multiple distinct ones suggest a systemic filter misconfiguration or model-serving change that has not been rolled back. When a fix comes, it will need to address not just the trigger-fire rate but the session-persistence behaviour and the silent injection mechanism separately.

Until then, the safest posture is to treat any Codex session on tasks involving security concepts, payment flows, assembly code, or systems programming as potentially at risk of safety-filter interference — and to have a mitigation plan ready when the block fires.

---

[^1]: See: ["Codex Silently Refuses to Generate Audio Code: The Undocumented Guardrail Story"](https://danielvaughan.com/codex-resources/articles/2026-12-25-codex-silent-audio-music-guardrails-undocumented-content-policy-hn-427pts/) (25 December 2026), which documents the HN thread naming Claude Code as a direct alternative.
