---
title: "Codex v0.176.0 Approvals: The Default Reviewer Is Now You, What the Diff Removed, and What Still Pins It"
date: 2026-12-11T09:00:00+00:00
last_modified_at: 2026-12-12T07:09:26Z
tags:
  - codex-cli
  - approvals
  - approvals-reviewer
  - auto-review
  - security
  - enterprise
  - v0.176.0
  - source-reading
copy_edited: true
---

The v0.176.0 release notes put it in one line: "Approval requests now go directly to you by default. Automatic review remains available through `approvals_reviewer`."[^1] The backlog idea for this article added a before/after flow, an `--approve-for-me` interaction and a `plugin.json` angle. I could not source those and have dropped them. What the code does show is narrower and more useful: the change is a deletion of a conditional default, the setting still has three accepted values, and a managed requirement can still pin the answer whatever you put in your own config.[^2][^3]

I read the merged pull request (#66480, "Default to manual approval review", merged 8 December 2026) and the config code on `main` at commit `0a6b835` (11 December 2026). The checkout had no release tags, so I could not pin the code to the v0.176.0 tag. Nothing was run.[^2][^4]

## What the setting is

The `approvals_reviewer` field in `config.toml` is documented in the config schema as "who approval requests are routed to for review once they have been escalated", and the schema adds that it "does not disable separate safety checks such as ARC".[^4] Accepted values are `user`, `auto_review`, and `guardian_subagent`, the last kept as a legacy spelling for compatibility.[^4] The schema describes `auto_review` as a prompted subagent that gathers context and applies a risk-based framework before approving or denying.[^4] Examples of what gets routed: sandbox escapes, blocked network access, MCP approval prompts and ARC escalations.[^4]

The same key also appears under app settings: a default for all apps ("Reviewer for approval prompts unless overridden by per-app settings"), per-app values, and per-tool values.[^4] I did not trace how those layers resolve against the top-level key.

## What changed in the code

Before the pull request, when you did not set the key, the loader chose `auto_review` only if all four of these held:[^2]

1. the model provider was OpenAI;
2. the `GuardianApproval` feature was enabled;
3. the effective permission profile required the workspace-write sandbox;
4. the approval policy was one that routes to the guardian.

Otherwise, it chose `user`.[^2] The pull request deletes that whole block. The fallback branch now sets `ApprovalsReviewer::User` and nothing else; if requirements disallow `user`, it logs a warning ("default approvals reviewer is disallowed by requirements; falling back to required default").[^2] The same text is still on `main`.[^3]

The PR description says approvals now go to the user "including for OpenAI sessions with workspace-write permissions", and that auto review stays available "through an explicit `approvals_reviewer` setting or when managed requirements require it".[^5]

Two things to take from that. The old default was narrow: non-OpenAI providers and non-workspace-write sandboxes already got `user`, and the tests kept those cases at `user`.[^2] So the people who notice the flip are those on OpenAI models in the workspace sandbox. And the change is to a default, not to what auto review does, so nothing in the diff weakens it.

## The tests tell the same story

The pull request renames a test from `thread_start_defaults_to_auto_review_and_respects_manual_override` to `thread_start_defaults_to_manual_review_and_respects_auto_review_override`. It now asserts that a thread started with no setting reports `User`, and that an explicit `AutoReview` is respected, with the approval policy and sandbox unchanged between the two.[^2] A configuration test case for a plain workspace profile flips from `AutoReview` to `User`.[^2] A TUI test checks that a fresh projectless thread starts with manual review.[^2]

## What still pins the reviewer

Managed requirements can constrain the reviewer. The requirements file accepts `allowed_approvals_reviewers`, a list of the same enum values.[^6] The code takes the first entry as the initial value, rejects an empty list ("allowed_approvals_reviewers"), and refuses any candidate not in the list, with an error that names the requirement source.[^6] Two test cases in the pull request show it:[^2]

- `allowed_approvals_reviewers = ['user']` gives `User`;
- `allowed_approvals_reviewers = ['guardian_subagent']` gives `AutoReview`, even with a read-only default profile.

A third case matters for upgrades. With `approval_policy = 'never'` in config and `allowed_approval_policies = ['on-request']` in requirements, the result was `AutoReview` before the change and is `User` after it.[^2] That case shows that the effective policy and the reviewer are resolved separately.

So an organisation that wants auto review needs to say so, either in each user's config or in requirements. Relying on the old default no longer works after v0.176.0.

## A snippet

If you want the previous behaviour on a machine you control, set it explicitly. This is the key and value the schema accepts; I have not run it.[^4]

```toml
# ~/.codex/config.toml
approvals_reviewer = "auto_review"
```

To stay on manual review whatever other layers say, `approvals_reviewer = "user"` is the explicit spelling; the PR tests cover it as `explicit_manual`.[^2]

## A stale line in the schema

On `main`, the schema description for the enum still reads "Eligible OpenAI sessions default to `auto_review`", which the code no longer does.[^3][^4] I checked the generated file at both the PR commit and `main`. Trust the code and the release note over that sentence, and expect it to be corrected.

## What I could not source

- Why the project changed the default. The PR text gives the effect, not the reasoning, and I will not supply a motive.
- The `--approve-for-me` flag and `plugin.json` approval policies from the backlog idea: no source read.
- How app-level and tool-level reviewer settings combine with the top-level key.
- An upgrade checklist from v0.175.x: the diff supports the one point above, that implicit auto review no longer applies. A longer list would be guesswork.

## Sources

[^1]: Release notes for rust-v0.176.0, "New Features", 10 December 2026: https://github.com/openai/codex/releases/tag/rust-v0.176.0
[^2]: Pull request #66480, "Default to manual approval review", changed files `core/src/config/mod.rs`, `core/src/config/managed_config_tests.rs`, `app-server/tests/suite/v2/thread_start.rs`, `tui/src/app/tests/projectless_tests.rs`: https://github.com/openai/codex/pull/66480
[^3]: `core/src/config/mod.rs` on `main` at `0a6b8355dbfc9a9b2de6e5754051211cd02b64ec`, requested-reviewer handling: https://github.com/openai/codex/blob/0a6b8355dbfc9a9b2de6e5754051211cd02b64ec/codex-rs/core/src/config/mod.rs
[^4]: `core/config.schema.json` on `main` at the same commit, `ApprovalsReviewer`, top-level `approvals_reviewer`, and app-level entries: https://github.com/openai/codex/blob/0a6b8355dbfc9a9b2de6e5754051211cd02b64ec/codex-rs/core/config.schema.json
[^5]: Pull request #66480, description: https://github.com/openai/codex/pull/66480
[^6]: `config/src/config_requirements.rs` on `main` at the same commit, `allowed_approvals_reviewers`: https://github.com/openai/codex/blob/0a6b8355dbfc9a9b2de6e5754051211cd02b64ec/codex-rs/config/src/config_requirements.rs
