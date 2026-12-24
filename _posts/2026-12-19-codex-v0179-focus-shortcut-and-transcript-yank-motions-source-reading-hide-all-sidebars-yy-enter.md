---
title: "Codex v0.179.0 Focus Shortcut and Transcript Yank Motions: What Three Pull Requests Actually Do"
date: 2026-12-19T09:00:00+00:00
last_modified_at: 2026-12-24T11:38:52Z
tags:
  - codex-cli
  - v0.179.0
  - tui
  - vim
  - keybindings
  - transcript
  - source-reading
copy_edited: true
---
# Codex v0.179.0 Focus Shortcut and Transcript Yank Motions: What Three Pull Requests Actually Do

The [v0.179.0 release notes](https://github.com/openai/codex/releases/tag/rust-v0.179.0) list three terminal UI changes in one line each: a shortcut to hide both sidebars (#68006), Vim-style yank motions in transcript select mode (#67780), and `Enter` to open links there (#67667). This article reads those three pull requests and the code at the release tag (`def35dcf1e`) to say what each one does. It supplements the [release summary](2026-12-18-codex-v0179-stable-sidebar-toggle-vim-copy-sandbox-retry-approval-cloud-pins.md); it does not repeat it.

**Scope.** I read the pull request descriptions and the Rust source in `codex-rs/tui` and `codex-rs/config`. I did not run Codex, did not read the docs site, and did not watch any video. Anything not in those sources is not claimed.

## Conversation-only shortcut (#68006)

[PR #68006](https://github.com/openai/codex/pull/68006) says: "Use `leader o` (`Ctrl+X` then `o` by default) to hide both side panes and return focus to the main conversation without losing the current draft."

What the source adds:

- **It is a keymap action named `hide_all_sidebars`.** The config schema describes it as "Hide Command Center and the sidebar with a key chord (default `leader o`)" (`codex-rs/config/src/tui_keymap.rs`). You can rebind it under `tui.keymap.global`. The tests in the PR use values such as `hide_all_sidebars = ['leader o', 'f12 o']`.
- **`leader` is itself configurable.** It is a separate `global` key, "Prefix for persistent, context-aware shortcut menus". `Ctrl+X` is the default leader per the PR text; the tests also set it to other keys.
- **It is conditional.** `can_hide_all_sidebars` (`tui/src/app/conversation_workspace.rs`) returns false when the main composer shortcut is not available. Otherwise it is true if the Command Center workspace is open or the sidebar pane reports it can be hidden. The PR says the shortcut guide shows the action "only when available", and that existing shortcuts are preserved "when the default chord would conflict".
- **The draft survives.** The PR lists tests for "returning to the composer without typing a held shortcut key into the draft".

I found nothing in the PR saying the same chord brings the sidebars back, so I do not claim that. The earlier release summary's "press it again to restore" is not supported by what I read.

## `y` yank motions in transcript select mode (#67780)

[PR #67780](https://github.com/openai/codex/pull/67780) describes the behaviour: "With no selection, press `yy` to copy the current line or combine `y` with a motion to copy text without moving the cursor or scrolling." Its examples are `yw` (up to the next word) and `y$` (through the end of the line). "With a selection, `y` copies the marked text and `Y` expands it to whole lines where available."

The footer strings in `tui/src/transcript_view/footer.rs` list what the pending-`y` state accepts:

| After pressing `y` | Footer hint in source |
| --- | --- |
| `y` again | copy line |
| `h`, `l`, `w`, `b`, `e`, `0`, `$` | copy text |
| `j`, `k`, `g`, `G` | copy lines |
| `Esc` | cancel |

Details from `select_mode/yank.rs` and `select_mode.rs`:

- **A yank builds a mark without moving the caret.** The file's header comment says a yank motion "builds a normal mark without moving the caret or scrolling the viewport", and the clipboard then handles it "just like a visual selection".
- **`yw` stops before the next word**, or at the end of the line if this is the last word on it. Backward motions exclude the character under the original caret.
- **`Y` is not always bound to line yank.** `can_yank_lines` is false if you have bound `Y` yourself in the transcript select context. The footer then shows `yy` instead of `Y/yy`.
- **`yg` can need older history.** If unloaded transcript pages exist, the code loads them first and shows "Loading older lines to copy · esc cancel". The PR says the clipboard is written once, and skipped if loading fails, you cancel, or another thread has focus.
- **`Esc` cancels a pending yank** without closing the transcript.

## `Enter` on a link (#67667)

[PR #67667](https://github.com/openai/codex/pull/67667): "Pressing `Enter` on a link opens it without leaving select mode. If text is marked, `Enter` still copies the selection." The link is resolved "from the keyboard cursor", so a mouse hovering over a different link does not redirect it. The footer shows the shortcut when the cursor is on a link.

In the code (`handle_select_mode_key`), `Enter` with marked text returns a copy-and-follow action, and the select-mode footer labels it "enter copy & latest". With nothing marked, `Enter` opens the link under the cursor if there is one; otherwise it exits select mode. The footer hints also show `enter/q/esc close` when nothing is marked, so on a plain line `Enter` closes select mode.

## Practical notes

- If `Ctrl+X` clashes with your terminal or editor, set `tui.keymap.global.leader`. If only the `o` clashes, set `hide_all_sidebars`.
- If you rely on `Shift+Y` for something else in select mode, bind it there and expect `yy` only.
- The `Enter` behaviour changes meaning by state: copy when marked, open when on a link, close otherwise.

## What I did not verify

- How to enter transcript select mode, and its default key.
- Whether the shortcut works in every terminal; I ran nothing.
- Anything about the other v0.179.0 items, including `codex exec` changes. The release notes I read list none.

## Sources

- [rust-v0.179.0 release notes](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
- [PR #68006](https://github.com/openai/codex/pull/68006), [PR #67780](https://github.com/openai/codex/pull/67780), [PR #67667](https://github.com/openai/codex/pull/67667)
- [openai/codex at rust-v0.179.0](https://github.com/openai/codex/tree/rust-v0.179.0): `codex-rs/config/src/tui_keymap.rs`, `codex-rs/tui/src/app/conversation_workspace.rs`, `codex-rs/tui/src/transcript_view/select_mode.rs`, `select_mode/yank.rs`, `footer.rs`
