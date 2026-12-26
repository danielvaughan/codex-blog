---
title: "Codex Command Center: Vim Navigation and Visible-Row Cloud Subscriptions, What Two Pull Requests Change"
date: 2026-12-14T09:00:00+00:00
last_modified_at: 2026-12-26T10:07:43Z
tags:
  - codex-cli
  - command-center
  - tui
  - vim
  - cloud
  - keybindings
  - source-reading
copy_edited: true
---
# Codex Command Center: Vim Navigation and Visible-Row Cloud Subscriptions, What Two Pull Requests Change

The backlog idea for this article was a tour of the Agent Command Center that leaned on `features.tui_workspace`, a comparison with Claude Code's tabs and a `/status` walkthrough. I found no source for those parts, so I dropped them. What I could read in full are two recent pull requests that change how the Command Center behaves: #67365 (12 December 2026), which decides which Cloud tasks the Command Center subscribes to, and #67617 (13 December 2026), which adds Vim motions for moving in and out of it.[^1][^2] I read their diffs through the GitHub API. The local checkout of `openai/codex` held only commit metadata, so I did not read the files at `main`, I did not run anything, and I did not read the documentation site. For what the Command Center is, see the earlier [Command Center versus T3 Code article](2026-12-09-codex-agent-command-center-vs-t3-code-first-party-tui-vs-multi-agent-control-plane.md).

## Vim motions: `h` in, `l` open

The commit message for #67617 states the behaviour: "In Vim Normal mode, use `h` from an empty prompt to focus the Command Center and `l` to open the highlighted task. Also allow navigation from read-only prompts when Vim is enabled."[^2] Before the change, the only entry key was the plain Left arrow, and a function `agents_navigation_key_available()` checked whether the editor's `move_left` binding included it.[^3]

The new version takes the pressed key and decides per key. In Vim Normal mode, it accepts whatever is bound to `vim_normal.move_left`. A draft in the prompt, a transient input surface or an explicit editor remap still takes precedence, as the file's header comment says.[^3] Keys bound to the composer's submit, queue, shortcut-toggle and history-search actions are refused, so `h` cannot steal a binding the user set.[^3] In Insert mode with a frozen editor, only non-conflicting Vim motions are added and editor-only shortcuts such as `Ctrl+B` are not imported.[^3]

Inside the Command Center, a new file `keymap/navigation.rs` imports the Vim "move right" motions as extra "open" bindings. It skips Left and Right, Tab, Shift-Tab, `?` and Backspace without a modifier, any key already bound to a list action, and any key the Command Center reserves for its own shortcuts.[^4] The author's comment: "Only Right opens a task. Never import Left as a no-op over a native shortcut."[^4]

The footer follows the bindings. The shortcut snapshot for the empty Vim Normal prompt reads `← for agents · ? for shortcuts`, and the read-only "open in another app" view changes from `esc command center` to `h/esc command center`.[^5] The footer shows the first available binding, with the Left arrow tried first.[^3]

## The guard against held keys

The motions create a hazard the arrow key did not: in the Command Center, a Vim letter can also be a task action. The commit message says the change guards "against key repeats across focus changes so holding a navigation key cannot trigger another action, such as stopping a task."[^2]

The code does this in two places. When the Command Center opens from a key other than Left or Esc, `open_agents_overview_from_key` installs an `ActivationKeyGuard::for_task_action` for that key. Its comment: "A Vim motion can also be a task action, including Stop, on the newly focused list."[^6] Inside the list, a repeat event of the `hide` binding is ignored when Vim is enabled.[^7] A third change, `resume_task_input`, stops a legacy fallback guard from swallowing a new press that queued while a task was resuming.[^8] These are defensive details, and I could not test how they feel with a real keyboard. The tests the PR adds cover "remaps, editing states, and held keys", per its message.[^2]

## Cloud tasks: subscribe only to what the screen shows

#67365 changes which Cloud tasks the Command Center listens to. Its description: "Use the task titles rendered in Command Center to select read-only Cloud subscriptions. Prioritize the highlighted task and keep a conversation that's still opening at the front of the list even if it scrolls out of view."[^1]

The mechanism is in the render code. A row counts as visible only if it has room for a status icon (`rect.width > 2`), has no connection notice, is not archived and belongs to a backend. The highlighted row is moved to the front of the `rendered_threads` list, and the others are appended once.[^9] A new file `cloud_rows.rs` ("Maintain read-only Cloud subscriptions for the rows visible in Command Center") takes that list, puts a Cloud conversation that is still connecting first, drops rows that are archived, pending archive, removed or side threads, and passes the result to `set_visible_threads`.[^10] When a row leaves the list, its preview is discarded, and a connecting view with no unsent input and no event store is removed.[^10]

Two behaviours the description names: while a Cloud conversation is connecting, you can scroll the preview history without adding it to scrollback or exports, and unsent drafts survive a failed connection.[^1] The code also guards against stale logins: if the model catalog is no longer current, previews are cleared and the user is told "Cloud connection changed. Reopen Codex to continue." or, after a sign-in change, "Cloud sign-in changed. Sign in again and reopen Codex."[^10] A preload now returns nothing if a task's `updated_at` or `recency_at` has moved since the preview was fetched.[^11]

For a reader with many Cloud tasks, the practical reading is that subscription cost follows what is on screen, with the highlighted task first. I did not measure it, and the PR gives no numbers.

## What I could not source

- `features.tui_workspace` as the gate for the Command Center. The name appears nowhere in these two diffs.
- The Claude Code tab-versus-dock comparison and the claim about which model scales better.
- The `/status` command's contents and its link to the earlier hooks article.
- Which release first contains these two changes. I did not check tags.
- Whether `h` and `l` are documented on the site.

## Sources

[^1]: Commit `2855ee11f4`, "Track visible Cloud threads for Command Center subscriptions (#67365)", 12 December 2026: https://github.com/openai/codex/pull/67365
[^2]: Commit `cc9222fb04`, "Support Vim motions for Command Center navigation in the TUI (#67617)", 13 December 2026: https://github.com/openai/codex/pull/67617
[^3]: `tui/src/bottom_pane/chat_composer/agents_navigation.rs`, `agents_navigation_key_available`, `agents_navigation_hint_for`, in the diff of #67617: https://github.com/openai/codex/pull/67617/files
[^4]: `tui/src/keymap/navigation.rs`, `ListKeymap::with_vim_navigation`, new in #67617.
[^5]: Snapshots `agents_navigation_vim.snap` and `external_writer_view_respects_remapped_left.snap`, in the diff of #67617.
[^6]: `tui/src/app/agents_overview.rs`, `open_agents_overview_from_key`, in the diff of #67617.
[^7]: `tui/src/app/agents_overview_view.rs`, the `hide` binding branch in `handle_task_key`, in the diff of #67617.
[^8]: `tui/src/activation_key_guard.rs`, `resume_task_input`, in the diff of #67617.
[^9]: `tui/src/app/agent_center/rows.rs`, rendering loop, in the diff of #67365: https://github.com/openai/codex/pull/67365/files
[^10]: `tui/src/app/cloud_rows.rs`, `CloudRows`, `check_access`, `update_cloud_rows`, new in #67365.
[^11]: `tui/src/app/agents_overview_preload.rs`, in the diff of #67365.
