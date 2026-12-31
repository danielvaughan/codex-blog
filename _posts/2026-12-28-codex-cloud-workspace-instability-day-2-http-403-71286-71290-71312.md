---
title: "Codex Cloud Workspace Instability: Day 2 — HTTP 403, Offline Environments, and No Recovery Path"
date: 2026-12-28T11:00:00+00:00
last_modified_at: 2026-12-31T19:03:33Z
copy_edited: true
tags:
  - codex-cli
  - codex-cloud
  - exec-server
  - outage
  - incident
  - workspace
  - community-report
  - v0.180.0
  - v0.181.0
---
# Codex Cloud Workspace Instability: Day 2 — HTTP 403, Offline Environments, and No Recovery Path

Yesterday's Codex Cloud executor outage affected six developers in a 90-minute window. Today it is still happening. Three new GitHub issues filed on 28 December confirm that the workspace instability has not been resolved and has added a new failure mode: HTTP 403 on the default Cloud workspace for a paying Pro subscriber.

**Scope.** This article covers GitHub issues #71286, #71290, and #71312, filed on 28 December 2026 and identified during the hourly changelog sweep. It follows ["Codex Cloud Went Dark Tonight: Six Developers Lost Workspace Access in 90 Minutes"](https://danielvaughan.com/codex-resources/articles/2026-12-27-codex-cloud-executor-outage-six-workspaces-lost-90-minutes/) (27 December 2026). Issue summaries are drawn from the changelog sweep; full issue text was not read in all cases. No official cause has been confirmed by OpenAI.

## What is new on Day 2

Yesterday's cluster shared a single error signature: `failed to query executor configuration capabilities` with HTTP 502 from the exec-server. Today's reports introduce additional failure modes, suggesting either a broader backend degradation or multiple concurrent faults.

**#71286 — Cloud workspace offline, original environment unavailable.** The workspace is showing as offline and the original environment cannot be reached. No new technical detail is available from the issue title, but the phrasing "original environment unavailable" is consistent with a VM that has been reset or whose networking has been severed. This is the same class of failure as yesterday's cluster.

**#71290 — Personal Pro account gets HTTP 403 for default Cloud workspace.** This is the most significant new data point. Where yesterday's failures returned HTTP 502 (a gateway error suggesting the exec-server backend was unreachable), today's report returns HTTP 403 (a permissions or authorisation error). A 403 on a default workspace for a paying Pro subscriber is a qualitatively different failure: it suggests the workspace is reachable but the account is being denied access. Possible causes include a misconfigured authorisation policy, an expired credential on the server side, or an account state inconsistency introduced during the backend degradation. The fact that it affects the default workspace — the workspace OpenAI provisions for every Codex Cloud user — raises the question of how widespread this 403 pattern is beyond the single reported case.

**#71312 — Cloud environment startup failed — urgent workspace recovery.** A Cloud environment has failed to start and the reporter is requesting urgent recovery. The word "urgent" in the title suggests active work is at risk. The issue falls within the same category as yesterday's reports that flagged uncommitted changes and unreachable working files.

## The two-day picture

Mapping the cluster across both days gives the following shape:

| Day | Issues | Error types |
|-----|--------|-------------|
| 27 December (~19:30–21:00 UTC) | #71245, #71248, #71253, #71254, #71255, #71257 | HTTP 502, `failed to query executor configuration capabilities`, "stopped/offline" |
| 28 December | #71286, #71290, #71312 | Workspace offline, HTTP 403, environment startup failure |

Nine independent reports across two days. The error types on day two differ from day one, which makes it harder to attribute the ongoing failures to a single point of failure. Yesterday's 502 cluster was consistent with a backend routing failure. Today's 403 is consistent with either a lingering authorisation misconfiguration or a secondary fault introduced during whatever recovery was attempted for yesterday's incident.

## What has not happened

No OpenAI status page update has been posted covering the December 27–28 Cloud workspace instability. No issue in either day's cluster carries an official response. No label changes or status updates have been applied.

This is not unusual in absolute terms — OpenAI does not publicly comment on every GitHub issue filed against their products, and the holiday engineering freeze reduces the team's capacity to respond. But the absence of a status page update for a two-day, multi-user workspace availability incident is notable. The OpenAI status page is intended to inform developers of active service degradations so they can decide whether to work around the issue or wait for recovery. A silent two-day Cloud instability incident gives developers no information with which to make that decision.

## The uncommitted-work problem

Across both days, several reporters have explicitly flagged the risk of losing uncommitted work. Codex Cloud workspaces are provisioned as VMs; files that exist only in the workspace filesystem and have not been committed to a repository are not backed up anywhere outside of OpenAI's infrastructure. If a VM is reset, rebuilt, or destroyed during a recovery operation, those files are gone.

The community response to this risk has been consistent: file issues quickly, specifically request that OpenAI not rebuild VMs before preserving the workspace state, and push commits as frequently as possible in future sessions. These are reasonable mitigations, but they place the burden entirely on the developer. A cloud-hosted development environment that cannot guarantee the persistence of work in progress — or that cannot communicate the risk transparently when it cannot — is operating below the reliability expectations of professional development infrastructure.

## What to do

If your Codex Cloud workspace is offline, returning HTTP 403, or failing to start:

**Do not request or accept a VM rebuild** until OpenAI has confirmed whether your workspace files can be recovered. A rebuild that destroys uncommitted work is not a recovery.

**File a GitHub issue immediately** if you have not already. The more issues filed, the more signal OpenAI has to triage the scope of the incident. Include your account type (Pro, Plus, etc.) and the specific error message you are seeing.

**Check the OpenAI status page** at status.openai.com for any updates that may have been posted after this article was written.

**Treat Cloud workspace filesystems as ephemeral going forward.** This two-day incident illustrates the risk of relying on workspace persistence. Commit to a repository at every meaningful checkpoint.

---

[^1]: See: ["Codex Cloud Went Dark Tonight: Six Developers Lost Workspace Access in 90 Minutes"](https://danielvaughan.com/codex-resources/articles/2026-12-27-codex-cloud-executor-outage-six-workspaces-lost-90-minutes/) (27 December 2026).
