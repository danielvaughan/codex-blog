---
title: "207 Identical Tool Calls, 36 Million Tokens, 15 Minutes: The Infinite Loop That Emptied a Plus Account (#71536)"
date: 2026-12-30T10:30:00+00:00
last_modified_at: 2027-01-02T10:06:05Z
tags:
  - codex-cli
  - quota
  - tool-calls
  - usage-exhaustion
  - bug
  - app
  - windows-os
  - v0.180.0
copy_edited: true
rating: 4.0
depth: 4
originality: 3
accuracy: 4
substack: 4
---
# 207 Identical Tool Calls, 36 Million Tokens, 15 Minutes: The Infinite Loop That Emptied a Plus Account (#71536)

A Codex Desktop user on Windows filed issue #71536 on 29 December 2026 with a detailed account of an agent that executed the same tool call 207 times in 15 minutes, consumed roughly 40 million tokens, and depleted their entire five-hour usage allowance before the session's intended task was complete. This is the third distinct quota-burn mechanism documented in the final week of 2026, alongside the daemon struct loop (#71677) and the abnormal Sol Medium deductions (#71731).

**Scope.** This article is based on the issue body filed by the original reporter. No independent reproduction has been confirmed, and OpenAI has not publicly acknowledged the root cause or committed to a fix.

---

## What happened

The reporter was running Codex Desktop on Windows under ChatGPT Plus, using the GPT-6.3 Astra model, when they resumed a long-running session. The agent entered a loop in which it repeatedly evaluated the same expression:

```text
text(load('cmd'))
```

That call returned the same function definition on every iteration, rather than the terminal command the agent intended to execute. The loop ran from 12:09 to 12:25 UTC+4 — fifteen minutes — and completed approximately 207 iterations before the session was terminated by a `usage_limit_exceeded` error.

The token count the reporter recorded: **36.85 million tokens from the loop alone**, with total session consumption at roughly 40 million. For reference, a GPT-6.3 Astra session on a Plus plan typically involves tens of thousands of tokens for ordinary coding tasks. 36 million tokens in fifteen minutes implies the agent was generating and processing large context on each loop iteration — not simply re-issuing a lightweight no-op.

The session ID provided was `01a172db-bf50-72a0-a9bf-7d41e0039b4f`.

---

## The failure mode

Tool-call loops of this type arise from a specific failure in the feedback cycle between agent and tool executor:

1. The agent issues a tool call.
2. The tool executor returns a result — but the result is the **tool's own definition** rather than the output of running the tool.
3. The agent interprets the returned definition as an incomplete response and re-issues the same call.
4. This repeats until the context window fills, quota exhausts, or an external limit fires.

The reporter's description — "the same function definition being returned repeatedly rather than the intended terminal command" — matches step 2 precisely. The tool executor appears to have entered a state where it could not dispatch the call to the actual shell, returned a reflection of the function signature, and the agent did not detect the pathological feedback.

This is distinct from the daemon struct loop in #71677, which arose from the CLI daemon creating `temporary-structured` threads in a background scheduling loop. #71536 is a **foreground agent loop**: the user was actively in session when the agent began cycling.

---

## Why this connects to the broader quota-burn cluster

Three separate quota-burn mechanisms have been reported in December 2026:

| Issue | Mechanism | Quota consumed | Model | Platform |
|---|---|---|---|---|
| #71536 | Infinite tool-call loop (foreground agent) | 100% (5-hour) in 15 min | GPT-6.3 Astra | Windows Desktop |
| #71677 | Daemon struct loop (background scheduler) | Full allowance before task end | GPT-6.3 Astra | macOS CLI |
| #71731 | Abnormal per-prompt deduction | 10–40% per single task | GPT-6.2 Sol Medium | macOS CLI |

The token counts make #71536 the most extreme: 36 million tokens in 15 minutes is roughly 40,000 tokens per second sustained. This is not an edge-case overage — it suggests something is fundamentally broken in the tool-execution feedback path for this session type.

There is also a broader community parallel: the OpenAI Developer Forum thread ["Codex Infinite 'Context Automatically Compacted' Loop Consumed Over 50% of My Usage"](https://community.openai.com/t/codex-infinite-context-automatically-compacted-loop-consumed-over-50-of-my-usage/1387585) describes a compaction-triggered variant of the same failure class — the agent loops on compaction events rather than tool-call responses, but the quota consequence is identical.

---

## What was requested

The reporter asked for:

1. **Detection of repeated identical tool calls with identical results** — if the same call returns the same response three or more times, the agent should detect the cycle and halt.
2. **User notification before allowance is exhausted** — a configurable warning threshold, or an automatic pause when usage acceleration exceeds a baseline rate.
3. **Compensation** for confirmed agent malfunctions that drain paid quota.

The first request is technically straightforward: the app-server already has access to the tool-call history within a session. A hash comparison between consecutive (call, result) pairs would be sufficient to detect this loop class with minimal overhead. The second request (rate-of-consumption warning) is a UX change requiring a background usage monitor in the Desktop app.

As of the time of writing, there is no open pull request addressing either point, and no OpenAI team response is visible on the issue.

---

## What to watch

- **alpha.35** — The 40-hour gap since alpha.34 (as of 10:30 UTC, Dec 30) is the longest in the Dec stabilisation sprint. If alpha.35 includes loop-detection logic, it would address both #71536 and #71677 in a single patch.
- **Issue clustering** — #71536 carries labels `bug, app, tool-calls, rate-limits, model-behavior, windows-os`. The `tool-calls` label is relatively rare in the issue tracker; a search for other issues carrying it may surface prior reports that were not connected to the quota-burn cluster.
- **Jules shutdown (Dec 31)** — Jules, Google's autonomous coding agent, is scheduled to shut down tomorrow. Its retirement removes one context in which tool-call loops were previously documented; it is unclear whether the Desktop agent shares any loop-mitigation code with Jules.

---

*Source: [openai/codex issue #71536](https://github.com/openai/codex/issues/71536), filed 29 December 2026. Stable: v0.180.0. Latest pre-release: rust-v0.181.0-alpha.34 (Dec 28, 17:39 UTC).*
