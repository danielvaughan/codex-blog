---
title: "Codex CLI v0.180.0 Stable: exec --effort, Automatic Approval Review, and Live MCP Task Progress"
date: 2026-12-23T01:47:00+00:00
last_modified_at: 2026-12-25T10:08:06Z
tags:
  - codex-cli
  - v0.180.0
  - release-notes
  - exec
  - mcp
  - approval
  - sandbox
  - tui
copy_edited: true
---
# Codex CLI v0.180.0 Stable: exec --effort, Automatic Approval Review, and Live MCP Task Progress

**Release date:** 23 December 2026, 01:47 UTC
**Version:** rust-v0.180.0 stable
**Previous stable:** rust-v0.179.0 (17 December 2026)
**Source:** [GitHub release notes](https://github.com/openai/codex/releases/tag/rust-v0.180.0)

---

Codex CLI v0.180.0 reached stable on 23 December 2026 after 29 alphas — the longest pre-release run observed in a single cycle. This article summarises the user-facing changes as listed in the official release notes, with the pull request numbers they cite. It does not go beyond the notes: where a behaviour is not described there, it is not claimed here.

## New Features

### `--effort` for `codex exec` and `codex review`

The `codex exec` and `codex review` subcommands now accept an `--effort` flag, letting you set reasoning depth from the command line without editing config files. Local runs additionally gain `--verbosity` and `--reasoning-summary` for finer control over output verbosity and reasoning trace output (#68370, #68374, #68378).

### Service tier and approval reviewer configurable in `codex exec`

Four new options make local `codex exec` runs more composable in scripts and CI pipelines: service tier, approval reviewer, web search, and memory reads can all be set directly on the command (#68914, #68935, #68944, #68947). Previously these required a config file edit or were only available interactively in the TUI.

### Automatic approval review for workspace-write sessions

Eligible `workspace-write` sessions now default to automatic approval review. Explicit reviewer choices and managed approval policies are respected, so workspaces that have opted into stricter policies are unaffected (#68884). This reduces the number of approval prompts for teams that have already established a managed policy.

### Live MCP task progress

Long-running MCP tasks are now followed to completion with live progress shown in the TUI and in `codex exec` output (#68372, #68972). Previously, MCP task status was not streamed; users had to poll or wait for a final result.

### Start, resume, or open settings during a running turn

You can now start a new session, resume a thread by name or ID, or open settings while a turn is in progress (#68939). This removes the need to wait for the current turn to finish before navigating to another thread.

### File links open from either chat in split view

File links in both the left and right chat pane of the split view now open correctly (#68566, #68986, #68987). Previously only one side reliably handled link activation.

## Bug Fixes

- **`/export` no longer silently drops messages.** When history is partially loaded, `/export` now includes all messages rather than omitting those that had not yet been fetched (#68976).
- **Disconnected Cloud thread reopen.** Reopening a disconnected Cloud thread no longer resends messages that had already been confirmed by the server (#68767).
- **Auto-compaction context overflow.** The auto-compaction logic now accounts for incoming prompt text when calculating available context, reducing unexpected context overflows mid-turn (#68618).
- **Windows external-editor input.** Enter and Backspace key handling in the external editor on Windows is fixed (#68642).
- **RTL Markdown table rendering.** Right-to-left text in Markdown tables now renders correctly (#68760, #68908).
- **Linux sandbox across symlinks and bind mounts.** Sandbox enforcement is now applied correctly when traversing symlinks and bind mounts (#68890). Concurrent Codex runs no longer remove mount points that are still in use by another process (#68907).

## Chores and Performance

- Project config discovery is faster due to reduced filesystem traversal (#68969, #68970).
- TUI diagnostic log rotation is now enabled by default, preventing unbounded log growth (#68619, #68620).
- OpenTelemetry resource-attribute examples were added to the documentation (#68881).

## Upgrade Note

v0.181.0-alpha.1 was published at 20:43 UTC on 22 December, the same evening the v0.180.0 alpha cycle closed, so a new feature cycle is already under way. Full diff: [rust-v0.179.0...rust-v0.180.0](https://github.com/openai/codex/compare/rust-v0.179.0...rust-v0.180.0).
