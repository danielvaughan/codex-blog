---
title: "The Cold-Start Tax: Codex Is Draining Your Allowance Before You Type a Word"
date: 2026-12-21T10:00:00+00:00
last_modified_at: 2026-12-26T03:11:36Z
tags:
  - codex-cli
  - billing
  - quota
  - allowance
  - cold-start
  - v0.179.0
  - astra
  - gpt-6
  - community-report
copy_edited: true
---
# The Cold-Start Tax: Codex Is Draining Your Allowance Before You Type a Word

GitHub issue #69340, surfaced in the December 19 morning changelog sweep, describes a billing anomaly that is distinct from every other report in the December 2026 allowance cluster: the Codex Plus 5-hour allowance drains at approximately ten times the expected rate from the moment the application launches, before the user has submitted a single prompt.[^1] This article examines what that claim means, what it does not mean, and how it fits into the wider December billing picture.

**Scope.** This article reads issue #69340 as described in the December 19 changelog sweep and in the summary provided by the December 20 billing cluster article.[^2] I did not read the GitHub issue directly, did not reproduce the behaviour, and cannot confirm the platform, measurement method, or whether the reporter verified the figure across multiple sessions. All claims beyond the reported rate are labelled as inference.

## What "cold start" means here

In the Codex context, a cold start is the interval between launching the application or CLI and submitting the first user prompt. During that window, Codex does work invisibly: it may restore a previous session context, re-establish a connection to the exec server or app server, warm the model endpoint, reload any active plugins, re-read AGENTS.md and workspace configuration, and in some configurations resume paused agents.

None of that is billed work in the sense of responding to a user request. But if any of those operations route through the billing layer — if they consume model calls, context tokens, or agent-hours that count against the 5-hour rolling allowance — the user pays for them before they have asked Codex to do anything.

Issue #69340 asserts that this pre-prompt cost is running at approximately ten times the reporter's expected rate. The claim is a single data point, and the reporter does not describe the measurement method in detail. But if accurate, it means a user opening Codex on a cold session and immediately checking `/status` would see the allowance already measurably lower than when they launched — not from drift or idle background activity, but from the launch sequence itself.

## Why the multiplier matters

A ten-times cold-start rate sounds dramatic but is interpretable. If a typical one-hour session of real work normally moves the allowance counter by, say, one percentage point per productive exchange, then a cold start consuming ten-equivalent-exchanges worth of allowance before the first prompt is equivalent to arriving at a session already ten turns in debt.

Multiply across a day of multiple short sessions — a common developer pattern — and the effect compounds. Five cold starts in a working day, each consuming the equivalent of ten productive turns, would mean fifty "phantom" turns charged before any real work begins. For users on a 5-hour rolling allowance who are already watching their consumption closely (as the December 2026 billing cluster shows many are), a hidden per-session tax of that magnitude would be immediately noticeable.

## How this differs from the other December reports

The December billing cluster covers three distinct failure modes, each reported independently:

| Issue | Failure mode | When it occurs |
|-------|-------------|---------------|
| #69340 | Cold-start drain | At launch, before first prompt |
| #69458 | Usage inflation | During active, comparable work |
| #69464 | Idle drain | While open but no task running |

Issue #69340 is the only one of the three with a numerical multiplier, and it is the only one that is specifically bounded to the launch window. The idle drain in #69464 describes ongoing background consumption after launch. The inflation in #69458 describes a step change in the cost of doing familiar work. The cold-start issue in #69340 describes a one-time hit at the start of each session.

The three failure modes are not mutually exclusive. A session that starts on a heavy cold start (#69340) could also experience idle drain while the user is reading code (#69464), and then find that any prompts they do submit cost more than expected (#69458). All three compounding in a single session would produce a quota pattern that looks like a catastrophic regression even if each individual cause is modest.

## The app-server connection as a candidate cause

Codex connects to an app-server process at startup — a persistent daemon that maintains the workspace context, the agent state machine, and the connection to the OpenAI API. Earlier issues (#69071 and #69073) describe cold-start stalls attributed to app-server initialisation delays, specifically in cases where the app-server had to re-establish a cold connection to the backend.[^3]

If app-server reconnection sends authentication, context-restore, or model-warm-up requests that are metered against the user's allowance, then a slow or expensive reconnect at cold start would appear as an allowance drain before any user-visible activity. This is an inference from the app-server architecture described in those earlier issues and in various community reverse-engineering threads; it is not stated in #69340.

The parallel with the node_repl TCP socket leak (#69337, also from December 19) is worth noting.[^4] That issue describes a runaway socket accumulation that caused a 127 GB memory allocation on a 16 GB Intel Mac. If a similar runaway initialisation is triggering excess model or billing calls at cold start, the two issues might share a common root in the app-server connection lifecycle introduced or changed in v0.179.0.

## What v0.179.0 changed at startup

v0.179.0 stable shipped on 17 December 2026.[^5] Its release notes cover user-facing features: sidebar toggle, vim copy motions (yank-to-clipboard via `yy` and `Y`), separate approval flow for unsandboxed retries, and cloud workspace pins. None of those changes are startup-sequence features.

However, the changelog does not fully enumerate internal infrastructure changes. The separate approval flow for unsandboxed retries requires the approval state machine to be initialised before the first prompt, which is a new requirement not present in v0.178.x. Cloud workspace pins require the workspace state to be fetched and validated at session start. Either of these could plausibly add steps to the cold-start sequence that did not exist in v0.178.0 — and if those steps consume billable operations, the cold-start tax could be a direct consequence.

This is structural inference from the feature list, not a reported cause. The reporter in #69340 does not name v0.179.0 or any specific feature as the trigger.

## Practical implications

**Check your allowance immediately after launch.** Run `/status` within seconds of opening Codex, before submitting any prompt. Record the allowance figure. Wait sixty seconds without submitting anything, then run `/status` again. If the figure has dropped, that is the cold-start or idle-drain cluster in action. The gap between the first and second readings gives you a rough estimate of the per-session startup cost.

**Prefer longer sessions over many short ones.** If a cold start carries a fixed upfront cost regardless of session length, the per-hour effective cost of a one-hour session is lower than the equivalent in four fifteen-minute sessions. Until the cold-start issue is resolved, consolidating work into fewer, longer sessions reduces the number of times the tax is paid.

**Use `--no-daemon` or equivalent if available.** Some Codex configurations allow starting without a persistent daemon — the daemon handles context restore and agent state, so skipping it reduces the startup work at the cost of losing session continuity. This is not a documented flag in v0.179.0's public notes, but community reports from the November–December period mention it as a workaround in some enterprise configurations. Check your AGENTS.md or CLI help for daemon-related flags.

**File a corroborating report if you can reproduce it.** The cold-start multiplier in #69340 is a single data point. OpenAI is more likely to prioritise a fix when multiple independent measurements confirm the same behaviour. If you can reproduce the drain — by watching the allowance counter across the launch window on multiple sessions — filing a report with your platform, session length, and measured delta adds weight to the existing report.

## Relationship to the broader billing cluster

Issue #69340 is one of at least seven distinct reports in the December 2026 allowance cluster. The cluster spans idle drain, usage inflation, and now cold-start drain — all pointing at the same conclusion: the v0.179.0 release cycle, combined with GPT-6.3 Astra as the default model, has introduced one or more billing regressions that make the 5-hour rolling allowance measurably harder to predict and to preserve.

A focused article on the entire December cluster is at: *"December 19 Was the Day Codex Plus Allowances Started Draining Faster"*.[^2]

---

[^1]: GitHub issue #69340 (December 19 2026): cold-start billing anomaly, allowance drains at approximately ten times expected rate before first user prompt. Surfaced in the December 19 ~09:30 UTC changelog sweep; not read directly.
[^2]: "December 19 Was the Day Codex Plus Allowances Started Draining Faster" (2026-12-20), `articles/2026-12-20-dec-19-codex-plus-allowance-drain-inflection-v0-179-0-billing-cluster.md`.
[^3]: GitHub issues #69071 and #69073: app-server cold-start stalls described in earlier December 2026 sweep; not read directly.
[^4]: GitHub issue #69337 (December 19 2026): node_repl TCP socket leak causing 127 GB memory allocation on 16 GB Intel Mac. Surfaced in December 19 changelog sweep; not read directly.
[^5]: Codex v0.179.0 stable release, 17 December 2026 22:51 UTC. See `articles/2026-12-18-codex-v0179-stable-sidebar-toggle-vim-copy-sandbox-retry-approval-cloud-pins.md`.
