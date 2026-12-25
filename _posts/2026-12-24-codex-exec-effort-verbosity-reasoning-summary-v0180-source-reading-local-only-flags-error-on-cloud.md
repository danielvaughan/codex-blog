---
title: "codex exec --effort, --verbosity and --reasoning-summary in v0.180.0: A Source Reading (Cloud Rejects Two of Them, It Does Not Ignore Them)"
date: 2026-12-24T09:00:00+00:00
last_modified_at: 2026-12-25T11:06:37Z
tags:
  - codex-cli
  - codex-exec
  - codex-review
  - reasoning-effort
  - verbosity
  - reasoning-summary
  - cloud
  - ci-cd
  - source-reading
  - v0.180.0
copy_edited: true
---
# codex exec --effort, --verbosity and --reasoning-summary in v0.180.0: A Source Reading (Cloud Rejects Two of Them, It Does Not Ignore Them)

`codex exec` and `codex review` take three per-run settings for how the model reasons and writes: `--effort`, `--verbosity` and `--reasoning-summary`. Reading the `rust-v0.180.0` source shows that the three do not behave alike, and that the backlog idea behind this article had one detail wrong. The two local-only flags are not "silently ignored" in `codex exec --cloud`. The code rejects them with an error.[^1]

## What I read, and what I did not

I read files from `openai/codex` at the `rust-v0.180.0` tag (commit `cc8ab2ea5654c15673ca3095fee461c88429a0c3`) with `git show`, because the working tree was a shallow checkout. I did not read the official docs site, I did not run any command, and I did not test against a live model or Cloud.[^2] Every behaviour below comes from the clap definitions, the code that applies them, and the tests in that tag. The backlog's CI cost-saving advice (low effort for boilerplate, high for risky refactors) is a way you might use the flags, not something the source says.

## The three flags

All three are declared in `codex-rs/exec/src/conversation_options.rs` and are `global = true`, so clap accepts them before or after a subcommand such as `resume` or `review`.[^3]

| Flag | Accepted values | Help text in the source |
|---|---|---|
| `--effort <LEVEL>` | A `ReasoningEffort` | "Reasoning effort for the conversation (for example, high). Cloud saves it on the thread." |
| `--verbosity <VALUE>` | `low`, `medium`, `high` | "Set response detail for supported models in local exec and review." |
| `--reasoning-summary <VALUE>` | `auto`, `concise`, `detailed`, `none` | "Set the reasoning summary in local exec and review. On resume, replaces the saved summary." |

Two points in that table matter in practice.

**`--effort` is not limited to low, medium and high.** The `ReasoningEffort` type in `codex-rs/protocol/src/openai_models.rs` has `None`, `Minimal`, `Low`, `Medium` (the default), `High`, `XHigh`, `Max`, `Ultra`, `Persistent`, and a `Custom(String)` for model-defined values the client does not know yet.[^4] Which of those a given model accepts is a model question the source does not answer, so check the model's own documentation before putting `max` or `ultra` in a pipeline.

**`--verbosity` says "for supported models".** An exec test fixture carries `"support_verbosity": false` for a model entry, so a model can declare that it does not support the setting.[^5] I did not trace what happens when you pass `--verbosity` to such a model, so I cannot say whether it is dropped or sent anyway.

## Local, remote and cloud are three different cases

```mermaid
flowchart TD
    A["codex exec / codex review<br/>--effort, --verbosity, --reasoning-summary"] --> B{Where does it run?}
    B -->|Local| C["All three apply as config overrides"]
    B -->|"--remote ADDR"| D["--effort and --model are carried<br/>--verbosity and --reasoning-summary error"]
    B -->|"--cloud"| E["--effort is sent on the Cloud turn<br/>--verbosity and --reasoning-summary error"]
```

**Local.** `apply_conversation_options` turns each flag into a config override on the matching key: `model_verbosity`, `model_reasoning_summary` and `model_reasoning_effort`.[^3][^14] The resume test in the tag passes `--effort high --verbosity high --reasoning-summary detailed` after `resume --last` and asserts that the request sent to the model carries `reasoning.effort = "high"`, `text.verbosity = "high"` and `reasoning.summary = "detailed"`.[^7]

**Cloud and remote.** `apply_local_value` checks `self.cloud.enabled || self.remote.is_some()`. If either is true and a value was supplied, it returns an error built from the flag name: "`--verbosity <VALUE> requires local exec or review`", and likewise for `--reasoning-summary`.[^3] A test pins the same behaviour for two related flags: `--approvals-reviewer` and `--web-search` produce "requires a local exec prompt, resume, or fork" when used with `--cloud`, with `--remote`, or on the `review` subcommand.[^8] So the rule I can support is that a CI job which passes `--verbosity` to a Cloud run fails at argument validation. It does not run with the flag quietly dropped.

**`--effort` is the exception.** For Cloud, `apply_conversation_options` returns early after one check, and `lib.rs` passes `conversation.effort` into `remote::run_cloud`.[^3][^6] The pull request that added the flag, #68370, explains why: "Cloud exec rejects `-c model_reasoning_effort=...`, leaving callers without a way to set reasoning effort. Pass `--effort` directly when starting a cloud turn so the thread saves the setting."[^9] The early check refuses an unknown custom level for Cloud with "Unsupported --effort level for --cloud. Try low, medium, or high." The one custom value it lets through is `disabled`, which a test exercises on `resume`.[^3][^10]

For `--remote ADDR`, `remote.rs` states that remote supports "prompt, resume by UUID, model, reasoning effort, and output options".[^11] The `--remote` help in `cli.rs` adds that new turns inherit the thread's model and effort, and that `--model` and `--effort` update those defaults.[^12]

## Resume: effort and summary behave differently

- For `--reasoning-summary`, the code in `lib.rs` says "Saved summaries take precedence unless the resume request explicitly selects one."[^13] Passing the flag on `resume` replaces the saved summary. Omit it and the saved one stays.
- `--verbosity` on a promptless `fork` is refused with "`--verbosity <VALUE> requires a prompt when forking`", because that fork saves settings but never starts a turn.[^3][^7]

## The `-c` route is deprecated

Each of these settings used to be reachable with `-c key=value`. `ConversationFlag::select` prints a warning to stderr when it sees the old override: "Warning: -c/--config for model_reasoning_effort is deprecated. Use --effort <LEVEL>."[^14] For Cloud, #68370 says `-c model_reasoning_effort` is rejected outright.[^9] A test in the tag shows that when `-c model_reasoning_effort=low` is set alongside `--cloud --effort high`, validation fails, so do not mix the two.[^10] For local and remote runs, #68370 makes `--effort` win over `-c model_reasoning_effort` "even when the overridden value is invalid".[^9]

## What this means for a pipeline

Everything here follows from the source, and nothing from live runs:

1. `--effort` is the portable flag. It works locally, against `--remote`, and with `--cloud`.
2. `--verbosity` and `--reasoning-summary` are for local `exec` and `review` only. Keep them out of any job that uses `--cloud` or `--remote`, or the job fails before it starts.
3. Replace `-c model_reasoning_effort=...` with `--effort` in existing scripts to remove the deprecation warning, and never combine them on a Cloud run.
4. On `resume`, pass `--reasoning-summary` again if you want a different summary from the one the thread saved.

I did not establish what any effort level costs or how long it takes, which models support `--verbosity`, or how the Cloud service treats an effort the model does not offer. Those need the docs or a measured run.

## Sources

[^1]: Backlog entry "Using `--effort`, `--verbosity`, and `--reasoning-summary` in `codex exec` for Production Pipelines", `notes/article-ideas.md`, added 24 December 2026. It cites the v0.180.0 release notes and third-party posts, none of which I opened; its claim that the two flags are "silently ignored" in Cloud is contradicted by the source below.
[^2]: Scope note: files read with `git show rust-v0.180.0:<path>` in a shallow checkout of `openai/codex`. The tag commit is `cc8ab2ea5654c15673ca3095fee461c88429a0c3` (23 December 2026). The docs site was not consulted and nothing was run.
[^3]: `codex-rs/exec/src/conversation_options.rs`, `ConversationOptions`, `apply_local_value`, `apply_conversation_options`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/src/conversation_options.rs
[^4]: `codex-rs/protocol/src/openai_models.rs`, `enum ReasoningEffort`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/protocol/src/openai_models.rs
[^5]: `codex-rs/exec/tests/suite/daybreak.rs`, a model fixture with `"support_verbosity": false`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/tests/suite/daybreak.rs
[^6]: `codex-rs/exec/src/lib.rs`, the call to `remote::run_cloud` with `conversation.effort`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/src/lib.rs
[^7]: `codex-rs/exec/tests/suite/resume.rs`, the resume-with-global-flags test and the promptless-fork `--verbosity` case: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/tests/suite/resume.rs
[^8]: `codex-rs/exec/src/cli_tests.rs`, `prompt_options_require_a_local_exec_prompt_resume_or_fork`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/src/cli_tests.rs
[^9]: Pull request #68370, "Add `--effort` to `codex exec` and `codex review`", commit `96954accd2810de0e115d0e2e14ad981800b5f9e` (16 December 2026), read from its commit message in git; it is an ancestor of the v0.180.0 tag.
[^10]: `codex-rs/exec/src/cli_tests.rs`, `cloud_exec_keeps_explicit_effort_out_of_config_overrides`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/src/cli_tests.rs
[^11]: `codex-rs/exec/src/remote.rs`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/src/remote.rs
[^12]: `codex-rs/exec/src/cli.rs`, the `--remote` help text: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/src/cli.rs
[^13]: `codex-rs/exec/src/lib.rs`, the resume branch with `override_saved_summary`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/exec/src/lib.rs
[^14]: `codex-rs/utils/cli/src/conversation_flag.rs`, the flag keys and `ConversationFlag::select`: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/utils/cli/src/conversation_flag.rs
