---
title: "Reading the codex exec --json Stream: What the Phase Field and the Spawn Events Actually Contain"
date: 2026-12-12T09:00:00+00:00
last_modified_at: 2026-12-12T09:05:30Z
tags:
  - codex-cli
  - codex-exec
  - json
  - ci-cd
  - subagents
  - automation
  - source-reading
copy_edited: true
---

The backlog idea for this article described "message phases" as markers for whether the agent is reasoning, using a tool, or writing output, and promised a GitHub Actions parser, a cost model from subagent events, and an OpenTelemetry comparison. The source says something narrower. `phase` is an optional field on one kind of item, it classifies assistant text rather than the agent's activity, and the spawn events are a single started/completed pair per child agent.[^1][^2] I read `openai/codex` at commit `cc02805fc5` on `origin/main` (12 December 2026) and the two pull requests behind these changes.[^3] The checkout had no release tags, and the v0.176.0 release notes I searched do not list either pull request, so I cannot confirm which release first carried them.[^4] Nothing was run and I did not read the documentation site.

## The stream's shape

`--json` (alias `--experimental-json`) makes `codex exec` print events to stdout as JSONL.[^5] Every line is a `ThreadEvent`, tagged by `type`:[^1]

| `type` | Meaning (from the source comments) |
|---|---|
| `thread.started` | First event; carries `thread_id`, usable to resume later |
| `turn.started` | A prompt was sent to the model; empty payload |
| `turn.completed` | Turn finished; carries a `usage` object |
| `turn.failed` | Turn failed; carries an `error` with a `message` |
| `item.started` / `item.updated` / `item.completed` | A thread item was added, changed, or reached a terminal state |
| `error` | Unrecoverable error emitted by the stream |

`usage` has five integer fields: `input_tokens`, `cached_input_tokens`, `cache_write_input_tokens`, `output_tokens` and `reasoning_output_tokens`.[^1] `cache_write_input_tokens` has a serde default, so a consumer should treat it as possibly absent.

Items carry an `id` such as `item_0` (the processor numbers them itself) plus a `type` that selects the payload: `agent_message`, `reasoning`, `command_execution`, `file_change`, `mcp_tool_call`, `tool_call`, `function_call_output`, `hook_prompt`, `sub_agent_activity`, `collab_tool_call`, `web_search`, `todo_list` and `error`.[^1][^6] The source also drops some things silently: user messages, plans, review-mode entries and context compaction map to nothing, and a reasoning item whose summary is blank is skipped.[^6]

## What `phase` is

`AgentMessageItem` is `text` plus an optional `phase`, serialised only when present.[^1] The type behind it has three values:[^7]

- `commentary`: mid-turn assistant text, such as preamble or progress narration; more tool calls or output may follow.
- `partial_answer`: stable answer text that may still be followed by more output or tools.
- `final_answer`: the assistant's declared terminal answer for the turn.

So the backlog's reading was off. A phase does not say the agent is "using a tool" or "reasoning"; those are other item types (`command_execution`, `reasoning`). A phase tells you how to treat a piece of assistant prose. The source comment adds the caveat that matters for a parser: providers do not emit it consistently, and callers must treat a missing phase as "phase unknown".[^7]

The pull request that added it (#65606, merged 4 December 2026) says the reason is that JSON consumers "need the model-reported phase to distinguish commentary, partial answers, and final answers", and that the field appears on **completed** `agent_message` items.[^8] A test confirms the other half: an `agent_message` that has only started produces no event.[^9] The same test loops over `None`, `commentary`, `partial_answer` and `final_answer` and checks the serialised item, for example `{"id": "item_0", "type": "agent_message", "text": "hello", "phase": "final_answer"}`, with the key omitted for `None`.[^9] In all four cases the processor's tracked final message becomes the text, so the final message does not depend on the phase being present.[^9]

A consumer rule that follows from this: log `commentary` as progress, and take the last completed `agent_message` as the answer, preferring one marked `final_answer` when the model supplied it. Do not fail a run because no `final_answer` appeared. For the answer itself, `--last-message-file` remains the supported route.[^5]

## What the spawn events are

When the agent spawns a subagent, the stream carries a `collab_tool_call` item with `tool` set to `spawn_agent`, the `sender_thread_id` (the parent), `receiver_thread_ids` (the children), an optional `prompt`, a map of `agents_states`, and a `status` of `in_progress`, `completed`, `failed` or `interrupted`.[^1] The tool names the type can carry are `spawn_agent`, `send_input`, `wait`, `close_agent`, `send_message`, `followup_task`, `interrupt_agent` and `list_agents`.[^1]

Pull request #66223 (merged 7 December 2026) describes the newer path. The v2 app server reports subagent activity only after the child thread exists, and the stream "needs to report that spawn even if cancellation prevents the corresponding completion notification". So on first sight of a child, the processor emits a matching `item.started` and `item.completed` pair with a shared item id, once per child thread per turn, and it can recover spawns from the completed turn's items.[^10] The code comment says the same: emit the pair together on first sight, because cancellation can prevent the second notification.[^6]

Two details matter to a parser:

- On this path the synthesised item has `prompt: null` and an empty `agents_states`; it only tells you who spawned whom.[^6] The older path, where the tool call itself is reported, can carry the prompt and the child's state, as the unit test with a "draft a plan" prompt shows.[^11]
- Later activity arrives as a separate `sub_agent_activity` item whose `kind` is `interacted`, `interrupted` or `completed`. A `started` kind is deliberately dropped because the spawn pair already covers it.[^1][^6] That item holds nothing but the kind: no child id.

Counting distinct `receiver_thread_ids` across `spawn_agent` items therefore gives the number of children a run created. I found nothing in these files that attaches token usage or cost to a child, and `turn.completed.usage` is the only usage object in the schema.[^1] A cost-per-subagent figure from this stream would be an estimate you build, not a field you read.

## A parser that stays inside the evidence

This sketch uses only the fields above. I have not run it.

```bash
codex exec --json "Refactor the config loader" > events.jsonl

# Progress narration
jq -r 'select(.type=="item.completed" and .item.type=="agent_message" and .item.phase=="commentary") | .item.text' events.jsonl

# Children spawned in this run
jq -r 'select(.type=="item.completed" and .item.type=="collab_tool_call" and .item.tool=="spawn_agent") | .item.receiver_thread_ids[]' events.jsonl | sort -u | wc -l

# Token totals per turn
jq -c 'select(.type=="turn.completed") | .usage' events.jsonl
```

## What I could not source

- The "full event catalogue with field definitions" is the table above, taken from `exec_events.rs`. I did not read the TypeScript SDK export, which #65606 says also exposes `MessagePhase`.[^8]
- Cloud: the idea tied these events to `codex exec --cloud --json`. The earlier source-reading article found that `--json` selects the JSON processor on the Cloud path, but I did not check whether Cloud threads emit `collab_tool_call` items.[^12]
- The OpenTelemetry comparison, the GitHub Actions composite action and the cost model had no source in the files I read, so they are not written.

## Sources

[^1]: `exec/src/exec_events.rs`, `ThreadEvent`, `ThreadItemDetails`, `AgentMessageItem`, `CollabToolCallItem`, `SubAgentActivityKind`, `Usage`: https://github.com/openai/codex/blob/cc02805fc5/codex-rs/exec/src/exec_events.rs
[^2]: Backlog entry "Reading the New `codex exec --json` Stream", `notes/article-ideas.md`, added 2026-12-11.
[^3]: Source read in the `openai/codex` repository at `cc02805fc5` (`origin/main`, 12 December 2026); working tree not checked out, files read with `git show`; no release tags available.
[^4]: Release notes for rust-v0.176.0 and rust-v0.177.0, searched for "json", "phase", "subagent" and "exec": https://github.com/openai/codex/releases
[^5]: `exec/src/cli.rs`, the `json` argument ("Print events to stdout as JSONL"): https://github.com/openai/codex/blob/cc02805fc5/codex-rs/exec/src/cli.rs
[^6]: `exec/src/event_processor_with_jsonl_output.rs`, `map_item_with_id`, `collect_spawn`, `next_item_id`: https://github.com/openai/codex/blob/cc02805fc5/codex-rs/exec/src/event_processor_with_jsonl_output.rs
[^7]: `protocol/src/models.rs`, `MessagePhase` and its doc comments: https://github.com/openai/codex/blob/cc02805fc5/codex-rs/protocol/src/models.rs
[^8]: Pull request #65606, "Preserve agent message phases in `codex exec --json`", merged 2026-12-04: https://github.com/openai/codex/pull/65606
[^9]: `exec/tests/event_processor_with_json_output.rs`, `agent_message_item_preserves_phase_and_updates_final_message` and `agent_message_item_started_is_ignored`: https://github.com/openai/codex/blob/cc02805fc5/codex-rs/exec/tests/event_processor_with_json_output.rs
[^10]: Pull request #66223, "Emit subagent spawn events in `codex exec --json`", merged 2026-12-07: https://github.com/openai/codex/pull/66223
[^11]: Same test file, `collab_spawn_begin_and_end_emit_item_events`.
[^12]: [codex exec --cloud in Scripts](2026-12-10-codex-exec-cloud-flag-what-it-refuses-resume-rules-nonzero-exit-source-reading.md), this knowledge base, 10 December 2026.
