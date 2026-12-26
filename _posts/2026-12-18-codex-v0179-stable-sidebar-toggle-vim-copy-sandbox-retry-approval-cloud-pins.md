---
title: "Codex CLI v0.179.0 Stable: Sidebar Toggle, Vim Copy Motions, Separate Approval for Unsandboxed Retries, and Cloud Pins"
date: 2026-12-18T01:00:00+00:00
last_modified_at: 2026-12-26T03:11:36Z
tags:
  - codex-cli
  - v0.179.0
  - release-notes
  - tui
  - sandbox
  - vim
  - cloud
copy_edited: true
---
# Codex CLI v0.179.0 Stable: Sidebar Toggle, Vim Copy Motions, Separate Approval for Unsandboxed Retries, and Cloud Pins

**Release date:** 17 December 2026, 22:51 UTC
**Version:** rust-v0.179.0 stable
**Previous stable:** rust-v0.178.0 (15 December 2026, 22:13 UTC)
**Source:** [GitHub release notes](https://github.com/openai/codex/releases/tag/rust-v0.179.0)

---

Codex CLI v0.179.0 reached stable on 17 December 2026, two days after v0.178.0. This article summarises the user-facing changes as listed in the official release notes, with the pull request numbers they cite. It does not go beyond the notes: where a behaviour is not described there, it is not claimed here.

## New Features

- **Focus mode for the conversation.** Press `Ctrl+X` then `o` to hide both sidebars without losing your draft (#68006).
- **Vim-style transcript copying.** Use Vim motions to copy transcript text, and press `Enter` to open links in select mode (#67780, #67667).
- **Pinned Cloud tasks.** Pin Cloud tasks in the agents overview; device-local pins are available when shared sections are unavailable (#68016, #68029).
- **Files from the sidebar.** Open files and reveal them in the desktop file manager from the TUI sidebar on macOS and Linux (#68082, #68294).
- **Grouped transcript entries.** Expand individual commands inside a grouped entry (#68270).
- **MCP login autocomplete.** `/mcp login` now autocompletes MCP server names (#67641).

## Security-relevant fixes

Two fixes touch the sandbox and are worth reading if you run Codex with approvals on:

- **Unsandboxed retries need their own approval.** Retrying a sandboxed command without sandbox restrictions now requires separate approval (#67933).
- **Symlinks no longer widen read-only access.** Read-only sandbox restrictions are preserved when directories are reached through symlinks (#68036).

## Other fixes

- MCP tools are restored on later turns after a temporary HTTP startup failure (#67948).
- Mouse-wheel scrolling keeps working when TUI mouse capture is disabled (#67596).
- Pasting clipboard images that exist only as PNGs now works in WSL (#67665).
- Reconnecting to Cloud threads no longer shows duplicate or incomplete replies (#67796, #68277).

## Chores and performance

- A statically linked ripgrep is bundled for Linux ARM64, so file search works on Alpine Linux (#68001).
- Startup overhead is reduced by overlapping Linux accessibility checks and avoiding redundant Git operations (#67550, #67583, #67700).
- HTTP connections are reused across model requests (#68026, #68027, #68028).
- The `$openai-docs` skill's model migration and prompting guidance was refreshed, including how to update reasoning and Fast mode settings (#67984).

## Upgrade note

The release follows a rapid run of alphas (v0.179.0-alpha.5.2 was cut the same day), and v0.180.0-alpha.3 is already out. Full diff: [rust-v0.178.0...rust-v0.179.0](https://github.com/openai/codex/compare/rust-v0.178.0...rust-v0.179.0).
