---
title: "Codex CLI v0.178.0 Stable: GPT-6.3 Astra Default, /goal and /persistent Commands, exec --json Completeness, and Spend Warnings"
date: 2026-12-16T00:00:00+00:00
last_modified_at: 2026-12-26T17:05:16Z
tags:
  - codex-cli
  - v0.178.0
  - release-notes
  - astra
  - goal-mode
  - persistent-mode
  - codex-exec
  - billing
copy_edited: true
---
# Codex CLI v0.178.0 Stable: GPT-6.3 Astra Default, /goal and /persistent Commands, exec --json Completeness, and Spend Warnings

**Release date:** 15 December 2026, 22:13 UTC
**Version:** rust-v0.178.0 stable
**Previous stable:** rust-v0.177.4
**Source:** [GitHub release notes](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

---

Codex CLI v0.178.0 reached stable on 15 December 2026, promoted from the alpha series that peaked at alpha.7 on 14 December. This is a substantial release: a new default model, two new session commands, expanded Windows Cloud integration, improved billing visibility, and a comprehensive fix pass on `codex exec`. This article summarises the user-facing changes as listed in the official release notes, with the pull request numbers they cite. It does not go beyond the notes: where a behaviour is not described there, it is not claimed here.

## New Features

### GPT-6.3 Astra becomes the default for new chats

New chats now open with GPT-6.3 Astra for eligible consumer and business accounts that have no model configured. A "Try in this thread" prompt lets you switch models for the current session without changing your saved default (#67276, #67370, #67380).

This is a significant nudge: if you have been leaving model selection at the platform default, v0.178.0 moves you to Astra without requiring any configuration change. Users who prefer a different model should set an explicit default to avoid being silently migrated.

### /goal and /persistent commands

Two new slash commands and a keyboard enhancement land for session control:

- `/goal` followed by your task description puts the session into Goal mode — Codex works toward the stated objective autonomously.
- `/persistent` toggles Persistent mode, keeping the session alive between turns.
- `Tab` can now steer the current turn even while the session is sleeping (#67312, #67313, #67314, #67315).

These provide explicit, documented entry points for the long-running session workflows that previously required workarounds or were only partially exposed through configuration.

### Windows Cloud integration via /agents

Windows users can now open Cloud chats through the experimental `/agents` command. Within Cloud chats, the `$` picker gives access to uploaded skills, built-in ChatGPT skills, and plugin skills (#66826, #66867, #66941, #67294).

### Custom MCP footer in /statusline

The custom MCP server footer is now selectable from `/statusline` in local chats without requiring an experimental flag (#66774). This was previously gated; it is now a stable option.

### /status shows monthly spend with 70% and 85% warnings

`/status` now reports monthly spending for supported providers and gateways. Warnings appear at 70% and 85% of the configured limit (#66752, #66772, #66783). If you are on a plan with a monthly spend cap, this is the in-session way to check how close you are without leaving Codex.

### codex exec --json reports previously missing events

The `--json` output stream for `codex exec` now includes tool calls, hook prompts, and subagent activity that were previously omitted. Warnings are labelled distinctly from errors (#66906). Scripts and automation that parse the JSON stream should now receive a complete picture of what a session executed.

## Bug Fixes

### Chat switching and permissions

Switching, resuming, or forking a chat now preserves each chat's permissions and workspace folders. If a permission change cannot be confirmed after reconnecting, queued prompts are held rather than sent with stale permissions (#67507, #67508, #67511, #67512, #67519).

### codex exec resume and fork

`codex exec resume` and `codex exec fork` now keep the saved model, provider, and reasoning effort unless those are explicitly overridden on the command line. Piped input is appended to an explicit prompt rather than replacing it (#66960, #67523).

### codex exec waits for goal follow-up turns

`codex exec` now waits for the follow-up turns of an active goal before returning. Previously, the command could exit before the goal had finished its work (#66928).

### Cloud reconnect

Reconnecting to a Cloud thread now recovers missed replies and keeps drafts editable (#67295, #67361).

### Sandbox metadata protection

Linux and macOS sandboxes keep protected workspace metadata read-only even when writable folders overlap with metadata paths (#66733, #67048, #67096).

### Unix MCP server child processes

On Unix, child processes left by local MCP servers are now stopped on shutdown or failed startup, rather than being left running (#66779).

## Chores and Performance

- Linux x86-64 musl builds now run on CPUs without AVX/BMI2 instruction sets (#66998).
- The exec server handles up to 32 concurrent requests per connection, up from a lower previous limit (#66666, #67159, #67263).

## Known Regressions in v0.178.0

Two regressions were confirmed in community reports shortly after the stable release:

- **`/resume` scope switch broken** — `/resume` defaults to All and cannot be switched to Cwd (#68385).
- **Windows sandbox deny-rule regression** — a Windows sandbox deny-rule issue was reported (#68360).

Both were still open at the time v0.179.0 shipped two days later. Check the v0.179.0 release notes to confirm whether either was resolved in that cycle.

## Upgrade Note

v0.178.0 follows rust-v0.177.4. The 0.179.0 alpha series was already underway before the stable tag, with v0.179.0-alpha.4 cut on the same day (15 December). Full diff: [rust-v0.177.4...rust-v0.178.0](https://github.com/openai/codex/compare/rust-v0.177.4...rust-v0.178.0).
