---
title: "Codex CLI v0.175.0 Stable: codex exec --cloud, Worktree-Wide /diff, Plugin Hooks, and the End of Legacy Commands"
date: 2026-12-09T09:00:00+00:00
last_modified_at: 2026-12-11T01:06:03Z
tags:
  - codex-cli
  - v0.175.0
  - release-notes
  - codex-exec
  - cloud
  - diff
  - plugins
  - breaking-changes
  - tui
copy_edited: true
---

# Codex CLI v0.175.0 Stable: codex exec --cloud, Worktree-Wide /diff, Plugin Hooks, and the End of Legacy Commands

**Release date:** 9 December 2026, 01:53 UTC
**Version:** rust-v0.175.0 stable
**Previous stable:** rust-v0.174.0 (4 December 2026)
**Alpha cycle:** 45 pre-releases (rust-v0.175.0-alpha.1 through rust-v0.176.0-alpha.44)

---

Codex CLI v0.175.0 reached stable on 9 December 2026 after the longest alpha cycle on record — 45 pre-releases spanning five days. The release ships `codex exec --cloud` as the canonical scripting interface for Cloud tasks, extends `/diff` to cover the whole git worktree regardless of subdirectory position, allows agent plugins to register lifecycle hooks, and removes two legacy commands (`codex cloud` and `codex apply`) that have been superseded since the v0.174.0 cycle.

This article covers the user-facing changes in v0.175.0 stable. For the broader context of the 45-alpha sprint, see the changelog-watch entries from 4–9 December 2026.

---

## New Features

### `codex exec --cloud` — Scriptable Cloud Tasks

The `--cloud` flag on `codex exec` is the headline feature of v0.175.0. It enables Cloud tasks to be driven from shell scripts, CI pipelines, and other non-interactive contexts with the same interface used for local execution.

```bash
# Run a Cloud task from a script
codex exec --cloud "Run the full test suite and open a PR for any failing tests"

# Resume an existing Cloud thread by ID
codex exec --cloud --resume <thread-id> "Continue from where you left off"
```

The `--cloud` flag streams structured JSON output, making it straightforward to parse results in downstream pipeline steps:

```bash
codex exec --cloud "Generate a migration script for the payments table" \
  | jq '.files[] | select(.path | endswith(".sql"))'
```

Previously, Cloud tasks required the interactive TUI or the web interface. The `--cloud` flag closes the scripting gap, putting Cloud tasks on the same automation footing as local `codex exec` runs. It also supports resuming existing Cloud threads, which matters for long-running tasks that may span multiple pipeline triggers.

This feature replaces the legacy `codex cloud` command, which is removed in this release (see Breaking Changes).

Sources: #65586, #65173.

### `/diff` — Worktree-Wide Change Summary

The `/diff` command now shows staged, unstaged, and untracked changes across the **entire git worktree**, even when you are working from a subdirectory.

Previously, `/diff` reflected only the changes visible from the current working directory. In a monorepo or a project where Codex is launched from a package subdirectory, this meant missing changes in sibling directories. v0.175.0 anchors `/diff` to the worktree root, giving a complete picture of the diff regardless of where in the repository the session was started.

The output format is unchanged — staged hunks, unstaged hunks, and untracked files are presented in sections. The scope is simply wider.

Sources: #65094, #65211.

### Agent Plugin Hooks

Agent plugins can now declare lifecycle hooks in their `plugin.json` manifest. Hooks participate in the existing hook approval flow, so users see and approve plugin-registered hooks the same way they approve built-in hooks.

A plugin declaring a `post-write` hook, for example, can run validation or formatting steps automatically after any file write in a session where that plugin is active. This extends the plugin system beyond prompt injection and tool registration to full participation in the agent lifecycle.

{% raw %}
```json
{
  "name": "my-formatter",
  "hooks": {
    "post-write": {
      "command": "npx prettier --write {{file}}"
    }
  }
}
```
{% endraw %}

The hook approval UI presents plugin-declared hooks clearly, distinguishing them from built-in hooks and showing which plugin registered them.

Source: #65316.

### `tui.max_conversation_width` Configuration

A new `config.toml` key, `tui.max_conversation_width`, allows you to cap the width of the conversation and prompt areas on wide terminals.

```toml
[tui]
max_conversation_width = 120
```

Without this setting, the conversation pane expands to fill the terminal width on very wide displays — readable, but potentially fatiguing across a 200-column terminal. Setting `max_conversation_width` keeps the reading column at a comfortable line length while leaving the terminal's side area available for other panes.

Source: #65216.

### Unicode Keyboard Shortcuts

The TUI now supports Unicode keyboard shortcuts and shortcut-guide modifier combinations. This addresses input handling on non-US keyboard layouts where modifier key sequences produce Unicode characters rather than ASCII control codes.

A related fix ensures that Ctrl+C and Ctrl+D work correctly on non-ASCII keyboard layouts (#65162), which had been a persistent friction point for users on French, German, and other keyboard layouts.

Sources: #65112, #65176.

### Custom Provider Rate Limits in `/status`

Custom model providers configured in `config.toml` now surface their rate-limit status in the `/status` command output, alongside the standard OpenAI model limits. This makes it easier to diagnose throttling and capacity issues when routing sessions through provider proxies or locally-hosted models.

Source: #65091.

---

## Fixes

**TUI responsiveness** — image preview rendering and WSL clipboard paste operations are more responsive; a latency regression introduced in v0.174.0 is resolved (#65079, #65083, #65362).

**`--add-dir` persistence** — additional directories added via `--add-dir` are now preserved correctly for local conversations that are resumed in a later session (#65084, #65087).

**`--approve-for-me` scope** — the `--approve-for-me` flag no longer carries its approval state into `/new` or `/resume` commands within the same session. Each new or resumed conversation starts with the user's default approval settings (#65563).

**`codex exec` interruption** — a local `codex exec` run no longer hangs when the output pipe blocks; Ctrl+C interrupts the process correctly (#65099).

**Terminal colour refresh** — terminal colours now refresh correctly after a theme change, returning from the system editor, or when the terminal regains focus (#65221, #65238).

---

## Breaking Changes

### `-c` and `--config` Flags Deprecated

The `-c` and `--config` command-line flags are deprecated in v0.175.0 and restricted to legacy configuration keys only. New configuration should use dedicated flags (such as `--model`, `--approval-policy`) or be placed in `config.toml`.

**Before (deprecated):**
```bash
codex -c model=codex-1 "Write a migration script"
```

**After:**
```bash
codex --model codex-1 "Write a migration script"
```

A known regression in this release affects quoted project paths containing dots when passed via `-c projects."<path>".…` (#66554). A hotfix is expected in the first v0.176.0 patch. If you rely on project-specific CLI config flags, consider setting the equivalent values in `config.toml` until the patch arrives.

Source: #65357.

### `codex cloud` and `codex apply` Removed

The legacy `codex cloud` and `codex apply` commands are removed. Use `codex exec --cloud` instead.

**Before (removed):**
```bash
codex cloud "Run the integration tests"
codex apply patch.diff
```

**After:**
```bash
codex exec --cloud "Run the integration tests"
# For patch application, use standard git apply or codex exec with an explicit apply instruction
```

If you have shell scripts or CI configurations that reference `codex cloud` or `codex apply`, update them before upgrading.

Sources: #65173, #65586.

---

## Known Issues in v0.175.0

Two regressions were reported within hours of the stable cut:

- **#66554** — `-c projects."<path>".…` with a quoted path containing a dot is rejected. Affects project-specific config overrides passed via the deprecated `-c` flag. Workaround: move project config to `config.toml`.
- **#66566** — Cloud file previews fail in new projectless tasks (100% reproduction rate). Affects the native file preview feature in Cloud sessions without an associated project. A hotfix is expected in v0.176.0.

---

## Development Context

v0.175.0 closes a 45-alpha sprint — the longest pre-release cycle in the Codex CLI history to date. The sprint ran from 5–8 December 2026 and encompassed infrastructure for `codex exec --cloud` scripting, the TUI thread-view retention system, the UI Tree visual regression test suite (52 new fixtures), and plugin mention preservation for Cloud sessions.

The v0.177.0-alpha.1 pre-release appeared on 9 December at 01:18 UTC, thirty-five minutes before v0.175.0 itself was tagged at 01:53 UTC, indicating that the development track had already moved on before the stable tag landed.

---

## Summary

| Feature | What it changes |
|---|---|
| `codex exec --cloud` | Cloud tasks scriptable from CI/shell; resumes threads; streams JSON |
| `/diff` worktree-wide | Shows all changes from any subdirectory, not just CWD |
| Plugin hooks | Plugins can register lifecycle hooks via `plugin.json` |
| `tui.max_conversation_width` | Caps conversation pane width on wide terminals |
| Unicode shortcuts | Correct keyboard handling on non-US layouts |
| Provider rate limits in `/status` | Custom provider throttle state visible in `/status` |
| **Breaking:** `-c`/`--config` deprecated | Move config to `config.toml` or dedicated flags |
| **Breaking:** `codex cloud`/`codex apply` removed | Use `codex exec --cloud` |
