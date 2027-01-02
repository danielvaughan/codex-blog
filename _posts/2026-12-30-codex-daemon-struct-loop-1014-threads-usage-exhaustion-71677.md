---
title: "1,014 Threads in 70 Minutes: The Daemon Struct Loop That Drained a Plus Account (#71677)"
date: 2026-12-30T05:00:00+00:00
last_modified_at: 2027-01-02T07:09:33Z
tags:
  - codex-cli
  - quota
  - daemon
  - usage-exhaustion
  - bug
  - performance
  - v0.181.0
  - v0.180.0
copy_edited: true
rating: 3.8
depth: 4
originality: 3
accuracy: 4
substack: 4
---
# 1,014 Threads in 70 Minutes: The Daemon Struct Loop That Drained a Plus Account (#71677)

A Plus subscriber filed issue #71677 at 02:52 UTC on 30 December 2026. The report is unusually precise: rather than a vague complaint about quota disappearing, it includes a read-only SQLite diagnostic query and a concrete result set. Between 19:42 and 20:53 UTC on 29 December 2026, the Codex daemon created 1,014 `temporary-structured` threads in 70 minutes and 33 seconds — one every four seconds, sustained, while the CLI was running in VS Code on macOS. The five-hour usage allowance was gone before the session ended.

**Scope.** This article is drawn entirely from the issue body filed by user `gjuca`. No reproduction has been confirmed by OpenAI, and no official root-cause or fix has been stated. All figures are from the reporter's local diagnostics.

## What the logs showed

The reporter queried `~/.codex/logs_2.sqlite` directly:

```sql
SELECT
    COUNT(*) AS events,
    COUNT(DISTINCT thread_id) AS threads,
    COUNT(DISTINCT process_uuid) AS processes,
    datetime(MIN(ts),'unixepoch') AS start_utc,
    datetime(MAX(ts),'unixepoch') AS end_utc
FROM logs
WHERE feedback_log_body LIKE '%temporary-structured-%'
AND feedback_log_body LIKE '%thread/start%'
AND ts >= strftime('%s','2026-12-29 19:40:00')
AND ts < strftime('%s','2026-12-29 21:00:00');
```

Result:

```text
events  threads  processes  start_utc            end_utc
------  -------  ---------  -------------------  -------------------
1014    1014     1          2026-12-29 19:42:51  2026-12-29 20:53:24
```

A single process. One distinct thread per event. 1,014 `thread/start` entries for the `temporary-structured` label over 70 minutes and 33 seconds — an average of one new thread every four seconds for the entire period.

Of the 1,014 threads, 115 had recorded token usage. The remaining 899 had no token record but showed usage-limit indicators. The reporter observed explicit `usage_limit_exceeded` errors appearing in multiple distinct threads — and new requests continuing two to three seconds later regardless.

CPU hit 158.5% and fan noise was audible.

## What triggered it

The session began with a minor UI modification request — not a large refactor or a compute-heavy task. The model was GPT-6.3 Astra at Medium reasoning effort. The CLI version was 0.162.1 (the CLI binary), running against app-server 0.180.0.

The only observable symptom before the quota was gone was terminal flickering approximately every two seconds.

## The workaround

Closing the affected Codex processes stopped the CPU spike and fan noise. Restarting with `codex --no-daemon` (bypassing the persistent daemon) worked without triggering the loop. The reporter notes this workaround was not validated with a controlled reproduction.

## The five questions the reporter raised

1. What is the origin and purpose of `temporary-structured` requests, and when are they legitimate?
2. Why did the daemon create a new thread after each auxiliary operation completed successfully?
3. Why did new requests continue after `usage_limit_exceeded` errors, rather than backing off?
4. Were the 1,014 thread creations billed against the user's shared usage allowance?
5. Does the daemon have a safeguard against uncontrolled auxiliary-thread proliferation, and if so, why did it not trigger?

None of these questions has been answered publicly as of this writing.

## Connection to #71536

This issue arrived 18 hours after #71536, which described a different mechanism — an infinite tool-call loop on Codex Desktop for Windows — that also consumed 100% of a Plus user's five-hour allowance, in that case in 15 minutes. The two failure modes are distinct:

| | #71536 | #71677 |
|---|---|---|
| Platform | Windows Desktop | macOS CLI (VS Code) |
| Loop type | Repeated identical tool calls | `temporary-structured` daemon thread creation |
| Duration to full drain | ~15 minutes | ~70 minutes |
| CPU symptom | Not reported | 158.5% |
| Workaround | Not confirmed | `--no-daemon` |
| Issues on `usage_limit_exceeded` | Continued until quota gone | Continued 2–3 s after each error |

Both share the same failure contract: the usage-limit signal did not stop the runaway process.

## Context: the quota-burn cluster

Quota exhaustion has been the dominant theme of Codex issue reports since the Sol transition on 23 December 2026. The cluster now includes cold-start billing, mode-switching burn, subagent cache misses, and — with #71536 and #71677 — two variants of uncontrolled looping. The holiday engineering freeze (Day 14 as of 30 December) means no patch is expected before the new year.

The diagnostic query in #71677 is worth bookmarking. If your terminal is flickering every two seconds and your quota is dropping faster than expected, it may tell you whether the same loop is in play.
