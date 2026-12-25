---
title: "No Active Workspace: When a New macOS Chat Loses Write Access"
date: 2026-12-21T13:00:00+00:00
last_modified_at: 2026-12-25T10:27:01Z
tags:
  - codex-cli
  - macos
  - workspace
  - local-filesystem
  - bug
  - v0.179.0
  - community-report
  - chatgpt-desktop
copy_edited: true
---
# No Active Workspace: When a New macOS Chat Loses Write Access

Two GitHub issues filed on 17–18 December 2026 describe the same underlying regression in the macOS ChatGPT desktop app: new conversations cannot access local folders, while existing conversations created before the regression retain full read and write access.[^1][^2] This article examines what the two reports say, what they share, and what a user on the affected build can do in the meantime.

**Scope.** This article is based on the publicly available GitHub issue summaries for #69258 and #69274 against the openai/codex repository. I did not independently reproduce either failure, did not inspect the application binary, and do not have visibility into whether OpenAI has acknowledged, triaged, or begun fixing these issues. All inferences about internal architecture are based on the error messages and symptoms described in the reports.

## The two reports

**Issue #69258** is titled "macOS Desktop: HTTP 400 'No active workspace' — new chats lose local filesystem write access while existing chats retain access". The reporter is on app version 26.1215.40051 (Build 44273) on macOS 27.3, Apple Silicon M4, with a ChatGPT Plus subscription. Beginning 18 December 2026, any newly created conversation returns HTTP 400 errors from the endpoint `/wham/config/agent-bundle`.[^1]

The error response body is `{"detail":"No active workspace"}`. Seventeen such 400 errors were logged on 18 December alone. The UI surfaces two ancillary messages: `Couldn't check workspace policy. Starting values may differ.` and `Couldn't check workspace defaults. You can still edit your limits.`

Critically, the reporter confirmed that opening an existing conversation — one created before the regression — allows Python and Node.js file operations to work normally. The workspace context is present in old sessions and absent in new ones.

**Issue #69274** is titled "[macOS] Broken Local Folder Access and Local Project Management in ChatGPT Desktop". The reporter is on app version 26.1212.42035 (a slightly earlier build than #69258) on Apple Silicon. The symptoms are broader: local projects appear in the desktop app but not in the web interface; creating a new session from inside a local project places it outside the project; local projects do not appear in the "Move to project" menu; the option to select local folders and grant local filesystem access is entirely absent; and when the assistant does run, it executes in a remote Linux environment rather than accessing local Mac files.

A second user in the same thread confirmed: "It works with Codex but not standard ChatGPT even though docs say it should work."

## What the two issues share

The error message in #69258 — `{"detail":"No active workspace"}` from `/wham/config/agent-bundle` — is the agent bundle configuration endpoint. `wham` is the workspace hosting and agent management layer within the ChatGPT desktop architecture. When a conversation starts, it calls this endpoint to establish the workspace context: which local folders are mounted, what permissions are active, what sandbox and approval policies apply, and which tools are available.

If that call returns HTTP 400 for a new session, the conversation starts without a workspace context. The agent can still run — it falls back to a remote execution environment, which is why the assistant in #69274 ends up in a remote Linux container. But it cannot mount local folders, cannot apply local filesystem permissions, and cannot write to paths the user has granted access to.

The difference between old and new sessions in #69258 is diagnostic. Old sessions have a workspace context already established and cached from a prior successful initialisation. New sessions must call `/wham/config/agent-bundle` fresh, hit the 400, and start without context. The endpoint regression is not in the execution path — it is in the initialisation path, which is only triggered for new sessions.

Issue #69274 describes a wider set of project management failures — sessions landing outside their project, local projects not appearing in menus — that are consistent with the same root cause: workspace initialisation failing to associate the new session with the local project it was created from.

## The timing: v0.179.0 and the macOS app bundle

App version 26.1215.40051 corresponds to the ChatGPT desktop build released around 15–17 December 2026, which aligns with Codex CLI v0.179.0 stable shipping on 17 December 2026.[^3] Version 26.1212.42035 (the build in #69274) is from approximately 12 December.

The 400 regression on `/wham/config/agent-bundle` could have been introduced in a server-side change rather than a client-side one — the endpoint is OpenAI infrastructure, not code that ships in the desktop build. If OpenAI changed the workspace initialisation protocol between early December and 17 December, both build versions would have started failing without a client update. This would explain why the reporter in #69258 notes the problem began on 18 December rather than at first install.

The "It works with Codex but not standard ChatGPT" observation in #69274 is consistent with Codex and ChatGPT using different workspace initialisation paths, only one of which is currently broken.

## What "No active workspace" likely means

The `/wham/config/agent-bundle` endpoint call constructs the workspace context for a new session. The 400 response body `{"detail":"No active workspace"}` suggests the server cannot find or construct a valid workspace record for the new session.

This could happen for several reasons:

- **Missing workspace record on the server.** If the server-side workspace record was deleted, expired, or not created when the session was started, the endpoint returns 400 because there is nothing to return.
- **Plan-tier mismatch.** Workspace features — specifically local filesystem access — are gated by subscription tier in some configurations. If a tier check is newly enforced server-side and the reporter's account does not pass it, the endpoint returns 400 instead of provisioning a workspace.
- **Race condition at session creation.** If session creation and workspace initialisation are now two separate asynchronous operations and the agent-bundle call fires before the workspace record exists, the 400 is a timing error rather than a permanent absence.
- **Changed request schema.** If the client is sending an agent-bundle request in a format that the updated server no longer accepts, the server returns 400 without constructing a workspace.

The retry behaviour described in #69258 — 17 occurrences in a single day — is consistent with the application retrying a failed initialisation call repeatedly, each time receiving the same 400.

## Impact on the December billing cluster

The workspace initialisation failure intersects with the broader December 2026 billing and quota discussion. If a new session fails to establish a workspace context and falls back to a remote Linux environment, it may consume a different portion of the allowance than a local session would. The December billing cluster already includes reports of unexpected quota drain from allowance-heavy GPT-6.3 Astra usage; a secondary code path caused by workspace initialisation failure could compound that.

Separately, the workaround of using existing sessions rather than creating new ones — the only confirmed mitigation for #69258 — concentrates work into fewer, longer sessions. Depending on how the allowance is calculated, this may interact with the other billing anomalies described in #69340, #69458, and #69464.

## Working around the failure

The only reported workaround for #69258 is to continue working in an existing conversation created before the regression rather than starting a new chat. That existing conversation has a live workspace context and can perform local filesystem operations normally.

For the project management failures in #69274, no workaround is reported beyond switching to Codex for tasks that require local folder access.

If you need to start a fresh conversation with local filesystem access, consider duplicating the context from an existing working session: share the working session URL or export the conversation history, then continue from an existing session with a "starting fresh for this task" note rather than creating a new chat. This preserves the workspace context while logically separating work streams.

## Verifying whether you are affected

1. Open the macOS ChatGPT desktop app and create a new conversation.
2. Ask the assistant to list the contents of a local folder you have previously granted access to.
3. If the assistant reports it is in a Linux environment or cannot access local files — or if the UI shows `Couldn't check workspace policy` — you are seeing the same regression.
4. Open an existing older conversation and repeat the same request. If that works, the workspace context issue is confirmed.

If both old and new conversations fail, the problem may be broader than a session-specific initialisation failure, and filing a new issue with logs from the app's developer console is the appropriate next step.

---

[^1]: GitHub issue #69258 (filed ~18 December 2026): "macOS Desktop: HTTP 400 'No active workspace' — new chats lose local filesystem write access while existing chats retain access." Reporter on app version 26.1215.40051, macOS 27.3, Apple Silicon M4, ChatGPT Plus.
[^2]: GitHub issue #69274 (filed ~17 December 2026): "[macOS] Broken Local Folder Access and Local Project Management in ChatGPT Desktop." Reporter on app version 26.1212.42035, Apple Silicon. A second user confirmed the behaviour, noting it works with Codex but not standard ChatGPT.
[^3]: Codex v0.179.0 stable release, 17 December 2026 22:51 UTC. See `articles/2026-12-18-codex-v0179-stable-sidebar-toggle-vim-copy-sandbox-retry-approval-cloud-pins.md`.
