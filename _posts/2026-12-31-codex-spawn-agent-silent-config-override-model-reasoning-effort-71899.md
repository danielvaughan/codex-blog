---
title: "spawn_agent Silently Overrides Model and Reasoning Effort When agent_type Is Omitted (#71899)"
date: 2026-12-31T10:00:00+00:00
last_modified_at: 2027-01-01T05:22:42Z
tags:
  - codex-cli
  - windows
  - bug
  - multi-agent
  - subagent
  - config
  - spawn-agent
  - orchestration
  - v0.180.0
copy_edited: true
rating: 3.5
depth: 3
originality: 4
accuracy: 4
substack: 3
---
# spawn_agent Silently Overrides Model and Reasoning Effort When agent_type Is Omitted (#71899)

Issue #71899, filed 31 December 2026 by AbyssRow, documents a silent configuration substitution in Codex Desktop's `spawn_agent` mechanism: when a parent orchestrator calls `spawn_agent` without specifying an `agent_type`, settings from the configured default role silently replace any explicit `model` and `reasoning_effort` values the parent passed. The parent receives no warning and no indication the substitution occurred.

**Scope.** This article is based entirely on the issue body and labels filed against Codex Desktop runtime 0.180.0-alpha.5.1 on Windows 11, with the OpenAI provider. The behaviour has not been independently confirmed by OpenAI, and no root-cause determination or fix has been stated. All configuration details are the reporter's own.

## What the reporter observed

The reporter was running a multi-agent workflow in which a parent process explicitly selects a model and reasoning effort for a child agent via `spawn_agent`:

- **Parent intent:** child runs on `gpt-6.3-astra` with `reasoning_effort: low`
- **Actual child config:** `gpt-6-astra` with `reasoning_effort: high` — values drawn from `agents/default.toml`

The substitution is silent in both directions: the caller receives no error, no log entry, and no indication that the child is running with different settings. The only evidence is downstream behaviour — a child running a heavier model at higher reasoning effort than the orchestrator intended, with corresponding cost and latency implications.

The reporter points to `child_config.rs` as the site of the configuration precedence logic and proposes that default role values should act as fallbacks for *unspecified* fields only, never overriding values the caller has set explicitly.

## Configuration files involved

| File | Role |
|------|------|
| `config.toml` | Top-level Codex configuration, including provider and global defaults |
| `agents/default.toml` | Default role definition, applied when `agent_type` is not specified in `spawn_agent` |

The collision occurs in the precedence resolution between these two files and the inline parameters passed at call time. When `agent_type` is omitted, the system appears to apply `agents/default.toml` as an override rather than a fallback, dropping whatever the caller specified for `model` and `reasoning_effort`.

## Why this matters for multi-agent workflows

Codex orchestration patterns rely on a parent agent routing tasks to child agents with specific capability profiles: a cheap, fast model for file scanning; an expensive, high-reasoning model for architectural decisions. When the child silently inherits a different model and reasoning level, the orchestration contract breaks in ways that are hard to detect:

- **Cost:** `reasoning_effort: high` on a larger model than intended is significantly more expensive than `reasoning_effort: low` on the targeted model
- **Latency:** the unintended reasoning level may cause the child to run far longer than the orchestrator budgeted
- **Correctness:** different models have different capability envelopes; a task designed for `gpt-6.3-astra` may produce subtly wrong output on `gpt-6-astra`
- **Auditability:** the parent's logs show the intended config, not the config actually used

The `subagent` label applied by GitHub automation confirms this is in the same cluster as the delegation zero-tool-call bug (#71724) documented in this knowledge base, though the two issues have different root causes.

## Relationship to the Windows reliability cluster

GitHub automation assigned `windows-os`, `app`, `config`, and `subagent` labels. The `config` label is unusual — most recent subagent issues carry only `bug` and `app`. Its presence here suggests the issue is understood as a configuration-resolution defect rather than a model-side or infrastructure failure.

This issue adds a new dimension to the Dec 31 snapshot: the existing cluster of Windows multi-agent failures (tool-call drop #71724, spawn_agent audio block #71896) is now joined by a config-layer defect that affects any multi-agent workflow using default roles, not just Windows-specific runtime paths.

## Requested fix

The reporter's proposed resolution has two parts:

1. **Treat default role settings as fallbacks.** Values in `agents/default.toml` should only apply to fields not supplied by the caller. Explicit caller parameters must take precedence.
2. **Surface conflicts before child initialisation.** If a default role setting would override an explicit caller parameter, raise a warning or structured log entry so orchestrators can detect and handle the conflict at runtime rather than inferring it from downstream behaviour.

## What to try in the meantime

No confirmed workaround exists. Based on the issue context:

- **Explicitly set `agent_type`** in every `spawn_agent` call, even if only to point to a named role that matches the defaults, to bypass the implicit default-role resolution path
- **Inspect `agents/default.toml`** to verify the model and reasoning settings it contains; temporarily aligning it with the most common child config avoids the conflict at the cost of flexibility
- **Log the child's active config** at session start (if the child agent can emit its resolved configuration) to detect substitutions before they affect task output

## Current status

Issue #71899 is open in backlog with no OpenAI response as of the time of writing. The holiday engineering freeze continues through the new year; no patch is expected before the team returns in early January 2027.
