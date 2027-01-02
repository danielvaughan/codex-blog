---
title: "Auto-Resume After a Codex Usage Limit (#21073): What the Source Gives a Wrapper, and the Exit Code It Does Not"
date: 2026-12-29T09:00:00+00:00
last_modified_at: 2027-01-02T10:06:05Z
tags:
  - codex-cli
  - codex-exec
  - usage-limits
  - rate-limits
  - automation
  - overnight
  - goals
  - app-server
  - source-reading
copy_edited: true
rating: 4.0
depth: 5
originality: 4
accuracy: 4
substack: 3
---
# Auto-Resume After a Codex Usage Limit (#21073): What the Source Gives a Wrapper, and the Exit Code It Does Not

The request to make Codex resume by itself when its usage limit resets is open in `openai/codex` as issue #21073, filed on 4 May 2026 and still unanswered by a maintainer in the thread. It had 98 reactions when I checked on 29 December 2026.[^1] The backlog idea behind this article proposed a "polling wrapper that checks exit codes". The source does not support that. `codex exec` has no exit code for a usage limit: every failed turn exits 1. This article sets out what a wrapper can rely on instead, and what it cannot.

## What I read, and what I did not

I read the `main` branch of `openai/codex` at commit `cfbdbdcc4a6308425c91e70d30fca332f1bdd530` (28 December 2026), which is newer than the v0.180.0 stable tag.[^2] I did not run any command, trigger a real limit, or read the official docs site. The shell script near the end is a sketch built from the source reading, and it is untested. I also did not verify the backlog's other claims, that `/status` shows a spend percentage useful for predicting a reset, or that Persistent Mode's Resting state consumes no tokens. Neither appears below as fact.

## What the request asks for

The author describes a task dying at "try again at 6:34 AM" while they sleep, and asks for an opt-in `--auto-resume-on-limit` flag, or an `[usage_limits] auto_resume` setting, that sleeps until the known reset time and re-runs the turn.[^1] They point to `UsageLimitReachedError.resets_at` in `codex-rs/protocol/src/error.rs` as the data already in hand.

Four more issues ask for the same behaviour for different surfaces: #28931 (`/goal` after a five-hour limit), #31386, #34188 and #43605. A commenter listed them on 9 September and suggested consolidating, which is why the signal looks smaller than it is.[^1] The consequence for this article is that no native route exists yet. Commenters have written external tools, which I name below and have not run.

## What the source gives you

```mermaid
flowchart TD
    A[Turn hits usage limit] --> B[UsageLimitReachedError with resets_at]
    B --> C{Surface}
    C -->|codex exec| D[error and turn.failed events, exit 1]
    C -->|TUI goal| E[Goal status UsageLimited]
    C -->|app-server client| F[account/rateLimits/read: resetsAt per window]
    D --> G[Wrapper: parse message, wait, resume]
    E --> H[Manual: /goal resume]
    F --> I[Wrapper: wait for resetsAt, verify, resume]
```

**The error carries a structured reset time, but `exec` prints it as text.** `UsageLimitReachedError` holds `plan_type`, `resets_at` (an optional UTC timestamp), the window length in minutes, a rate-limit snapshot and a reached-type.[^3] Its `Display` implementation turns that into a sentence. For ordinary limits the sentence is "You’ve hit your usage limit." followed by " Try again at 6:34 AM." (same local day) or a full date such as "Dec 30th, 2026 6:34 AM", formatted in the machine's local time zone. When `resets_at` is missing it says " Try again later."[^3]

**Not every limit message contains a reset time or the same wording.** If the limit is for a named non-default limit, the text becomes "You’ve hit your usage limit for NAME. Switch to another model now, or try again at ...". If a workspace is out of credits the message is "Your workspace is out of credits" with no reset time at all, because a refill, not a clock, is what ends it.[^3] A wrapper that waits for a time must treat the credits message as "stop and tell a human", not as "retry later".

**`codex exec` signals failure with exit code 1 and nothing finer.** In `codex-rs/exec/src/lib.rs` the run loop sets an `error_seen` flag when it receives a non-retrying error notification for the primary turn, or a turn that completes as failed or interrupted. At the end, `error_seen` or a truncated output leads to `std::process::exit(1)`.[^4] Every other early exit in the file I searched also uses 1. So exit 1 means "something went wrong", including a usage limit, a bad prompt, a network error and an interrupt. To tell a usage limit apart you must read the output.

**With `--json` the failure is an event with a message string.** The JSONL stream defines an `error` event and a `turn.failed` event, and both carry a `ThreadErrorEvent` whose only field is `message`.[^5] There is no separate field for the reset time, so the only place a `codex exec` wrapper can read it is the message text above. That makes the wrapper depend on wording that OpenAI can change.

**The structured reset time exists on the app-server.** The app-server protocol has an `account/rateLimits/read` request. Its `RateLimitSnapshot` has `primary` and `secondary` windows, each with `usedPercent`, `windowDurationMins` and `resetsAt` (a number), plus `credits`, `planType` and `rateLimitReachedType`.[^6] A client that speaks the app-server protocol can wait for `resetsAt` and check that usage is below the limit before it resumes. I only read the type definitions. I did not start an app-server or read a response.

**In the TUI, a goal that hits the limit stops and waits for you.** The goal status `UsageLimited` shows a footer reading "Goal hit usage limits (/goal resume)".[^7] That matches a commenter's report from 12 July that a durable Goal in the macOS app stayed in `usageLimited` after the reset time passed and continued only after a new user message.[^1] So `/goal` does not solve the overnight case either.

## Resuming a session from a script

`codex exec resume` takes a session ID or thread name, or `--last` for the newest recorded session, and a prompt, which it reads from stdin when you omit it or pass `-`. `--all` turns off filtering by working directory.[^8] Resuming therefore needs a session ID or a `--last` run from the right directory.

One risk follows from the design. A resume sends a new turn. If your wrapper resumes before the quota is back, the new turn fails the same way. A commenter who built a watchdog on the app-server notes that using repeated `codex exec resume` calls as a quota poll "can append duplicate continuation turns", and so reads the quota first and resumes only once.[^1] That is a reason to wait for the reset time before resuming, not to retry in a tight loop.

## A sketch of a wrapper (untested)

This script follows only what the source reading supports. It runs a task, and if the run fails with a usage-limit message that carries a reset time, it waits and resumes once per reset.

```bash
#!/usr/bin/env bash
# UNTESTED SKETCH. Not run against a real usage limit.
# Assumes: GNU date, jq, one session per working directory.
set -u
out=$(mktemp)
codex exec --json "$@" >"$out"; rc=$?

for attempt in 1 2 3; do
  [ "$rc" -eq 0 ] && exit 0
  # Exit 1 is every failure. Read the message to classify.
  msg=$(jq -r 'select(.type=="turn.failed" or .type=="error") | .error.message // .message' "$out" | tail -1)
  case "$msg" in
    *"hit your usage limit"*"Try again at "*) ;;
    *) echo "not a timed usage limit: $msg" >&2; exit "$rc" ;;
  esac
  when=${msg##*"Try again at "}; when=${when%.}
  target=$(date -d "$when" +%s) || exit "$rc"
  now=$(date +%s); [ "$target" -le "$now" ] && target=$((target + 86400))
  sleep $((target - now + 120))          # two minutes after the stated reset
  codex exec resume --last --json "Continue the task you were doing." >"$out"; rc=$?
done
exit "$rc"
```

The limits of this sketch matter more than its length:

- It parses English text that `exec` prints for people, so a wording change breaks it silently into the "not a timed usage limit" branch.
- It does not check that the quota is back. Two minutes of slack is a guess.
- `--last` resumes the newest session in the directory. If another Codex process wrote a session in between, it resumes the wrong one. Use the session ID where you can.
- A resume can fail the same way (a second limit window), hence the three-attempt cap.
- The case statement gives up on the credits message, on "Try again later." and on named-limit messages that read "or try again at", since I did not write handling for them.

## Tools commenters built

Commenters on #21073 describe external tools. I have not run or audited any of them, and you would be giving them access to your Codex sessions, so read the code first.

| Tool (as described in the thread) | Approach, as the author describes it |
|---|---|
| `unsnooze` | Watches the terminal for Codex's limit banners in all their reset formats, then resumes the original session[^1] |
| `codex-auto-resume-watchdog` | Reads quota through `account/rateLimits/read`, waits for `primary.resetsAt`, verifies quota is available, then resumes once[^1] |
| `agentwatch` | Watches `~/.codex` rollout files, classifies the failure, resumes via `codex queue` or `codex exec resume`, and notifies you if it gives up[^1] |
| Codex Auto Resume (Windows) | Desktop-app tool that sends one continuation through `codex queue`[^1] |

The two designs differ in the way that matters here. Screen-scraping tools depend on banner text. The app-server route depends on a typed field, which is the sturdier source.

## What to do today

1. Treat exit code 1 from `codex exec` as "failed, read why". Do not build logic on distinguishing exit codes.
2. If you must stay on `codex exec`, classify by the `--json` error message, expect the wording to change, and stop on the credits message.
3. If you can write an app-server client, read `account/rateLimits/read` and wait for `resetsAt`. It is the structured source, though I have not exercised it.
4. Upvote #21073 rather than a sibling issue, as a commenter asked, so that the demand reads as one request.[^1]

## Open questions

- Whether the TUI or `exec` will get a native resume, and when. Nothing in the issue thread from a maintainer says.
- Whether `resets_at` will ever reach the `exec` JSON events as a field instead of inside prose.
- How the wrapper behaves on a real limit. Someone needs to run it.

## Sources

[^1]: GitHub issue "Feature Request: Auto-resume CLI session when usage limit resets", `openai/codex` #21073, opened 4 May 2026, with 27 comments, read on 29 December 2026 (the request, the 9 September consolidation comment listing #28931, #31386, #34188 and #43605, the 12 July `usageLimited` goal report, and the tool descriptions quoted above): https://github.com/openai/codex/issues/21073
[^2]: Shallow clone of `https://github.com/openai/codex` at `main`, commit `cfbdbdcc4a6308425c91e70d30fca332f1bdd530` (28 December 2026). Nothing was run.
[^3]: `codex-rs/protocol/src/error.rs`, `UsageLimitReachedError`, its `Display` implementation, `retry_suffix`, `retry_suffix_after_or` and `format_retry_timestamp`: https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/protocol/src/error.rs
[^4]: `codex-rs/exec/src/lib.rs`, the `error_seen` handling in the notification loop and the final `std::process::exit(1)`: https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/exec/src/lib.rs
[^5]: `codex-rs/exec/src/exec_events.rs`, `ThreadEvent::Error`, `TurnFailed` and `ThreadErrorEvent`: https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/exec/src/exec_events.rs
[^6]: `codex-rs/app-server-protocol/src/protocol/v2/account.rs`, `RateLimitSnapshot`, `RateLimitWindow` and `RateLimitReachedType`, and `common.rs`, the `account/rateLimits/read` request: https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/app-server-protocol/src/protocol/v2/account.rs
[^7]: `codex-rs/tui/src/bottom_pane/footer.rs`, `GoalStatusIndicator::UsageLimited` ("Goal hit usage limits (/goal resume)"): https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/tui/src/bottom_pane/footer.rs
[^8]: `codex-rs/exec/src/cli.rs`, `ResumeArgs` (session ID or thread name, `--last`, `--all`, prompt from stdin): https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/exec/src/cli.rs
