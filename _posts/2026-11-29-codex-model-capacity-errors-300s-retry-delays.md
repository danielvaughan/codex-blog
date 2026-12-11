---
title: "HTTP 200, Then Nothing: Codex's Model-Capacity Errors and the 300-Second Retry Wall"
date: 2026-11-29T21:00:00+00:00
last_modified_at: 2026-12-11T01:06:03Z
tags:
  - codex-cli
  - bug
  - performance
  - reliability
  - rate-limits
  - capacity
  - debugging
  - developer-experience
nav_order: 2140
copy_edited: true
rating: 3.8
depth: 3
originality: 4
accuracy: 5
substack: 3
---

# HTTP 200, Then Nothing: Codex's Model-Capacity Errors and the 300-Second Retry Wall

Since approximately 24 November 2026, a cluster of five GitHub reports documents a consistent failure mode in Codex Desktop and CLI 0.172.0: requests receive an HTTP 200 response, then the stream closes before any completion with the message "Selected model is at capacity. Please try a different model." The client then waits a server-directed 300–360 seconds before the next automatic retry.

The errors are not confined to users who have exhausted their quota. At least two reports describe the failure occurring immediately after a weekly usage reset, with `/status` confirming 100 per cent of the allowance remaining. The pattern affects multiple subscription tiers (ChatGPT Pro, Pro 200, Plus), multiple models (gpt-6.2-sol, gpt-6.2-astra, gpt-6-luna), and multiple platforms (macOS, Windows, Windows VPS). This article documents what the five reports show, why the behaviour is alarming, and what you can do while waiting for a fix.

---

## Background: What "Selected model is at capacity" should mean

The error originates from a server-side capacity check that fires after a successful HTTP connection. The model the client requested is under enough load that the backend declines to begin inference. Under normal conditions, this is a brief, transient state: a quick retry against a different backend replica resolves it in seconds.

What is atypical in the November 2026 cluster is not the error itself but three compounding characteristics.

**First**, the server is directing the client to wait 300–360 seconds before retrying, far longer than the near-instant back-off that capacity errors normally carry. Issue #64618 (Windows, Codex Desktop) records server-directed delays of 329–359 seconds across multiple consecutive requests. Issue #64632 (Windows VPS, Codex CLI 0.172.0) captures timestamps showing consecutive retry waits of 358.9 and 362.9 seconds.[^1]

**Second**, the errors are persistent across a full day's work, not isolated to a brief traffic spike. Issue #64598 documents six days of data: from 24 November 2026 to 29 November, the reporter received 309 requests, of which only 143 succeeded — a 46.3 per cent success rate. The immediately preceding period (20–22 November) on the same account, same build, same model, and same network recorded 100 per cent success.[^2]

**Third**, the errors occur even when the client's own usage quota shows no constraint. Issue #64609 describes a Pro 200 subscriber who reset their weekly usage on 29 November, confirmed 100 per cent remaining via `/status`, sent a minimal prompt ("hi") against gpt-6.2-sol, and immediately received a server-side error ("You've hit your usage limit") — a distinct message from the "Selected model is at capacity" errors in the other reports, but confirming the same pattern: server-side quota enforcement misfires when the client's displayed quota shows no constraint.[^3]

---

## The five reports

### #64549 — Rate-limits regression, capacity errors despite 59% quota remaining (filed ~12:00 UTC, 29 November)

The first entry in the current wave. A user with 59 per cent of weekly allowance remaining began receiving capacity errors, suggesting the server-side constraint is not quota-bound. This was the initial watch item from the Pass 4 triage.

### #64598 — 46% success rate over six days on gpt-6.2-sol (filed 14:46 UTC, 29 November)

The most detailed report. HTTP 200 is received; the stream closes; "Selected model is at capacity" appears; the client waits ~300 seconds. Affects the same account, build, model, and network that ran at 100 per cent success from 20–22 November. The degradation onset correlates with the 24 November date range, though no specific release change is confirmed as the root cause.[^4]

### #64609 — Rate-limited immediately after a Pro 200 reset (filed 15:57 UTC, 29 November)

Demonstrates that quota availability does not prevent server-side errors. Pro 200 subscriber, usage reset confirmed at 100 per cent, error returned on a minimal "hi" prompt. The error message was "You've hit your usage limit" (a quota-enforcement error rather than "Selected model is at capacity"), but the underlying pattern is identical: the server rejects requests while the client's own `/status` shows no constraint. Subscription tier and displayed quota state are therefore independent variables from the server-side gate.[^5]

### #64618 — Windows Codex Desktop, 329–359s delays with server-directed retry on Plus quota (filed 16:36 UTC, 29 November)

Confirms the same pattern on Windows Codex Desktop 26.1120.50957, using native HTTP/SSE rather than the CLI. The reporter explicitly reproduced over raw HTTP/SSE to rule out WebSocket or proxy artefacts. Models affected: gpt-6.2-sol (High reasoning) and gpt-6-luna (Low and Medium reasoning).[^6]

### #64632 — Persistent errors on Windows VPS, Codex CLI 0.172.0 (filed 18:56 UTC, 29 November)

CLI variant on a Windows VPS (PowerShell). `codex doctor` timestamps show consecutive wait instructions of 358.9 and 362.9 seconds. Affects Pro, Team, and VPS-hosted configurations. Models: gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna.[^7]

---

## Why the 300-second delay matters for agentic workflows

In interactive use, a five-minute wait is inconvenient. In an agentic workflow — where Codex is running autonomously as part of a CI pipeline, an orchestrated multi-agent session, or a background task — a 300-second pause is a session-breaker.

**Pipeline timeouts.** Most CI orchestrators have step-level timeouts well under five minutes. A single capacity error can abort a pipeline that was otherwise healthy. Because the error arrives *after* HTTP 200 (not as a 429 or 503 that the pipeline might trap and retry), the failure may not be catchable at the HTTP layer.

**Token budget burn.** Even if the orchestrator does wait, the 300-second idle period consumes wallclock time against any per-session timeout, and the agent's context window may accumulate stale state from the interrupted turn.

**Multi-agent coordination.** A parent agent waiting for a subagent that is blocked on a 300-second retry may time out the handoff, leave shared state in an inconsistent position, or trigger cascading retries across the mesh.

**False quiet.** Because the stream closes normally (after HTTP 200, not via a network error), monitoring tools that watch for connection drops may not alert. The agent appears to be running; it is actually idle.

---

## What the reporter evidence rules out

The collective evidence eliminates several obvious explanations.

- **User quota exhaustion** — #64609 rules this out directly (100% remaining, immediate failure).
- **Platform-specific networking** — reports span macOS iTerm2, Windows native Desktop, and Windows VPS PowerShell.
- **Model-specific capacity** — gpt-6.2-sol, gpt-6.2-astra, and gpt-6-luna are all affected.
- **Subscription tier** — Pro, Pro 200, Plus, and Team are all represented.
- **A single client build** — the CLI variant (0.172.0) and the Desktop variant (0.171.0-alpha.13.2 embedded in 26.1120.50957) are both affected.

What is not yet determined: whether the 24 November onset date identifies a specific infrastructure or model deployment change, and whether the 300-second server-directed wait is an intentional back-off policy that has become too aggressive or a misconfiguration.

---

## Workarounds

No confirmed workaround eliminates the error entirely. The following reduce friction.

**Switch model.** The error message suggests trying a different model. Switching from gpt-6.2-sol to gpt-6-luna (or vice versa) may hit a less-loaded replica. This is not reliable — #64632 shows all three affected models failing consecutively — but anecdotally some users find one model succeeds while another fails.

**Retry manually with a delay shorter than 300 seconds.** The server-directed retry delay is an instruction to the client, not a hard cooldown on the server side. Some reporters find that sending a fresh request 30–60 seconds after the error (rather than waiting for the automatic 300-second retry) succeeds.

**Use `--no-daemon` in CLI.** The daemon caches a backend connection. If the connection was established against a replica that is now under capacity pressure, `--no-daemon` forces a fresh connection and may route to a less-loaded backend.

**Check OpenAI status page.** A platform-wide capacity event will appear at [status.openai.com](https://status.openai.com). If the event is listed, the five-minute wait is unavoidable until the event resolves.

**Log retry timestamps.** If you are running agentic workloads, add instrumentation that captures the exact timestamp of each HTTP 200 that closes without a stream. This gives you data to file a detailed report and helps track whether the problem clusters around particular times of day or days of the week.

---

## What to watch for

The key signal to watch is whether OpenAI acknowledges the November onset date and identifies a backend change that correlates with the degradation. The parallel between the pre-24 November clean period and the post-24 November degraded period in #64598 is the strongest evidence of a specific event triggering the change.

A fix would most likely take one of three forms: a server-side capacity increase, a reduction in the server-directed retry wait time (from 300+ seconds to something short enough for agentic use), or a client-side change that falls back to an alternative model automatically rather than waiting.

Watch the [openai/codex GitHub issues](https://github.com/openai/codex/issues) for an OpenAI team comment on any of #64549, #64598, #64609, #64618, or #64632, and for a v0.174.0 stable or Desktop update that addresses backend routing or retry policy.

---

[^1]: #64618 (Codex Desktop, Windows) and #64632 (Codex CLI 0.172.0, Windows VPS), both filed 29 November 2026.
[^2]: #64598, filed 14:46 UTC 29 November 2026. Reporter used `codex doctor` timestamp logging to construct the success-rate timeline.
[^3]: #64609, filed 15:57 UTC 29 November 2026.
[^4]: #64598. No specific Codex release maps cleanly to 24 November 2026; the latest alpha at that time was rust-v0.174.0-alpha.9 (filed 27 November), and the stable remained 0.172.0.
[^5]: #64609. The `/status` command in Codex CLI 0.172.0 reflects quota data from the OpenAI API; the reporter confirmed it showed 100% remaining before the failing request.
[^6]: #64618. The reporter used raw HTTP/SSE to bypass the Desktop client wrapper, confirming the error originates server-side.
[^7]: #64632. The `codex doctor` timestamps are wall-clock times logged by the CLI retry handler, confirming the server-directed wait values.
