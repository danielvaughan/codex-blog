---
title: "Codex Cloud 403: The Account-Level Authorization Failure That Keeps Recurring (#71691)"
date: 2026-12-30T05:30:00+00:00
last_modified_at: 2027-01-01T07:08:19Z
copy_edited: false
rating: 3.8
depth: 3
originality: 3
accuracy: 4
substack: 3
tags:
  - codex-cli
  - codex-cloud
  - exec-server
  - http-403
  - authorization
  - incident
  - community-report
  - v0.180.0
  - v0.181.0
---
# Codex Cloud 403: The Account-Level Authorization Failure That Keeps Recurring (#71691)

At approximately 04:55 UTC on 30 December 2026, a paying Codex Pro subscriber filed GitHub issue #71691 reporting a "not authorized" HTTP 403 response when attempting to access their personal Cloud workspace. No incident was listed on the OpenAI status page. The workspace returned an authorization error rather than a server error — meaning the backend was reachable, but the account was being denied access.

This was not the first time. The same failure pattern — a Cloud workspace returning HTTP 403 for a Pro or Pro 100 account — had appeared at least six times before across issues #61474, #68245, #66894, #68208, and #71290. Issue #71691 extends a cluster that spans the second half of 2026.

**Scope.** This article covers GitHub issue #71691 and its documented predecessors, identified during the hourly changelog sweep of 30 December 2026 (05:00 UTC). Issue summaries are drawn from changelog entries and the Day 2 Cloud instability article; full issue text was not read in all cases. No official root cause has been confirmed by OpenAI.

## What a Cloud 403 looks like

A standard Codex Cloud workspace failure returns HTTP 502: the gateway cannot reach the exec-server backend. The Day 2 Cloud instability article (28 December) documented this class of failure in issues #71286 and #71290.

A 403 is different. It means the server is reachable and the request was understood, but the account presenting the request does not have permission to proceed. For a default Cloud workspace owned by the account making the request, this should not be possible under normal conditions. The workspace was provisioned for that account; it belongs to that account. A 403 implies that the authorization layer has lost track of this relationship — either temporarily, through a stale token or cached credential, or persistently, through a corrupted account state.

The fact that #71290 (28 December) returned HTTP 403 specifically — rather than the 502 that the other Day 2 issues returned — suggests this authorization fault can occur independently of the broader exec-server availability problem. The two Cloud failure modes appear to be distinct.

## The recurring pattern

The six-issue predecessor cluster (#61474, #68245, #66894, #68208, #71290, plus #71691) spans several months and multiple users. That span matters: if the fault were confined to a single backend deployment or a one-off credential rotation, it would appear in a tight cluster and then resolve. Instead, it recurs at unpredictable intervals across different accounts and different times of day.

Possible recurring causes include:

- **Short-lived token invalidation on the server side.** If the exec-server validates workspace access against a token with a short expiry, and renewal fails silently, the workspace becomes inaccessible until the token is refreshed manually or by a retry.
- **Account state inconsistency after quota events.** Several of the predecessor issues appeared during or after periods of quota exhaustion or backend degradation. A hypothesis: when a Cloud workspace is killed by a quota event, the backend may set an internal state that blocks re-authorization until a background job runs to clean it up.
- **Authorisation cache not invalidated after policy change.** Each time OpenAI updates the workspace authorization model — adding new account tiers, changing Pro 100 entitlements, modifying exec-server permission schemes — there is a risk that cached authorization decisions become stale. A user whose workspace was authorized under the old policy may find themselves presenting a 403 under the new one until the cache expires.

## What users can do

No official workaround has been confirmed by OpenAI. From the community reports, the following have been attempted with mixed results:

- **Wait and retry.** Several 403 cases resolved themselves within 15–60 minutes without any user action, consistent with a background token refresh or cache expiry.
- **Force a workspace reset.** Where the Cloud interface provides an option to reset or recreate the workspace, this has resolved some 403 cases at the cost of losing the existing workspace state.
- **Contact support.** For Pro 100 account holders, the 403 represents a service failure on a paid tier. Support tickets have resolved cases where self-service did not.

The absence of any status page entry for any of these incidents means users have no way to know whether the problem is account-specific or platform-wide without filing an issue.

## State as of 31 December 2026

#71691 was filed on 30 December. No resolution has been confirmed. The holiday engineering freeze (Day 15 on 31 December) means no backend fix has been deployed since 17 December. If the 403 is caused by a background job or token refresh, it may resolve on its own. If it reflects a persistent account state corruption introduced during the December Cloud instability events, it will require a manual fix or a backend deployment.

The broader Cloud stability picture remains poor. The workspace executor outage of 27–28 December introduced 502 failures across six workspaces in a 90-minute window. The subsequent 403 failures add an authorization layer fault to an already unstable infrastructure. With the final engineering push of 2026 still in holiday freeze, users relying on Codex Cloud for end-of-year work are operating without a reliable execution environment.

## Related articles

- ["Codex Cloud Went Dark Tonight: Six Developers Lost Workspace Access in 90 Minutes"](https://codex.danielvaughan.com/articles/2026-12-27-codex-cloud-executor-outage-six-workspaces-lost-90-minutes/) — the initial executor outage
- ["Codex Cloud Workspace Instability: Day 2 — HTTP 403, Offline Environments, and No Recovery Path"](https://codex.danielvaughan.com/articles/2026-12-28-codex-cloud-workspace-instability-day-2-http-403-71286-71290-71312/) — first appearance of the 403 in the December cluster
