---
title: "App-Server Cold Start: When Your AI Dev Tool Stalls at Hello"
date: 2026-12-21T14:30:00+00:00
last_modified_at: 2026-12-25T07:11:23Z
tags:
  - codex-cli
  - app-server
  - cold-start
  - performance
  - reliability
  - memory-pressure
  - worker-leak
  - v0.179.0
  - community-report
copy_edited: true
---
# App-Server Cold Start: When Your AI Dev Tool Stalls at Hello

Two GitHub issues filed five minutes apart on the morning of December 18 2026 describe a failure in the same Codex subsystem from two different angles.[^1] Issue #69071 reports that the app-server `initialize` handler blocks on a state database `quick_check` call; a step that is budgeted 100 milliseconds overruns to minutes when the server is under memory pressure. Issue #69073 reports that an idle Linux app-server accumulates 115 runnable workers during repeated model refresh timeout storms, without releasing them. The two issues together outline a cold-start reliability problem that is distinct from the billing drain cluster reported in the same week but that intersects with it in ways that matter for understanding the December 2026 regression period.

**Scope.** This article is based on the issue summaries as captured in the December 18 changelog sweep and the December 21 weekly KB update. I did not read issues #69071 or #69073 directly, did not reproduce the described behaviour, and cannot confirm platform details, reproduction steps, or root causes beyond what is described in the sweep notes. All mechanistic claims are labelled as inference where the basis is interpretive rather than directly stated.

## What the app-server does at startup

The Codex app-server is the persistent daemon that sits between the TUI or desktop frontend and the OpenAI API. It maintains workspace context, manages the agent state machine, handles the tool call dispatch loop, and keeps the connection to the backend alive between turns. When a Codex session starts — either from a fresh launch or from resuming a paused session — the app-server must initialise before the first user prompt can be processed.

Initialisation involves at minimum: establishing or verifying the backend connection, loading or restoring the workspace state from a local database, registering any active MCP servers, and confirming that the model endpoint is reachable. The state database check is part of this sequence. The description in #69071 identifies it as a `quick_check` call — a lightweight integrity verification that is expected to complete in well under 100 milliseconds under normal conditions.

The word "quick" in `quick_check` describes the intended behaviour, not the observed one. Under memory pressure — the issue does not define the pressure threshold, but the implication is that the host machine is running low on available RAM at the time of launch — the check stretches from its 100-millisecond budget to multiple minutes.[^2]

## Why minutes matter

A 100-millisecond initialisation delay is invisible. A two-to-three minute delay is not. It is long enough for a user to assume the application has frozen. It is long enough for timeout mechanisms elsewhere in the stack to fire, potentially causing a cascade of secondary failures. And it occurs before the user has submitted any work, which makes it categorically different from a slowdown that appears mid-session.

The practical consequences depend on the user's workflow. For a developer who opens Codex as one of several tools at the start of a working day, a two-minute stall is an inconvenience. For a CI/CD pipeline that invokes Codex via `codex exec` and expects a prompt response within a defined timeout window, a two-minute initialisation delay is a failure that breaks the pipeline. For an enterprise deployment that runs Codex on shared infrastructure where memory pressure is routine, the stall could be near-deterministic rather than intermittent.

The 100ms-to-minutes jump also suggests the stall is not a linear degradation. A quick check that overruns by a fixed multiplier under pressure would still produce a few seconds of delay, not minutes. The minutes-scale overrun points to a qualitative change in behaviour — a lock contention, a retry loop, or a waiting condition that does not resolve until some external state changes — rather than simply a slow operation.

## The idle worker accumulation in #69073

Issue #69073 describes the other face of the same subsystem. On an idle Linux app-server — meaning the server is running but no session is active — repeated model refresh timeout storms cause runnable worker goroutines to accumulate. The report cites 115 runnable workers as the observed count.[^3]

A model refresh timeout storm occurs when the app-server repeatedly attempts to verify that a model endpoint is reachable, fails due to a timeout, and schedules a retry. If the retry scheduling creates a new worker goroutine each time without retiring the previous one — because the previous one is waiting on the timeout rather than exiting — the runnable worker count grows with each timeout cycle.

115 runnable goroutines on an idle server is not catastrophic in isolation. But it is symptomatic: each goroutine holds memory, and a server that grows its worker count monotonically during idle periods will eventually exhaust the available memory on a constrained host. At that point, the host is under memory pressure — the precise condition in which #69071 reports that the `quick_check` stall occurs. The two issues are, in this interpretation, a feedback loop: worker accumulation drives memory pressure; memory pressure causes the cold-start stall; the stall blocks all subsequent requests until the check resolves.

## The connection to the socket leak in #69337

A third issue from the same December 19 sweep, #69337, describes a separate but related symptom: opening the built-in browser during a session causes the node_repl TCP socket count to jump from 23 to 402, after which connections stall and the session degrades.[^4]

The sweep notes explicitly link this to the app-server performance cluster from #69071 and #69073. The connection is interpretive — the sweep notes do not identify a shared code path — but the pattern is consistent. All three issues describe a resource that grows without bound in response to an operation that is expected to be bounded: the state check in #69071, the model refresh retry in #69073, and the browser-triggered socket allocation in #69337. In each case, the resource count reaches a level where normal operation becomes impossible.

Whether these three issues share a common root or are independent manifestations of a broader resource-lifecycle discipline problem in the app-server and node_repl layers is not stated in the available material.

## The timing relative to v0.180.0 alpha releases

The December 18 changelog sweep notes that two v0.180.0 alpha releases shipped at 04:07 and 04:19 UTC on December 18 — roughly three hours before issues #69071 and #69073 were filed (at 07:50 and 07:55 UTC respectively).[^5]

The sweep notes flag this as a possible relationship but do not assert causation. The rapid-fire alpha releases may have been addressing TUI input or app-server startup issues independently of what #69071 and #69073 describe. Or the issues may have been filed by users who had not yet updated to the alpha releases. Or the alpha releases may have introduced a regression that manifested in the reports filed shortly after.

The December 21 weekly KB update does not resolve this question. It records the issues as open and notes that an alpha.6 release was anticipated on the same day, with possible remediation of the same cluster.

## Practical implications

**Check memory availability before launching Codex on constrained hosts.** If the host is running low on available RAM — particularly after a heavy previous session, after background processes have accumulated, or in a containerised environment with a memory limit — the `quick_check` stall is more likely to occur. Restarting the app-server daemon, freeing cached memory, or increasing the container's memory limit reduces the probability of a minutes-scale cold-start stall.

**Restart the app-server daemon if Codex hangs at launch.** If the application stalls and no prompt appears after thirty seconds, the app-server `quick_check` may be blocking. Killing and restarting the daemon process — rather than force-quitting the entire application and relaunching — may allow the check to complete on a fresh attempt before memory pressure returns to its previous level.

**Avoid leaving the app-server idle for long periods on Linux.** The worker accumulation described in #69073 is specific to Linux and to the idle case. Stopping the daemon when it is not in use, rather than leaving it running overnight or between sessions, avoids the accumulation pattern. This trades off against cold-start time — a fresh daemon start is slower than resuming an already-warm server — but avoids the runaway worker count on constrained systems.

**Use `codex exec --json` to audit tool call counts.** If the stall described in #69071 is contributing to billing anomalies — as the intersection with the allowance drain cluster suggests it might — `codex exec --json` now reports tool calls and subagent activity previously omitted in v0.178.0+.[^6] Reviewing the tool call log for unexpected activity during the initialisation window can identify whether the stall is producing billable operations or simply blocking.

**Monitor for a v0.179.1 patch or v0.180.0 stable.** The December 21 weekly KB update lists v0.179.1 and v0.180.0 stable as P1 watch items for the following week. The per-turn token budget fix (#69042) and the daemon 409 reconnect fix (#69541) are both in the v0.180.0 alpha stream and address related app-server reliability issues. A stable release containing these fixes is likely to also address the cold-start stall cluster, though #69071 and #69073 are not listed among the confirmed fixed issues.

## Relationship to the December billing cluster

The December 2026 billing regression cluster — comprising cold-start drain (#69340), usage inflation (#69458), and idle drain (#69464) — was filed in the same period as the app-server performance issues. The overlap is not coincidental.

If the app-server `initialize` stall in #69071 produces billable operations during its overrun period — if the blocked `quick_check` triggers repeated authentication or context-restore requests against the billing layer — then the cold-start billing anomaly and the cold-start performance stall may be the same event viewed from two different perspectives: one from the allowance counter, one from the latency clock. This is structural inference, not a confirmed relationship. But the possibility that a single fix to the `quick_check` path could simultaneously address both the minutes-scale launch stall and a portion of the billing anomaly is worth monitoring as the v0.180.0 alpha cycle matures.

---

[^1]: GitHub issues #69071 and #69073 (December 18 2026): app-server cold-start stall and idle worker accumulation. Surfaced in the December 18 changelog sweep; not read directly.
[^2]: Issue #69071 description: app-server `initialize` blocks on state DB `quick_check`; 100ms budget overruns to minutes under memory pressure. Summarised in `notes/changelog-watch.md`.
[^3]: Issue #69073 description: idle Linux app-server accumulates 115 runnable workers during repeated model refresh timeout storms. Summarised in `notes/changelog-watch.md`.
[^4]: GitHub issue #69337 (December 19 2026): browser activity causes node_repl TCP socket count to jump from 23 to 402; connections stall. Surfaced in the December 19 changelog sweep; not read directly. Linked to the app-server performance cluster in `notes/changelog-watch.md`.
[^5]: v0.180.0-alpha.5 releases at 04:07 and 04:19 UTC, December 18 2026. Noted in `notes/changelog-watch.md`.
[^6]: Codex v0.178.0 (December 15 2026): `codex exec --json` now reports tool calls, hook prompts, and subagent activity previously omitted. See `notes/2026-12-21-weekly-kb-update.md` section 2.
