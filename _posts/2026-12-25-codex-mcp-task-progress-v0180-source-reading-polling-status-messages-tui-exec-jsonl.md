---
title: "Live MCP Task Progress in Codex v0.180.0: A Source Reading (It Is Task Status, Not Percentages)"
date: 2026-12-25T07:30:00+00:00
last_modified_at: 2026-12-25T10:27:01Z
copy_edited: true
tags:
  - codex-cli
  - v0.180.0
  - mcp
  - mcp-tasks
  - exec
  - jsonl
  - app-server
  - source-reading
---

# Live MCP Task Progress in Codex v0.180.0: A Source Reading (It Is Task Status, Not Percentages)

The v0.180.0 release notes say Codex now follows long-running MCP tasks to completion and shows live progress in the TUI and in `codex exec` (see [our release summary](2026-12-23-codex-v0180-stable-exec-effort-auto-approval-review-mcp-task-progress.md)). The notes do not say what "progress" is. Reading the two pull requests behind them gives a narrower, more useful answer than the usual guess of a percentage bar: **Codex shows the status message of an MCP *task*, and only for servers that negotiate the MCP tasks extension.** This article sets out what the code does, with the sources cited.

## Two pull requests, two layers

| Layer | Pull request | Merged | What it adds |
|---|---|---|---|
| Following the task | [#68372](https://github.com/openai/codex/pull/68372), "Support MCP tool calls that return tasks" | 16 Dec 2026 | Polling `tasks/get`, answering input requests via `tasks/update`, cancellation, retries |
| Showing the task | [#68972](https://github.com/openai/codex/pull/68972), "Show live progress for MCP tool calls backed by tasks" | 17 Dec 2026 | The `item/mcpToolCall/progress` notification, the TUI row update, `codex exec` output |

The first PR's description states the motivation: an MCP server can accept a tool call and return a task ID before the result is ready, and Codex "needs to follow that task to completion without blocking other calls or repeating the original tool invocation" ([#68372](https://github.com/openai/codex/pull/68372)).

## When it applies at all

In `codex-rs/rmcp-client/src/tool_task.rs`, the client only offers task support if the server advertises the tasks extension in its capabilities. If it does not, the call takes the ordinary path and returns a complete result ([tool_task.rs](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/rmcp-client/src/tool_task.rs)). So:

- A server that never returns a task gets no progress line. A slow synchronous tool still looks silent, exactly as before.
- A server that returns a task gets progress only as rich as the `statusMessage` it sets on that task.

I did not find any handling of the older `progressToken` percentage notifications in these two PRs' file lists; the feature is built on task status. That contradicts the "percentage, elapsed time, status messages" description in some early write-ups of the release; treat those as unverified.

## How the polling works

```mermaid
sequenceDiagram
    participant C as Codex
    participant S as MCP server
    C->>S: tools/call (tasks capability offered)
    S-->>C: CreateTaskResult (task id)
    Note over C: call slot released
    loop until terminal state
        C->>S: tasks/get
        S-->>C: Working / InputRequired / Completed / Failed / Cancelled
        C->>C: report status message
        opt InputRequired
            C->>S: tasks/update (answers)
        end
    end
    S-->>C: result (Completed)
```

Details from `tool_task.rs`:

- **Poll interval.** The server's `pollIntervalMs` hint wins, including intervals over a minute; a zero hint is clamped to 100 ms so it cannot become a tight loop. With no hint, Codex backs off from 1 s up to a 30 s ceiling, and shortens the wait if the task's TTL is about to expire.
- **No replay.** Transient poll failures are retried within the call deadline, and the PR states that tests verify retries never replay `tools/call` ([#68372](https://github.com/openai/codex/pull/68372)).
- **Cancellation.** Dropping a pending task sends a cancel-task request (`cancel_on_drop`). A `Cancelled` task surfaces as the error "MCP task was cancelled".
- **Input requests.** An `InputRequired` state carries prompts; Codex answers them through the same elicitation machinery as other MCP input and reports "Waiting for input" while it does.

## What the progress message is

The `Progress` helper in the same file reports only on `Working` and `InputRequired`. It uses the task's `statusMessage` if it is non-blank, otherwise the fallback strings **"Working"** or **"Waiting for input"**. It stays quiet when neither the status nor the message has changed, and an empty poll does not erase the last useful message ([tool_task.rs](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/rmcp-client/src/tool_task.rs)).

The practical lesson for server authors: **set a meaningful `statusMessage` on each phase change.** If you do not, users see "Working" and nothing else. There is no elapsed-time or percentage field in what Codex forwards; the notification carries a single `message` string.

## Where it shows up

The app-server protocol documents the wire format. The `item/mcpToolCall/progress` notification carries the latest `message`; clients match its `threadId`, `turnId` and `itemId` to the earlier `item/started`, update that item in place, clear it on `item/completed`, and clear any leftovers on `turn/completed`, because "an interrupted turn can end before an MCP call emits `item/completed`" ([app-server README](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/app-server/README.md)). Per [#68972](https://github.com/openai/codex/pull/68972), updates are coalesced for slow clients so that required events still get through.

**TUI.** The matching tool-call row is updated in place and the progress is cleared on completion or interruption ([#68972](https://github.com/openai/codex/pull/68972)). I did not read the TUI rendering code itself, so I do not describe its exact layout.

**`codex exec` (human output).** In `event_processor_with_human_output.rs`, a progress notification for a known running call is sanitised — terminal control characters, newlines and tabs are replaced with spaces — and, if it differs from the last message, a line of the form `mcp: <server/tool label> <message>` is written to **stderr**. Blank and repeated messages are skipped.

**`codex exec --json`.** In `event_processor_with_jsonl_output.rs`, a changed non-blank message produces an `item.updated` event for the same item ID, with the message in the new optional `progress` field of the MCP tool-call item (documented in `exec_events.rs` as "Latest task status message on `item.updated` events"). The field is omitted when empty. A consumer that only handled `item.started` and `item.completed` will now also see `item.updated` for these calls.

```json
{"type":"item.updated","item":{"id":"item_3","type":"mcp_tool_call",
 "server":"builds","tool":"run_suite","status":"in_progress",
 "progress":"Running integration tests"}}
```

The shape above is illustrative, built from the field names in the source; the exact `type` strings were not checked against a live run.

## What to do with this

1. **Server authors:** support the MCP tasks extension, return a task for slow calls, and write specific status messages. Set `pollIntervalMs` deliberately; Codex honours it.
2. **Pipeline owners:** if you parse `codex exec --json`, tolerate `item.updated` events and the optional `progress` field. Human-mode progress goes to stderr, so capturing stdout alone will not show it.
3. **Do not expect progress from every slow tool.** No task, no progress line.

## Limits of this reading

Based on repository state at commit `f8cc658` (25 December 2026) and the two PR descriptions. I did not run an MCP server against the build, so behaviour such as TUI layout and coalescing under load rests on the PR text and tests described there, not on observation.
