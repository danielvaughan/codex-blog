---
title: "Codex --approve-for-me: What the Flag Expands To, and How It Carries Into exec, resume and fork"
date: 2026-12-16T09:00:00+00:00
last_modified_at: 2026-12-25T10:27:01Z
tags:
  - codex-cli
  - approve-for-me
  - approvals
  - sandbox
  - exec
  - resume
  - source-reading
copy_edited: true
---
# Codex --approve-for-me: What the Flag Expands To, and How It Carries Into exec, resume and fork

The backlog idea for this article was an upgrade playbook for the removals in v0.175.0, with one section on why `--approve-for-me` "carry-over" was removed and what that does to scripts. I could not source the removal claims (that `codex cloud` and `codex apply` are gone, that `-c` is deprecated, that carry-over changed), so I left the playbook alone. What I could read is how the flag behaves today: what it expands to, and how it interacts with `exec`, `resume` and `fork`, which is the question a script author needs answered. I read `openai/codex` at `c618b10` (15 December 2026) in a local checkout, mostly `utils/cli`, `cli/src/main.rs` and its tests, and `tui/src/lib.rs`. I did not run Codex, I did not read the documentation site, and I did not check which release changed what.

## What the flag is

`--approve-for-me` is declared on the shared CLI options, with the help text "Route approval requests through automatic review using the workspace-write sandbox." It has a second name, `--not-so-yolo`, which the help output hides.[^1][^2] It conflicts with `--sandbox` and with `--dangerously-bypass-approvals-and-sandbox`, and on the interactive command it also conflicts with `--ask-for-approval`. A test checks that each of the three pairings is rejected as an argument conflict.[^1][^2][^3]

## It is three config overrides

The flag has no behaviour of its own. `take_auto_review_config_overrides` clears the boolean and appends three raw `-c`-style overrides, in this order:[^4]

```toml
approvals_reviewer = "auto_review"
approval_policy    = "on-request"
sandbox_mode       = "workspace-write"
```

The unit test asserts exactly that list for both spellings of the flag.[^5] Two consequences follow from reading it.

- **It is a bundle, not a mode.** The reviewer, the approval policy and the sandbox are set together. Because these are command-line overrides, I expect them to take precedence over the same keys in your config file for the session the flag applies to, but I did not trace the config loader.
- **The reviewer key is the one the 11 December default change touched.** My earlier article on `approvals_reviewer` covers the default; here the flag simply sets `auto_review` explicitly, so it does not depend on that default.

I did not read how `auto_review` decides what to approve. That is a separate code path, and nothing in these files describes it.

## Into `codex exec`

The root flag reaches `exec`. In the test `approve_for_me_defaults_propagate_from_root_to_exec`, `codex --approve-for-me exec summarize` produces the same three overrides on the exec side and leaves its own `sandbox_mode` field empty.[^6]

The ordering rules come from `inherit_exec_root_options`. If the subcommand has chosen a sandbox for itself, meaning `--sandbox`, `--approve-for-me` or the bypass flag, the root's sandbox, auto-review and bypass settings are not inherited. Otherwise all three are copied from the root.[^7] The tests show the effect:

- `codex --sandbox read-only exec --approve-for-me`: the root `read-only` is dropped, the sandbox field is empty and the three overrides apply.[^8]
- `codex --approve-for-me exec --sandbox read-only`: the exec-level `--sandbox read-only` is kept in the sandbox field, and the three overrides are still present, including `sandbox_mode="workspace-write"`. The test is named "partially overrides". It asserts both facts side by side and nothing about which one wins when the config is loaded, and I did not trace that, so I would not rely on `read-only` here without running it.[^9]

## Into `resume` and `fork`

The interactive path is different, because the flag is not turned into overrides straight away. `merge_interactive_cli_flags` pulls it out first, builds the three overrides on a copy of the config overrides, and stores the result as an `InitialApprovalPreset` with a boolean, `overrides_root_permissions`, which is true only when the flag was given on the subcommand itself.[^10][^11] A comment says the extraction happens so the preset cannot erase root permissions.[^10]

Two tests pin down the precedence:

- `codex --approve-for-me resume --ask-for-approval never`: the subcommand's explicit `never` is kept as the approval policy. The preset is stored with `overrides_root_permissions` false, and the interactive `-c` list is empty.[^12]
- `codex --ask-for-approval never --sandbox read-only resume --approve-for-me` (and the same with `fork`): the root's `never` and `read-only` stay on the interactive command, and the preset is stored with `overrides_root_permissions` true.[^13]

When the TUI starts, it applies the preset to the initial thread. If `overrides_root_permissions` is true, it clears the root's `sandbox_mode` and `approval_policy` before loading the preset's config, so a flag typed after `resume` beats a flag typed before it.[^14] If it is false, the root values stay in the overrides. I did not trace which source then wins for each key, so treat the flag-before-subcommand case as unconfirmed.

A comment in the same block says the resolved config is kept out of the launch config used by `/new` and later `/resume` commands.[^14] That fits the help text for the interactive command: the flag "applies to the initial conversation only", and with `codex agents` it applies throughout the session. The `exec` help omits both sentences, and a test checks that.[^2][^15] In practice, if you start with `--approve-for-me` and then run `/new` inside the TUI, I would not assume the new conversation is in auto review. The comment says it is not carried, but I did not start a session to see it.

## The failure cases in the TUI

All three are in `tui/src/lib.rs`, in the branch that handles an initial preset:[^14]

- `--last` with no conversation to resume stops with "No conversation selected to resume with --approve-for-me."
- Resuming a remote task stops with "Permission overrides are not supported when resuming a remote task." The check applies when the session is a resume and the app server is not the embedded one.
- `--add-dir` is validated against the scoped config that the preset produces, not the launch config. If the resulting permissions cannot write to the directory, startup fails with "Error adding directories".

The last point matters because of a fix landed on 15 December. Pressing Esc in the resume picker starts a fresh session on purpose, and the TUI had treated that as a failed resume and rejected `--approve-for-me`. Commit `6b5312b` (#68119) makes the code use the picker's selection, so only a failed `--last` lookup is an error, and it skips the early `--add-dir` check when a preset will set the permissions. Its test presses Esc in an empty picker and checks that `/status` shows "Approve for me" with `--sandbox read-only`, `--add-dir .` and `--strict-config`.[^16]

## What this means for scripts

These are readings of the code, not measurements.

- **In `exec`, put the flag where you mean it.** After `exec`, it replaces the root's sandbox choice. Before `exec`, it is inherited unless `exec` picks its own.[^7][^8]
- **Do not combine it with `--sandbox` on the same command and expect a mix.** On the interactive command it is a parse error. On `exec` the sandbox field and the overrides disagree, and I have not seen how the disagreement resolves.[^3][^9]
- **For `resume` and `fork`, say it after the subcommand** if you want it to win over root permissions.[^13][^14]
- **Do not assume it survives `/new`.** The source comment says the preset is kept out of the launch config.[^14]

## What I could not source

- The v0.175.0 removals and the claim that `--approve-for-me` carry-over was removed. I found tests for the current carry-over rules, not a record of a change.
- Which release introduced `--not-so-yolo` or the flag itself. I did not check tags.
- How `auto_review` decides to approve or deny. I read only the flag plumbing.
- What the documentation site says about the flag.
- The runtime result of any combination above. No command was run.

## Sources

All paths are in `openai/codex` at `c618b10` (https://github.com/openai/codex).

[^1]: `codex-rs/utils/cli/src/shared_options.rs`, the `auto_review` field (`--approve-for-me`, alias `not-so-yolo`, conflicts with `sandbox_mode` and `dangerously_bypass_approvals_and_sandbox`), lines 49-54.
[^2]: `codex-rs/tui/src/cli.rs`, `mark_tui_args`, which adds the conflict with `approval_policy` and the interactive-scope help text, around line 169.
[^3]: `codex-rs/cli/src/main.rs`, test `approve_for_me_conflicts_with_explicit_interactive_permissions`, around line 3449.
[^4]: `codex-rs/utils/cli/src/shared_options.rs`, `SharedCliOptions::take_auto_review_config_overrides`, lines 84-96.
[^5]: `codex-rs/cli/src/main.rs`, test `approve_for_me_configures_interactive_mode`, line 3295.
[^6]: `codex-rs/cli/src/main.rs`, test `approve_for_me_defaults_propagate_from_root_to_exec`, line 3329, and the helper `finalize_exec_from_args`.
[^7]: `codex-rs/utils/cli/src/shared_options.rs`, `inherit_exec_root_options`, the `self_selected_sandbox_mode` check.
[^8]: `codex-rs/cli/src/main.rs`, test `later_approve_for_me_overrides_root_exec_sandbox`, line 3368.
[^9]: `codex-rs/cli/src/main.rs`, test `later_exec_sandbox_partially_overrides_approve_for_me`, line 3344.
[^10]: `codex-rs/cli/src/main.rs`, `merge_interactive_cli_flags`, lines 2774-2792, including the comment about extracting the preset first.
[^11]: `codex-rs/tui/src/cli.rs`, `InitialApprovalPreset { config, overrides_root_permissions }`, line 13.
[^12]: `codex-rs/cli/src/main.rs`, test `later_resume_approval_policy_partially_overrides_approve_for_me`, line 3389.
[^13]: `codex-rs/cli/src/main.rs`, test `approve_for_me_preserves_root_permissions_for_later_sessions`, line 3416.
[^14]: `codex-rs/tui/src/lib.rs`, the `initial_permission_config` block, lines 2263-2320 (errors, remote-resume check, `overrides_root_permissions` handling, scoped config and the `--add-dir` check).
[^15]: `codex-rs/cli/src/main.rs`, test `approve_for_me_help_explains_interactive_scope_and_hides_alias`, line 3316.
[^16]: Commit `6b5312b`, "Preserve `--approve-for-me` when leaving the resume picker with Esc (#68119)", touching `codex-rs/tui/src/lib.rs` and `codex-rs/cli/tests/daemon_startup.rs`.
