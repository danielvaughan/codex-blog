---
title: "codex exec --cloud in Scripts: The Flags It Refuses, How Resume Really Works, and When It Exits Non-Zero"
date: 2026-12-10T09:00:00+00:00
last_modified_at: 2026-12-24T11:38:52Z
tags:
  - codex-cli
  - codex-exec
  - cloud
  - ci-cd
  - automation
  - v0.175.0
  - source-reading
copy_edited: true
---
# codex exec --cloud in Scripts: The Flags It Refuses, How Resume Really Works, and When It Exits Non-Zero

The backlog idea for this article promised `codex exec --cloud` as a clean CI primitive: a JSON result schema, a `--resume` flag, budget guards. I could not source most of that. What the source does show is more useful for anyone writing a script: `--cloud` is a narrow mode that rejects a long list of flags before it opens a thread, resumes through a subcommand rather than a flag, and has two specific ways of failing a pipeline step.[^1][^2] I read `openai/codex` at commit `7d31c81` on `main` (9 December 2026). The checkout had no release tags, so I could not pin this to the v0.175.0 tag itself. Nothing was run, no Cloud account was used, and I did not read the documentation site.[^3]

## What `--cloud` and `--env` are

`CloudOptions` defines two flags: `--cloud` ("Open the session on Codex Cloud") and `--env ENV_ID` ("Use this saved Cloud environment when starting a thread with --cloud").[^1] `exec` marks both global, so they work before or after a subcommand.[^4] `--env` without `--cloud` is an error: "--env requires --cloud".[^1]

If you pass no `--env` and you are starting a new thread, the code derives a project from your local working directory instead. On a resume it passes no environment at all.[^2]

## What it refuses

The point for scripts: `--cloud` fails fast, before a thread exists. A test named `cloud_exec_rejects_unsupported_options_before_starting_a_thread` pins five invalid forms, including `--cloud --ephemeral`, `review --cloud`, `fork --cloud` and `--cloud --remote`.[^5] The validators reject:

| Refused with `--cloud` | Where |
|---|---|
| `--oss`, an OSS provider, a v2 config profile | `cloud_options.rs`[^1] |
| `--sandbox` mode, `--auto-review`, `--dangerously-bypass-approvals-and-sandbox`, hook-trust bypass | `cloud_options.rs`[^1] |
| `--worktree`, `--add-dir` | `cloud_options.rs`[^1] |
| `--remote` and its auth-token variable | `remote.rs`[^2] |
| `--trust`, `--ephemeral`, `--ignore-rules`, `--thread-source`, `--cyber-access-program`, `--output-schema` | `remote.rs`[^2] |
| `exec fork` and `exec review` | `remote.rs`[^2] |

Those are the user-visible rows. The error text for the first three groups is one sentence: "--cloud cannot apply local provider, profile, permission, or worktree options".[^1] Local `-c` overrides are checked too. Only `model`, `forced_login_method`, `forced_chatgpt_workspace_id`, `cli_auth_credentials_store`, `features.tui_multi_backend` and keys beginning `tui.` are allowed; any other key fails with "--cloud cannot enforce the local config override".[^1]

Two consequences for a pipeline. First, a script that today runs `codex exec --sandbox read-only --output-schema schema.json ...` cannot add `--cloud` and keep those flags; it has to drop them, and the structured-output guarantee goes with `--output-schema`.[^2] Second, the permissions of a Cloud run are not set by your command line at all. I did not find where they are set, and I will not guess.

## Resume is a subcommand, with its own rules

The earlier article on v0.175.0 shows `codex exec --cloud --resume <thread-id> "..."`.[^6] In the `exec` CLI I read, resume is a subcommand (`Resume(ResumeArgs)`), and the Cloud path accepts nothing else: `exec fork` and `exec review` are rejected, and the preparation step errors with "remote resume requires a thread UUID" unless the id parses as a UUID.[^2][^4] `--last` and `--all` are rejected on this path.[^2] So the shape is closer to:

```bash
codex exec --cloud "Investigate the flaky test in payments"
codex exec resume --cloud 2f9c1c1e-0000-0000-0000-000000000000 "Continue"
```

That second line is my reading of the parser, not a command I ran, and the UUID is a placeholder. The validator also forbids changing things on resume: passing `--env`, `--model` or a `-c model=...` override fails with "Cloud resume uses the thread's saved environment and model".[^1] The test list includes `resume --cloud --env saved thread hello` as an invalid form.[^5]

The model is also fixed at creation. A code comment says "Cloud exec selects its model at thread creation", and the turn request sends no model for Cloud.[^2]

## When a step fails, and when it should

Two failure paths matter for CI, and both are in the source.

**The run hits an error or truncated output.** After the event loop, the code exits with status 1 if an error was seen or the output was truncated.[^7] It also declines to write the final output if an interrupt cut off the last event, rather than reporting success.[^7] A `--last-message-file` from an earlier run is only replaced after the completed turn has been recovered, which is what a test named `cloud_exec_only_replaces_output_after_recovering_the_completed_turn` covers.[^8] So the file is a reasonable thing to read in a later step, but only trust it when the step succeeded.

**The Cloud thread needs a human.** If the thread's status changes to active with non-empty flags, `exec` stops with an error: "Cloud thread <id> is waiting for approval or user input. Open it in an interactive client to continue."[^7] For a script this is the useful behaviour: the step fails rather than hangs. It also means a task that asks a question will never complete unattended; design prompts so the agent has what it needs.

One more guard, for retries. If the turn request fails after the thread exists, the error is wrapped as "Check Cloud thread <id> (message <id>) before retrying submission".[^2] That wording is a warning against blind re-runs: a retry might submit the same prompt twice. A script should record the thread id (it is printed when the thread starts) and use `exec resume` to inspect or continue, instead of repeating the original command.[^2]

## Authentication in CI

A source comment says Cloud "checks the saved ChatGPT login at connection time" and that the local check, which prefers `CODEX_API_KEY`, can clear the saved login on a mismatch, so the local login check is skipped when `--cloud` is on.[^9] I did not find how a CI runner should provide that saved login, and I would not assume `CODEX_API_KEY` works for Cloud. Settle that with a throwaway job before you build on it.

## A cautious wrapper

This is untested and keeps to what the source supports:

```bash
set -euo pipefail
out=$(mktemp)
if ! codex exec --cloud --env "$CODEX_CLOUD_ENV" --json \
      --last-message-file "$out" "$PROMPT" > events.jsonl; then
  echo "Cloud run failed or needed a human; see events.jsonl" >&2
  exit 1
fi
cat "$out"
```

`--json` selects the JSON event processor in the Cloud path.[^2] I did not read its output schema, so parse the events by looking at a real run, not by assuming a shape. In particular I found nothing that supports the `.files[]` filter shown in the earlier article.[^6]

## What I could not source

- Quota: the idea said Cloud tasks draw on the same weekly quota as interactive use. I found no source for that, and I make no claim.
- The `codex cloud` and `codex apply` removals and the `--approve-for-me` change: I did not read those code paths here.
- The GitHub Actions composite action from the idea: not written, because authentication in a runner is unconfirmed.

## Sources

[^1]: `utils/cli/src/cloud_options.rs`, `CloudOptions` and `validate`: https://github.com/openai/codex/blob/7d31c813d11b63b2be1a54f577b3e44ac4062ec1/codex-rs/utils/cli/src/cloud_options.rs
[^2]: `exec/src/remote.rs`, `validate_cloud`, `run_cloud`, `prepare`, `run_turn`: https://github.com/openai/codex/blob/7d31c813d11b63b2be1a54f577b3e44ac4062ec1/codex-rs/exec/src/remote.rs
[^3]: Scope note: source read in the `openai/codex` repository at `7d31c813d11b63b2be1a54f577b3e44ac4062ec1`; no tags available locally; backlog entry in `notes/article-ideas.md` (added 2026-12-10).
[^4]: `exec/src/cli.rs`, global `cloud` and `cloud_env` arguments and the `Resume` subcommand: https://github.com/openai/codex/blob/7d31c813d11b63b2be1a54f577b3e44ac4062ec1/codex-rs/exec/src/cli.rs
[^5]: `exec/src/cli_tests.rs`, `cloud_exec_rejects_unsupported_options_before_starting_a_thread`: https://github.com/openai/codex/blob/7d31c813d11b63b2be1a54f577b3e44ac4062ec1/codex-rs/exec/src/cli_tests.rs
[^6]: [Codex CLI v0.175.0 Stable](2026-12-09-codex-v0175-stable-release-exec-cloud-diff-worktree-plugin-hooks-config-deprecation.md), this knowledge base, 9 December 2026 (cites #65586 and #65173, which I did not open).
[^7]: `exec/src/lib.rs`, event loop end of `finish_turn`: https://github.com/openai/codex/blob/7d31c813d11b63b2be1a54f577b3e44ac4062ec1/codex-rs/exec/src/lib.rs
[^8]: `exec/src/remote_tests.rs`: https://github.com/openai/codex/blob/7d31c813d11b63b2be1a54f577b3e44ac4062ec1/codex-rs/exec/src/remote_tests.rs
[^9]: `exec/src/lib.rs`, comment before the `cloud.enabled` branch: https://github.com/openai/codex/blob/7d31c813d11b63b2be1a54f577b3e44ac4062ec1/codex-rs/exec/src/lib.rs
