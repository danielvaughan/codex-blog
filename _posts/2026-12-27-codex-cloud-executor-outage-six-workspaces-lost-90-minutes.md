---
title: "Codex Cloud Went Dark Tonight: Six Developers Lost Workspace Access in 90 Minutes"
date: 2026-12-27T21:00:00+00:00
last_modified_at: 2026-12-31T10:25:20Z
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
---
# Codex Cloud Went Dark Tonight: Six Developers Lost Workspace Access in 90 Minutes

Between approximately 19:30 and 21:00 UTC on 27 December 2026, at least six independent developers lost access to their Codex Cloud workspaces. The failures share a single error signature. OpenAI has not issued a status update.

**Scope.** This article is based on GitHub issues #71245, #71248, #71253, #71254, #71255, and #71257, filed between ~19:38 UTC and ~20:44 UTC on 27 December 2026. Issue summaries are drawn from the hourly changelog sweep; full issue text was not read in all cases. All figures are as reported by the users who filed them. No official cause has been confirmed by OpenAI.

## The error

Every affected reporter received a variant of the same message:

> `exec-server protocol error: failed to query executor configuration capabilities`

The environments appeared as "stopped" or "offline" despite the workspace dashboard showing a "running" status. Attempts to resume — reloading the page, switching browsers, using incognito mode, waiting and retrying — did not restore access. The environments remained inaccessible throughout the reporting window.

## The reports in sequence

**#71245** (~19:38 UTC) was the first to arrive. A Codex Cloud workspace that had been active lost exec-server access and returned HTTP 502 errors on reconnection attempts. The workspace showed as running in the dashboard but could not be reached.

**#71248** (~19:55 UTC) described an identical experience: exec-server HTTP 502 on a Cloud workspace that had been in use. The duplicate-detection system did not suppress this issue, suggesting the platform treated it as distinct from #71245.

**#71253** (~20:28 UTC) reported an inability to load a workspace that had uncommitted changes. The issue title specifically flags the uncommitted state, suggesting the reporter's immediate concern was data loss rather than just access.

**#71254** (~20:36 UTC) was the most detailed report in the cluster. A developer had four active durable tasks; all four became inaccessible with the `failed to query executor configuration capabilities` error. The issue explicitly raised the concern about unpushed commits and unreachable working files, and requested that OpenAI preserve the original VM states before any retention deadline expired.

**#71255** (~20:39 UTC) reported a Cloud environment unavailable and requested VM recovery. No further details were available from the title, but the timing places it squarely within the incident window.

**#71257** (~20:44 UTC) is the most recent report in the cluster as of this writing. The reporter's environment showed as "stopped/offline" despite the dashboard indicating "running". The duplicate-detection system flagged five related issues (#71255, #71253, #71248, #71254, #70395), suggesting the platform itself had identified a pattern — but the automatic duplicate flag is not the same as a human investigation or a fix.

## Why this is unusual

Exec-server failures are not unheard of — HTTP 502 and connectivity timeouts have appeared in prior Codex Cloud issues throughout December. What is unusual about tonight's cluster is the volume and the shared timing.

Six independent users, filing from what appear to be different accounts and different geographic locations, all hitting the same error in a 66-minute window is consistent with a backend degradation affecting a subset of Cloud VMs or the exec-server routing layer, rather than individual misconfigured environments. If these were isolated failures, the error messages would be expected to vary. The uniformity of `failed to query executor configuration capabilities` across all six reports points to a common failure point.

The timing is also notable. The cluster began at approximately 19:30 UTC — roughly 51 minutes before alpha.32 was released at 20:21 UTC. It is not known whether the alpha release or any associated deployment activity is related.

## The data-loss risk

Several of the reports explicitly mention uncommitted work. Issue #71254 describes four durable tasks with unpushed local commits and working files. Issue #71253 flags uncommitted changes as the reason the workspace could not load.

Codex Cloud VMs are not persistent storage. Work that exists only in a workspace and has not been committed to a repository or downloaded is at risk if the VM is reset or destroyed during a recovery operation. The developers who filed these issues were aware of this — the explicit requests to "preserve original VM states" and avoid "VM rebuild/replacement" before retention deadlines are a signal that the community has learned from previous Cloud incidents.

## What to do if affected

If your Codex Cloud workspace returned the `failed to query executor configuration capabilities` error tonight:

**Do not request a VM rebuild** until OpenAI support confirms the state of your workspace files. A rebuild may destroy uncommitted work.

**File a GitHub issue** with your account details if you have not already. The OpenAI team will need issue numbers to triage workspace recovery requests at scale.

**Check the OpenAI status page** for any incident updates that may have been posted after this article was written.

**Commit and push frequently** in future sessions. This incident illustrates the risk of treating a Codex Cloud workspace as durable storage. Git is the only reliable backup for work in progress.

## Context: a difficult December for Codex Cloud

This incident follows an extended period of Cloud reliability issues. The quota-burning cluster (20–27 December, 15+ issues) has not been resolved. The Luna substitution — GPT-6.3 Astra silently routing to GPT-5.6 Luna — has been independently confirmed four times today with no official response. The Windows model-rejection cluster (all five available models returning errors for Plus users, #71228) is unresolved.

The exec-server outage is a different failure category: not a billing issue or a model-routing issue, but a workspace availability issue. It affects developers' ability to reach code they were actively working on. If OpenAI does not post a status update or resolution before the holiday period ends, the trust cost of this incident will compound with the unresolved issues that preceded it.

---

[^1]: See: ["Codex Is Burning Your Quota in Minutes — Six Reports Confirm a Systematic Failure"](https://danielvaughan.com/codex-resources/articles/2026-12-27-codex-quota-burning-minutes-subagents-cache-misses-astra-71189-71180-71165/) (27 December 2026).
[^2]: See: ["The Luna Substitution: How Model Fingerprinting Caught GPT-6.3 Astra Serving GPT-5.6 Luna to Pro Subscribers"](https://danielvaughan.com/codex-resources/articles/2026-12-21-luna-substitution-model-fingerprinting-astra-serving-luna-69755/) (21 December 2026).
