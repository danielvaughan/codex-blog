---
title: "Codex Is Burning Your Quota in Minutes — Six Reports Confirm a Systematic Failure"
date: 2026-12-27T15:30:00+00:00
last_modified_at: 2027-01-01T10:25:02Z
copy_edited: true
tags:
  - codex-cli
  - quota
  - billing
  - allowance
  - subagents
  - cache
  - gpt-6.3-astra
  - v0.181.0
  - community-report
  - incident
---
# Codex Is Burning Your Quota in Minutes — Six Reports Confirm a Systematic Failure

A single report of a five-hour allowance draining in four minutes was alarming. Six reports with the same pattern — appearing within a three-hour window on 27 December 2026 — confirm that Codex has a systemic quota-burning problem, and OpenAI has not explained it.

**Scope.** This article draws on six GitHub issues filed between approximately 12:19 UTC and 15:03 UTC on 27 December 2026 (#71165, #71178, #71180, #71181, #71182, #71189), as summarised from the internal changelog sweep. Issues were not read directly. All figures are as reported by the users who filed them. No official cause has been confirmed by OpenAI.

## The incident timeline

The reports arrived in a cluster, each from a different user, each describing the same outcome: quota exhausted within minutes of beginning work.

**#71165** (12:19 UTC) was the first this wave. A Codex Desktop user on GPT-6.3 Astra Ultra reported their entire five-hour usage allowance consumed in approximately four minutes. No anomalous task was running. The session had just started.

**#71178** (13:44 UTC) described a different attack surface. With the `/agents` panel open and Cloud conversations visible in the sidebar, Codex CLI received 212 MB of data in five minutes. The download had no corresponding user action — the tab was simply open. Whether this traffic was billed against the allowance was not confirmed in the issue, but the data volume suggests the tab was generating substantive API calls.

**#71180** (13:56 UTC) attributed the drain to cache misses. The reporter, on Windows with GPT-6.3 Astra, described repeated large cache misses exhausting the Codex Plus allowance within minutes. Cache misses force the model to reprocess context from scratch rather than reusing a cached prefix, multiplying token consumption per turn. On a large context window, a single cache miss can cost as much as a fresh request.

**#71181** (14:05 UTC) arrived from a Windows Skydive user and described the allowance being exhausted while simply awaiting approval — before any substantial work had been done. The implication is that the quota meter was running during idle wait time, not only during active model inference.

**#71182** (14:06 UTC) reported abnormally high quota depletion specifically on GPT-6.3 Astra Low from a ChatGPT Plus account. The affected tier matters: Astra Low is the economy option, expected to be less quota-intensive. If even the low-cost model variant is burning through allowances abnormally, the problem is not confined to the Ultra tier.

**#71189** (15:02 UTC) provided the most technically detailed account. The reporter identified a specific architectural issue: subagents in Codex fork the full multi-megabyte parent context and inherit GPT-6.3 Astra as their model, with no burn-rate guardrails. Each subagent turn resubmits the entire parent context, which compounds quota consumption geometrically as the conversation grows. With no cap on how much a subagent can consume, a session that spawns several subagents can drain a five-hour allowance in the time it takes to do the first meaningful task.

## Why these reports form a cluster, not a coincidence

The six issues cover different platforms (Desktop, CLI, Windows, macOS), different account tiers (Ultra, Plus), and different apparent causes (cache misses, subagent spawning, /agents tab traffic, idle wait). That variety matters. If this were a single edge case — one unusual session or one misconfigured account — the reports would share a common characteristic. They do not.

The unifying element is the outcome: quota consumed in minutes, not hours. This suggests the fault is in the quota accounting layer itself, or in a combination of model-serving behaviours that produce excessive token consumption regardless of what the user is actually asking Codex to do.

The subagent architecture described in #71189 is worth examining separately. If subagents genuinely inherit the full parent context and the Astra model tier without restriction, then the quota cost of a single session is not proportional to the work done — it is proportional to the number of subagents spawned, the size of the shared context at the moment of forking, and the number of turns each subagent takes. For any non-trivial parallel task, that arithmetic produces very large numbers very quickly.

## What users can do now

The options are limited, but the following reduce exposure.

**Avoid GPT-6.3 Astra Ultra for multi-step tasks until the issue is resolved.** The Ultra tier appears in multiple reports. Switching to Astra Low or Sol where the task permits reduces the per-token cost of any unexpected over-consumption.

**Keep the /agents panel closed when not actively managing subagents.** Issue #71178 suggests the panel generates traffic while visible. Whether that traffic is charged against your allowance is unconfirmed, but closing a tab that is not needed costs nothing.

**Monitor allowance before and after each session.** The quota meter has been unreliable for weeks — it can move in both directions without user action.[^1] Logging your allowance at session start and end is the only way to generate the kind of before/after data that makes a support case credible.

**File an issue if you experience this.** OpenAI has not publicly acknowledged this cluster. Issues #71165 through #71189 have no official response as of the time of writing. Each additional corroborated report makes it harder to dismiss this as individual misconfiguration.

## Context

This is not the first quota incident of December. The Boxing Day cluster (25–26 December) produced five or more reports of allowances draining unexpectedly over the holiday period.[^2] The 4-minute exhaustion report (#71165) was the most acute single account before this wave. Today's six reports extend the pattern and add technical specificity — particularly the subagent context-forking mechanism described in #71189, which provides a plausible architectural explanation for why a session can run out of quota before any real work has been done.

v0.181.0-alpha.30 was released at 14:15 UTC today, shortly before the final reports in this cluster were filed. It is not known whether alpha.30 contains any change related to quota accounting or subagent context handling.

---

[^1]: See: ["Your Codex Quota Can Now Jump Up as Well as Down — And Nobody Knows Why"](https://danielvaughan.com/codex-resources/articles/2026-12-22-quota-bidirectional-chaos-allowance-jumping-up-and-down-70044-70024/) (22 December 2026), covering issue #70044.
[^2]: See: ["Three Ways Codex Quota Destroys Itself"](https://danielvaughan.com/codex-resources/articles/2026-12-21-three-ways-codex-quota-destroys-itself-69340-69778-69755/) (21 December 2026).
