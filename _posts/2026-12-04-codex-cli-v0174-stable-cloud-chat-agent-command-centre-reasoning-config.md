---
title: "Codex CLI v0.174.0 Stable: Cloud Chat Launch, Agent Command Centre Unified View, and Reasoning Configuration"
date: 2026-12-04T10:00:00+00:00
last_modified_at: 2026-12-25T11:06:37Z
tags:
  - codex-cli
  - v0.174.0
  - release-notes
  - cloud
  - tui
  - reasoning
  - authentication
  - mcp
nav_order: 2148
copy_edited: true
---
# Codex CLI v0.174.0 Stable: Cloud Chat Launch, Agent Command Centre Unified View, and Reasoning Configuration

**Release date:** 4 December 2026
**Version:** v0.174.0 stable
**Install:** `npm install -g @openai/codex@0.174.0`
**Full diff:** [rust-v0.173.0...rust-v0.174.0](https://github.com/openai/codex/compare/rust-v0.173.0...rust-v0.174.0)

v0.174.0 is the largest stable release since v0.173.0 landed two days ago, pulling in over 500 merged pull requests accumulated during the v0.175.0 alpha cycle. The headline features are a first-class `codex --cloud` command for starting Cloud chats from the terminal, a unified Agent Command Centre that shows local and cloud tasks together, in-chat diff review, a new reasoning summary configuration under `/config`, and an expanded `/status` command. This release also delivers a comprehensive set of cloud reconnection reliability fixes, a significant authentication setup overhaul for Vertex AI and custom gateways, and bidirectional text support for Arabic and Hebrew.[^1]

## Cloud Chat: `codex --cloud` (#65063, #65033)

The terminal now supports Cloud chats as a first-class launch target:

```bash
codex --cloud                        # start a new cloud chat
codex resume --cloud                 # resume your most recent cloud chat
codex --cloud --env <ENV_ID>         # target a specific cloud environment
```

The terminal remembers the environment you chose for each project, so repeated `--cloud` launches within a project directory default to the last-used environment without requiring `--env` each time.

This brings the CLI and the web/desktop interfaces to feature parity for cloud session management. Previously, cloud chats could only be started from the ChatGPT app; `codex --cloud` allows the same workflows from shell scripts, CI pipelines, and editor integrations.

## Agent Command Centre: Local and Cloud Tasks Together (#64930)

With `features.tui_workspace` enabled, the Agent Command Centre now displays local and cloud tasks in a single unified list. On wide terminals, the task list docks alongside the full-screen chat view and can be resized interactively.

This was the most requested TUI improvement in the v0.174.0 cycle. Previously, the Command Centre showed only local tasks; cloud tasks were visible only in the ChatGPT app. The unified view means you can monitor a cloud task running against a large codebase while running a local task in parallel, without switching contexts.

## In-Chat Diff Review

The `/diff` command output can now be reviewed directly within the chat interface. File citations in diff output highlight entire line ranges rather than single lines, making it easier to scan multi-line changes. On supported terminals, local Markdown images referenced in replies are previewed inline.

## Reasoning Summary Configuration

The sessions menu under `/config` now exposes reasoning summary verbosity:

| Option | Behaviour |
|--------|-----------|
| Auto | Model decides summary length (default for OpenAI models) |
| Concise | Compact summaries — faster to read, less context window consumed |
| Detailed | Full reasoning traces — useful for debugging complex agent decisions |
| None | Reasoning summaries suppressed entirely |

OpenAI models default to `Auto` when no preference is set. This setting is per-session and persists across resumes within the same project.

## Authentication: Guided Setup for Vertex AI and Custom Gateways

Terminal sign-in now provides step-by-step guided setup for Google Cloud Vertex AI and custom HTTPS gateways. The setup flow is offered by default on first sign-in rather than requiring a manual flag.

Compatible gateway servers can populate the model selection dropdown automatically by implementing the `/models` endpoint — Codex queries it during setup and builds the selector from the response. This simplifies self-hosted gateway deployments that offer a curated model list.

## `/status`: Interactive Tabbed Report

The `/status` command opens a new interactive tabbed report with three panels:

- **Overview** — token usage, context-window progress bar, rate-limit rows, and thread usage
- **Configuration** — server, model, model provider, directory, confirmed permissions, and Agents.md
- **Session** — account, ChatGPT workspace, thread name, collaboration mode, session ID, and fork source

Individual fields or the full report can be copied to the clipboard from within the panel.

## Cloud Reconnection Reliability

Several fixes target the edge cases around cloud session disconnects:

- The terminal recovers missed replies following a disconnect, so a dropped connection no longer means lost output.
- Draft content (typed but not yet sent) is preserved across reconnects.
- Messages typed during a disconnect are queued and delivered once history synchronises.
- Ctrl+R forces a manual reconnection attempt if the automatic recovery stalls.

For long-running agentic workflows that span hours, these changes meaningfully reduce the chance of losing work to a transient network event.

## Permission Persistence and Sandbox Hardening

- Read-only chats now enforce their restrictions across repeated resumes — a session opened as read-only cannot be resumed as read-write.
- Linux and Windows sandboxes enforce filesystem restrictions even when directories are accessible through symlinks or junctions. This closes a bypass path where a symlink into a restricted directory could allow writes.

## Approval Handling in `codex exec`

- `codex exec` honours configured approvals for new chats.
- When resuming or forking a session, the saved policy and reviewer are inherited automatically.
- The terminal emits a warning when human reviewer approval is required but no reviewer is configured, rather than silently falling back to auto-approve.

## Paste Formatting Fix

Multiline pastes now retain line breaks and indentation in terminals that process pasted text as a sequence of keystrokes (rather than as a paste event). Previously, terminals in this category collapsed pastes into a single line, causing the prompt to submit prematurely on the first newline.

## Bidirectional Text Support

Arabic and Hebrew text mixed with code, URLs, or numbers now displays in correct reading order within transcripts and resume previews. Copying bidirectional text preserves the original Unicode ordering, so pasting into an editor or terminal produces the expected result.

## Technical

- Remote plugin installations now verify the digest and signature of signed archives before extraction — a supply-chain hardening measure for plugin authors who sign their releases.
- Long chat history restoration batches page loads and terminal writes to reduce redundant scrollback redraws on sessions with thousands of turns.
- The bundled `ripgrep` is updated to 16.0.0.

## What This Means for the Book

Chapter 16 (Subagents) can now document `codex --cloud` and the unified Agent Command Centre — both features held at "watch, do not write" since the v0.174.0 alpha cycle began. Chapter 12 (MCP) may be updatable if PR #64899 (skill-dependency OAuth from active MCP runtime context) shipped in this release. Verify against the full diff before updating either chapter.

---

[^1]: Features and fixes summarised from the official v0.174.0 release notes at [github.com/openai/codex/releases/tag/rust-v0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0). The full diff covers 500+ pull requests; only user-facing changes are listed here. `/status` tab names corrected to Overview, Configuration, Session per source-code reading at commit `a83c6dd` — see the [/status deep-dive article](2026-12-04-codex-status-modal-overview-configuration-session-tabs-confirmed-permissions.md).
