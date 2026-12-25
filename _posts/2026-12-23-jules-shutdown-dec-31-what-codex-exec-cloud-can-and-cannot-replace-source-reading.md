---
title: "Jules Shuts Down on 31 December: What `codex exec --cloud` Can and Cannot Take Over, Read from the Source"
date: 2026-12-23T09:00:00+00:00
last_modified_at: 2026-12-25T10:27:01Z
tags:
  - codex-cli
  - codex-exec
  - cloud
  - jules
  - migration
  - automation
  - source-reading
copy_edited: true
---
# Jules Shuts Down on 31 December: What `codex exec --cloud` Can and Cannot Take Over, Read from the Source

Google's Jules coding agent is going away on 31 December 2026, and anyone with scripts around it has eight days.[^1] The backlog idea for this article was a one-to-one migration guide to Codex CLI. I could source the Codex half well and the Jules half only partly, and several claims in the idea did not survive. This is what holds up.

## Scope, and what I could not reach

- **Jules side:** I read search-result summaries of press and blog coverage; I could not open Google's own Jules notice or any of those pages, because the session's network settings block them.[^1] Everything below about Jules is therefore second-hand, and I attribute it that way.
- **Codex side:** read from `openai/codex` at commit `254fb63` (`main`, 23 December 2026), by reading files from git. Nothing was run, no Cloud account was used, and I did not read the documentation site.[^2]

## What the coverage says about Jules

Several outlets report the same timeline, citing Google's notice of 29 October 2026: sessions could be finished until 11 November, Jules is then read-only (past sessions viewable, no new work), and it is turned off on 31 December.[^1] One report says Google framed it as unifying its agentic coding work, with the technology moving into Antigravity, and that the announcement does not say when every Jules capability will exist there.[^1] Another warns that scripts or CI jobs that call the Jules API or `jules` command will break at shutdown, and that exported environment-variable files may contain secrets.[^1] I could not confirm any of that against Google's page.

One consequence of those dates, if they are right: new Jules tasks have not been possible since 12 November, so "migrate scheduled work before 31 December" is mostly about exporting history and replacing any automation that is already dead.

## What the backlog idea claimed that I could not source

- **"Codex has a Jules-style GitHub Issues integration, or needs a webhook workaround."** I found nothing in the Codex source I read that listens to GitHub issues. I do not know what the supported route is; do not build on the idea's workaround.
- **"`codex --cloud`".** The flag exists on `exec` (below), not as a bare top-level form that I could confirm.
- **A feature-for-feature mapping.** I have no Jules feature list from a primary source, so I cannot say what maps.

## What `codex exec --cloud` does, as of today's source

The two flags are `--cloud` ("Open the session on Codex Cloud") and `--env ENV_ID` ("Use this saved Cloud environment when starting a thread with --cloud").[^3] `--env` without `--cloud` fails with "--env requires --cloud", and an empty ID fails with "--env requires a saved environment ID".[^3]

`--cloud` refuses, before any thread exists, local provider, profile, permission and worktree options: `--oss`, `--sandbox`, `--auto-review`, `--dangerously-bypass-approvals-and-sandbox`, hook-trust bypass, `--worktree` and `--add-dir` all fail with "--cloud cannot apply local provider, profile, permission, or worktree options".[^3] A `-c` override is allowed only for `model`, `forced_login_method`, `forced_chatgpt_workspace_id`, `cli_auth_credentials_store`, `features.tui_multi_backend` and `tui.*` keys.[^3] So a Jules-replacement script cannot carry over a local sandbox policy; the run's permissions are not set from your command line.

This is a change from my reading of 9 December in one place. On resume or fork, the message is now "Cloud manages the environment and model when you resume or fork", and it rejects `--env`, a model flag or a `model` override.[^3] The earlier article quoted older wording.[^4]

## Two behaviours that matter for unattended jobs

- **A thread that needs a human stops the job.** If the Cloud thread is waiting, `exec` errors with "Cloud thread <id> is waiting for approval or user input. Open it in an interactive client to continue."[^5] Jules-style fire-and-forget tasks must carry enough information in the prompt, or they will fail rather than hang.
- **Retrying is not safe by default.** If submitting the turn fails after the thread exists, the error says "Check Cloud thread <id> (message <id>) before retrying submission".[^6] Record the thread ID and look at the thread before re-running.

For resume, a UUID is required: the code errors with "remote resume requires a thread UUID".[^6] Details of the exit codes and resume shape are in the earlier article.[^4]

## A migration checklist limited to what I can support

1. Export Jules history and any environment files now, via whatever route Google's notice gives; treat exported env files as secrets.[^1]
2. List every script, CI job or cron entry that calls Jules, and mark each as dead or live.
3. For each, decide whether a `codex exec --cloud --env <id> "<prompt>"` run fits. Drop any local sandbox, worktree or `--add-dir` flags; they will be refused.[^3]
4. Make the prompt self-sufficient, since a waiting thread fails the step.[^5]
5. Test one run with a throwaway job. I did not establish how a CI runner should authenticate to Cloud, so settle that first.[^4]

## Sources

[^1]: Second-hand: web-search summaries of coverage including magica.com, leanopstech.com, fourweekmba.com and TechRadar (searched 23 December 2026). None of those pages, nor Google's Jules notice, could be opened from this session. Also the backlog entry in `notes/article-ideas.md` (BeevR, December 2026).
[^2]: Scope note: files read from git in `openai/codex` at `254fb6369c0ee81c68cdcf0c996116e7156410a4`; the working tree is sparse so files were read with `git show`.
[^3]: `codex-rs/utils/cli/src/cloud_options.rs`, `CloudOptions` and `validate`: https://github.com/openai/codex/blob/254fb6369c0ee81c68cdcf0c996116e7156410a4/codex-rs/utils/cli/src/cloud_options.rs
[^4]: [codex exec --cloud in Scripts](2026-12-10-codex-exec-cloud-flag-what-it-refuses-resume-rules-nonzero-exit-source-reading.md), this knowledge base, 10 December 2026.
[^5]: `codex-rs/exec/src/lib.rs`, waiting-thread error: https://github.com/openai/codex/blob/254fb6369c0ee81c68cdcf0c996116e7156410a4/codex-rs/exec/src/lib.rs
[^6]: `codex-rs/exec/src/remote.rs`: https://github.com/openai/codex/blob/254fb6369c0ee81c68cdcf0c996116e7156410a4/codex-rs/exec/src/remote.rs
