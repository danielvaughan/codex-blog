---
title: "Delegation Acknowledged, Nothing Executed: Codex Desktop for Windows Drops Tool Calls on Recipient Chats (#71724)"
date: 2026-12-31T01:00:00+00:00
last_modified_at: 2026-12-31T11:05:32Z
tags:
  - codex-cli
  - windows
  - bug
  - multi-agent
  - tool-calls
  - subagent
  - v0.181.0
  - v0.180.0
copy_edited: true
rating: 3.3
depth: 3
originality: 3
accuracy: 4
substack: 3
---
# Delegation Acknowledged, Nothing Executed: Codex Desktop for Windows Drops Tool Calls on Recipient Chats (#71724)

Issue #71724, filed 30 December 2026, documents a reproducible failure mode in Codex Desktop for Windows in which a recipient chat acknowledges a delegated work assignment — confirming it has understood the task — and then ends its turn without issuing a single tool call.

**Scope.** This article is drawn entirely from the issue body filed by the reporter against Codex Desktop 26.1218.14179.0 on Windows 11 Home. The behaviour has not been independently confirmed by OpenAI; no root-cause determination or fix has been stated. All turn timings and tool-call counts are the reporter's own.

## What the reporter observed

The reporter had set up a two-chat workflow in a single local repository: a planning chat and a coding ("recipient") chat. After completing multiple successful implementation cycles, they sent the recipient a correction task. What followed was reproducible across two consecutive attempts:

| Turn | Mode | Duration | Tool calls |
|------|------|----------|------------|
| Successful baseline (prior cycle) | Approve for me | ~22 minutes | 78 |
| First failed delegation | Approve for me | ~1.5 seconds | 0 |
| Second failed delegation | Ask for approval | ~2 seconds | 0 |

The recipient acknowledged the task content in both failed turns — indicating it had parsed the assignment — but returned immediately without executing any tools. The near-instantaneous completion (1.5–2 seconds versus 22 minutes) confirms the model is not simply silently retrying; it is producing an output turn that contains no tool use at all.

## Automatic labels

GitHub's automation labelled the issue: `bug`, `model-behavior`, `subagent`, `app`, and `windows-os`. The `subagent` and `model-behavior` labels distinguish this from a pure infrastructure failure: the system reached the model, the model produced a response, but the response contained no tool calls despite the task requiring tool use.

## Relationship to the Windows reliability cluster

This issue joins a cluster of Windows Desktop regressions tracked in this knowledge base since late November 2026: the 26.1218 regression series (thirteen issues), the Windows tool-call loop (#71536, 100% quota in fifteen minutes), and the acknowledgement-then-no-action pattern described here. The common thread is nondeterministic model-side behaviour on Windows Desktop sessions that does not reproduce consistently — making root-cause isolation harder.

The toggle between "Approve for me" and "Ask for approval" modes producing the same zero-tool-call result rules out the approval-mode configuration as the cause. The fact that the same assignment succeeded in a previous cycle in the same session rules out task-specification ambiguity.

## What to try

No workaround is confirmed. The reporter documented that toggling approval mode and resending the identical assignment did not resolve the failure. Possible mitigations based on issue context:

- Starting a fresh recipient chat session rather than reusing an existing one
- Reducing task complexity to a single, explicitly scoped action
- Switching to `codex queue` on CLI for headless task execution on Windows if the Desktop bug persists

## Current status

Issue #71724 is open in backlog with no OpenAI response as of the time of writing. The holiday engineering freeze continues; no patch release is expected before v0.181.0 ships stable.

---

*Stable: v0.180.0. Latest alpha: v0.181.0-alpha.34 (28 December 2026, ~17:39 UTC). Windows Desktop version affected: 26.1218.14179.0.*
