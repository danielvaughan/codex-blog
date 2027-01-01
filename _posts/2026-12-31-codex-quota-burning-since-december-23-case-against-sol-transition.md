---
title: "Quota Burning Since December 23: The Case Against the Sol Transition"
date: 2026-12-31T18:00:00+00:00
last_modified_at: 2027-01-01T07:08:19Z
tags:
  - codex-cli
  - quota
  - billing
  - gpt-6
  - gpt-6.2-sol
  - gpt-6.3-astra
  - sol-transition
  - shared-allowance
  - incident
  - community-report
  - v0.180.0
  - v0.181.0
rating: 4.8
depth: 5
originality: 5
accuracy: 4
substack: 5
copy_edited: false
---
# Quota Burning Since December 23: The Case Against the Sol Transition

On 23 December 2026, OpenAI completed the auto-migration of existing GPT-5.6 Sol and Terra threads to GPT-6.2 Sol and GPT-6.1 Terra respectively. The migration was announced in advance, framed as a capability upgrade, and arrived on schedule. What OpenAI did not communicate was that the transition would coincide with — and in some cases accelerate — a quota-burning crisis that had been building since mid-December, and that would continue unresolved through the final day of the year.

This article is a macro synthesis of the quota-burn cluster that has accumulated in the codex knowledge base since 23 December 2026. Twelve individual articles cover specific incidents in technical depth. This article names the full set of failure mechanisms, presents the evidence that they form a systemic pattern rather than a collection of edge cases, and makes the case that the Sol transition was the inflection point that converted a billing anomaly into a billing crisis.

**Scope and sourcing.** All claims in this article are drawn from GitHub issues, community forum threads, and the individual KB articles listed in the footnotes. No issue was read in full; all figures are from the original reporters. No OpenAI response to any of the issues in this cluster has been recorded as of 31 December 2026.

---

## The structural context: a merged allowance going into a model transition

To understand why December 23 mattered, you need to understand what changed in the weeks before it.

**14 December 2026: the shared-allowance merger.** From this date, ChatGPT and Codex draw from a single unified usage allowance on Plus and Pro plans.[^shared] A developer's conversational ChatGPT use and their Codex CLI agentic work now decrement the same counter. The merger was announced in November to community protest, and it took effect without published per-token or per-task consumption figures. Developers entered the Sol transition week without knowing what their allowance was worth in concrete task terms.

**21 December 2026: three pre-transition failure modes.** Before the December 23 switch, the billing cluster had already documented three quota-destruction vectors that require no user activity at all[^three-ways]:

1. **Cold-start tax** (#69340): the allowance meter decrements during the launch window before the first prompt, at approximately ten times the expected rate.
2. **Idle quota destruction** (#69778): 72 hours of inactivity resets the weekly quota to 0% and triggers a 307–375 second capacity lockout on return.
3. **Luna substitution** (#69755): GPT-6.3 Astra sessions may be served by GPT-5.6 Luna at 99.7% fingerprinting confidence, billing at Astra-tier pricing while delivering Luna-tier results.

These three mechanisms were active, unacknowledged, and unfixed when the December 23 model switch arrived.

---

## December 23: switch day findings

The transition took effect as promised — with one significant deviation. GPT-5.6 Sol had been silently removed from the Codex model picker approximately on 3 December, three weeks before the stated 23 December cutoff.[^switchday] Users who expected to retain GPT-5.6 Sol access until the stated date had already lost it.

Three community forum threads opened around 23 December. **"End of productive local work / Codex tasks"** described coding workflows that had broken down: the model ignoring instructions, requiring constant supervision, failing straightforward delegation. **"Codex usage limits deteriorating"** opened as a fresh thread rather than a reply to the existing December billing threads — the author considered it a distinct worsening, not a continuation. **"ChatGPT Work Local is becoming unusable"** asked OpenAI to clarify the product's future.

The community position was also that GPT-5.6 Sol infrastructure remained operational (it had been serving selectors until it was removed from the picker), making the forced upgrade a unilateral removal of user autonomy rather than a technical necessity.

---

## The seven quota-burn mechanisms documented since December 23

By 31 December 2026, the knowledge base has documented seven distinct mechanisms by which Codex sessions consume quota at rates that do not match user activity. They are listed below in rough chronological order of first documented appearance in this period.

### 1. Subagent context forking without burn-rate guardrails

The most architecturally significant finding came from issue #71189 (27 December 2026), filed as the sixth report in a three-hour cluster[^six-reports]. When Codex spawns subagents, each subagent forks the full multi-megabyte parent context and inherits GPT-6.3 Astra as its model, with no burn-rate cap. Each subagent turn resubmits the entire parent context. A session that spawns several subagents in parallel can exhaust a five-hour allowance before any substantial task output exists.

This is the only mechanism with an identified architectural root cause. It is not a bug in the conventional sense — it is a design choice that becomes catastrophic under GPT-6.3 Astra's token pricing and the shared allowance pool.

### 2. Cache misses on GPT-6.3 Astra Windows

Issue #71180 (27 December 2026) attributed quota exhaustion to repeated large cache misses[^six-reports]. Cache misses force the model to reprocess the full context from scratch rather than reusing a cached prefix, multiplying token consumption per turn. On a large Astra context window, a single cache miss costs as much as a fresh full-context request. If the caching layer is unreliable — particularly on Windows — every turn effectively pays full price.

### 3. The /agents panel as a background traffic generator

Issue #71178 (27 December 2026) described 212 MB of data received by Codex CLI in five minutes while the `/agents` panel was open and Cloud conversations were visible in the sidebar — with no corresponding user action[^six-reports]. Whether this traffic was billed against the allowance was not confirmed in the issue, but the volume implies substantive API calls. The /agents panel may be generating billing-eligible traffic while visible, independently of user tasks.

### 4. Idle-wait drain during human-gate pauses

Issues #71181 and #71858 describe two variants of the same failure: quota consumed while Codex is blocked waiting for human input.

Issue #71181 (27 December 2026) described the allowance being exhausted while simply awaiting approval — before substantial work was done[^six-reports]. Issue #71858 (31 December 2026) is more precisely documented: a Dots task blocked on a website sign-in consumed 31 percentage points of weekly allowance over 3.5 hours, while local token logs showed only 0.36 million tokens[^idle-dots]. The discrepancy between local logs and server-side quota figures suggests either aggressive background keep-alive polling or a server-side metering attribution error. Two prior issues (#70742, #71181) showed the same pattern on Dots tasks.

### 5. Infinite tool-call loops (foreground agent loop)

Issue #71536 (29 December 2026) described a Codex Desktop session on Windows where an agent entered a loop executing the same `text(load('cmd'))` call 207 times in 15 minutes[^infinite-loop]. The tool executor returned the function's own definition rather than dispatching the call to the shell; the agent interpreted this as an incomplete response and re-issued the call. Total consumption: 36.85 million tokens in 15 minutes, plus approximately 3 million from the surrounding session. The five-hour allowance was exhausted before the intended task completed.

This is a foreground loop — the user was present in session when it began. The failure mode is a broken feedback cycle between the agent and the tool executor.

### 6. Daemon struct loop (background scheduling loop)

Issue #71677 (30 December 2026) documented a qualitatively different loop: 1,014 `temporary-structured` threads created by the Codex daemon in 70 minutes and 33 seconds while Codex CLI was running in VS Code on macOS[^daemon-loop]. The reporter queried `~/.codex/logs_2.sqlite` directly and produced a result set showing one new thread every four seconds, sustained. CPU reached 158.5% and fan noise was audible. Of the 1,014 threads, 899 had no token record but showed usage-limit indicators; `usage_limit_exceeded` errors appeared in multiple threads, but new requests continued two to three seconds later regardless.

This is a background loop — it ran in the daemon layer without being visible in the CLI output the user was watching.

### 7. Reasoning token suppression on GPT-6.2 Sol

Issue #70932 (26 December 2026) documented a Codex-tier-specific regression in which GPT-6.2 Sol's reasoning token count collapsed by 99.35% with no client-side changes[^reasoning-lie]. Median reasoning tokens dropped from 1,623.5 to 10.5. The same inputs via the direct OpenAI Responses API produced normal reasoning allocation. The regression persisted across CLI versions v0.166.0 and v0.180.0, confirming a server-side change in the Codex routing layer.

This mechanism is different in character from the others: it does not cause excessive quota consumption directly. Instead, it means that quota spent on GPT-6.2 Sol through the Codex tier is not purchasing the reasoning depth it appears to purchase. Combined with the Luna substitution vector (above), users now face two separate mechanisms by which they can pay for model capability they do not receive.

---

## Why this is a systemic pattern, not a collection of edge cases

The seven mechanisms above span four platforms (Desktop, CLI, Windows, macOS), three account tiers (Ultra, Plus, Pro 200), and two model families (Astra, Sol). They include foreground loops, background daemon loops, idle-wait billing, caching failures, subagent architectural limits, panel-level traffic generation, and routing-layer suppression. The only consistent feature is the outcome: quota consumed at rates that do not match user activity.

A collection of edge cases would share characteristics. Users would have unusual configurations, abnormal task sizes, or non-standard usage patterns. The reports in this cluster do not. The daemon loop report from #71677 included a SQLite diagnostic that any user could run. The 46-second exhaustion in #71794 described a continuation of a routine local development task[^46-seconds]. The idle Dots drain in #71858 described leaving a task blocked overnight — a pattern that any automation user would recognise as normal.

The 27 December wave is the most diagnostic signal. Six reports with the same outcome — quota exhausted in minutes — arrived from different users, on different platforms, with different apparent causes, within a three-hour window. The variety of causes and the uniformity of the outcome together argue for a fault in the quota accounting layer itself, or a combination of model-serving behaviours that produce excessive consumption regardless of task content.

---

## What OpenAI has not done

As of 31 December 2026, the following is true of every issue and cluster in this article:

- **No official OpenAI response** has been recorded for any of the GitHub issues in the quota-burn cluster: #69340, #69755, #69778, #70932, #71165–#71189, #71536, #71677, #71794, #71858.
- **No status page entry** has been posted for any of the quota exhaustion events.
- **No patch** has been released that is confirmed to address any of the mechanisms above. v0.181.0-alpha.34 (28 December 2026) is the latest pre-release; its changelog does not reference quota accounting changes.
- **No consumption figures** have been published for the shared-allowance merger — users still cannot calculate what their allowance is worth in task terms.

The pattern across December is consistent with the pattern documented across the year: community forum threads and GitHub issue clusters carry the signal load that official channels do not. The only signal from OpenAI's direction is the absence of a response.

---

## The case against the Sol transition

This article's title calls this the "case against the Sol transition". The case is not that the transition was malicious or that upgrading to GPT-6.2 Sol was necessarily wrong. The case is narrower:

**The transition was implemented without the safety margins that its billing implications required.**

GPT-6.2 Sol and GPT-6.3 Astra carry materially different token pricing than their GPT-5.6 predecessors. The shared-allowance merger, which took effect ten days before the transition, removed the structural separation that might have contained the billing impact. The three pre-transition failure modes (cold-start tax, idle destruction, Luna substitution) were active and unpatched on switch day. The subagent architecture — which forks the full parent context into every child with no burn-rate cap — was not redesigned for the new pricing environment before the transition.

A forced model upgrade that changes pricing should arrive with:

- Published consumption figures by model tier and task type.
- Patched billing anomalies from the preceding cluster.
- Burn-rate guardrails in the subagent architecture.
- A status page entry and an acknowledged incident response.

None of these were present on 23 December 2026.

The community has spent the last eight days producing the incident documentation that OpenAI has not. The seventeen-plus GitHub issues in this cluster, the three community forum threads opened on switch day, and the multiple independent analyses of loop mechanics and subagent context forking represent an extraordinary amount of unpaid infrastructure work. The technical quality of several reports — the SQLite diagnostic in #71677, the fingerprinting analysis in #69755, the before/after reasoning token tables in #70932 — is high enough that they would be notable as internal incident reports.

---

## What users can do now

The options are limited. The following reduce exposure without requiring a response from OpenAI.

**Avoid multi-step tasks on GPT-6.3 Astra until the subagent context issue is confirmed fixed.** The architectural problem described in #71189 is structural: until a burn-rate cap is implemented on subagent context inheritance, any parallel task that spawns subagents on a large parent context carries geometric quota risk.

**Keep the /agents panel closed when not actively managing subagents.** The traffic reported in #71178 was generated while the panel was simply visible. Closing it costs nothing.

**Prefer fewer, longer sessions to reduce cold-start tax accumulation.** Check allowance with `/status` immediately on launch to baseline before any prompts.

**Do not leave Dots tasks blocked on human input overnight.** The idle-drain pattern in #71858 and #71181 suggests that blocked human-gate tasks continue generating server-side charges. If you cannot attend to a blocked task promptly, cancel and restart rather than leaving it queued.

**For reasoning-sensitive workloads, verify reasoning token counts.** Use `codex exec --json` and inspect the `reasoning_tokens` field per turn. If you consistently see values below 50 on a workload that previously required 1,000+, compare with a direct Responses API call to determine whether the Codex-tier routing layer is suppressing your allocation.

**Log your allowance before and after every session.** The quota meter has been unreliable in both directions throughout December. The only way to generate a credible support case is a before/after log with timestamps.

---

## What to watch in January 2027

The post-holiday return to work in the first week of January 2027 will be the first test of whether the December cluster was a holiday-period anomaly or a persistent structural problem. Watch for:

- **v0.181.0 stable release.** The pre-release has been at alpha.34 since 28 December, now 118+ hours into the holiday engineering freeze. The stable release changelog will indicate whether quota accounting changes were part of the work.
- **A post-holiday issue cluster.** Developers returning from leave who find their accounts in unexpected states will generate new issues in the first week of January. The pattern and content of that cluster will indicate whether the mechanisms documented here were patched during the freeze.
- **An official incident acknowledgement.** The absence of any OpenAI response to a cluster of seventeen-plus issues filed across eight days is unusual. The first working week of January is the earliest realistic window for a response.

The architecture of the shared-allowance, the subagent context model, and the Codex-tier routing layer are all structural. If they remain unchanged into January, the quota-burn cluster will resume when usage volume returns to normal levels.

---

[^shared]: "OpenAI's December Quota Merger: What Happens When Your Chat and Code Share the Same Allowance" (2026-11-16), `articles/2026-11-16-openai-december-usage-limits-merge-chatgpt-codex-shared-allowance-developer-impact.md`. Shared allowance merger effective 14 December 2026.

[^three-ways]: "Three Ways Your Codex Quota Can Destroy Itself (And None of Them Are You Typing)" (2026-12-21), `articles/2026-12-21-three-ways-codex-quota-destroys-itself-69340-69778-69755.md`. Covers cold-start tax (#69340), idle quota destruction (#69778), and Luna substitution (#69755).

[^switchday]: "GPT-5.6 Switch Day: Community Reports Early Removal, Degraded Local Work Quality, and Usage Limit Deterioration" (2026-12-23), `articles/2026-12-23-gpt-56-sol-terra-switch-day-community-reaction-early-removal-usage-limits-deteriorating.md`.

[^six-reports]: "Codex Is Burning Your Quota in Minutes — Six Reports Confirm a Systematic Failure" (2026-12-27), `articles/2026-12-27-codex-quota-burning-minutes-subagents-cache-misses-astra-71189-71180-71165.md`. Covers issues #71165, #71178, #71180, #71181, #71182, #71189 (27 December 2026).

[^idle-dots]: "Idle Dots Task Burns 31 Weekly Quota Points Overnight While Waiting for Sign-In (#71858)" (2026-12-31), `articles/2026-12-31-codex-idle-dots-task-burns-31-quota-points-overnight-71858.md`.

[^infinite-loop]: "207 Identical Tool Calls, 36 Million Tokens, 15 Minutes: The Infinite Loop That Emptied a Plus Account (#71536)" (2026-12-30), `articles/2026-12-30-codex-infinite-tool-call-loop-100-percent-quota-15-minutes-71536.md`.

[^daemon-loop]: "1,014 Threads in 70 Minutes: The Daemon Struct Loop That Drained a Plus Account (#71677)" (2026-12-30), `articles/2026-12-30-codex-daemon-struct-loop-1014-threads-usage-exhaustion-71677.md`.

[^reasoning-lie]: "Codex Reasoning Tokens Can Lie: How the Codex-Tier Routing Layer Suppressed GPT-6.2 Sol to Near-Zero" (2026-12-28), `articles/2026-12-28-codex-reasoning-tokens-lie-gpt62-sol-codex-tier-routing-suppresses-reasoning-to-near-zero.md`. GitHub issue #70932.

[^46-seconds]: "46 Seconds to Zero: How a Single GPT-6 Sol Medium Task Consumed an Entire 5-Hour Usage Allowance (#71794)" (2026-12-30), `articles/2026-12-30-codex-46-second-run-exhausts-5-hour-usage-limit-71794.md`.
