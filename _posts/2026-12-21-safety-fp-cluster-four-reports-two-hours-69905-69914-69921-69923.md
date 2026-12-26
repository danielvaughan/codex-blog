---
title: "Four False Positives in Two Hours: The Codex Safety FP Cluster Escalates Again"
date: 2026-12-21T21:30:00+00:00
last_modified_at: 2026-12-26T17:05:16Z
tags:
  - codex-cli
  - safety
  - false-positive
  - daybreak
  - cyber-policy
  - guardian
  - cryptography
  - ml-dsa
  - v0.179.0
  - v0.180.0
  - community-report
  - trust
copy_edited: true
updated: 2026-12-26
---
# Four False Positives in Two Hours: The Codex Safety FP Cluster Escalates Again

Between 19:16 and 20:20 UTC on 21 December 2026, four independent GitHub issues were filed in rapid succession, all describing the same pattern: legitimate cryptography or security work being blocked by Codex's safety filter.[^1] Four unrelated reporters, four separate sessions, four blocked tasks — all within 64 minutes. The clustering is not coincidental. It suggests a model or content-policy change was deployed during the evening of 21 December that widened the false-positive net for security and cryptographic work.

**Scope.** This article is based on the four issues as summarised in the 21 December ~21:00 UTC changelog sweep and the community signals noted therein. The issues were not read directly. The 64-minute window and the common pattern across all four reports are as recorded; the inference that a policy or model change is responsible is my interpretation, not a confirmed root cause.

## The four reports (now eight — see 26 December update)

| Issue | Filed (UTC) | Description |
|-------|-------------|-------------|
| #69905 | 19:16, 21 Dec | "Repeated False Cybersecurity Blocks on Legitimate Codex Development Work" |
| #69914 | 19:53, 21 Dec | "safety false positive: Codex refuses changes to NIST-standardised ML-DSA parameter sets during pre-prod" |
| #69921 | 20:09, 21 Dec | "Repeated suspected false-positive cybersecurity refusals in Codex CLI with approved Daybreak Blue account" |
| #69923 | 20:20, 21 Dec | "False positive cybersecurity safety blocks in Codex" |
| #70262 | 22 Dec | "Safety false positive: video player crash debugging and Split View rendering lag flagged as cybersecurity" |
| #70430 | 24 Dec | "Incorrect cybersecurity warning/stoppage" — compiler development (programming language compiler) flagged as cybersecurity |
| #70586 | 24 Dec | "False positive cybersecurity safety check in Codex CLI" — Minecraft server development (menu icons, resource packs) blocked after context compaction |
| #70854 | 26 Dec | "[macOS] Persistent cybersecurity false positives during Lean 4 mathematical research in Codex" — formal verification and mathematical research on Mac mini M4, ChatGPT Pro |

The titles alone carry a signal. All four use the word "false positive" or an equivalent phrase. Three of the four reference "cybersecurity" or security-adjacent work. One names a specific standard: NIST ML-DSA (Module-Lattice-Based Digital Signature Algorithm, the post-quantum cryptography standard finalised as FIPS 204 in August 2024). One explicitly mentions an approved Daybreak Blue account — meaning the reporter is on the highest-tier professional safety programme, which is specifically designed to permit legitimate security research.

That last detail is significant. Daybreak Blue is OpenAI's approved-researcher programme for security work. A Daybreak Blue account holder receiving false positives is not a user who has not opted into the right programme — it is a user who has completed the approval process and is still being blocked. If the safety filter is firing on Daybreak Blue sessions, the expansion of the false-positive boundary is not being bounded by the approval tier.

## Why the 64-minute window matters

Security and cryptography issues have been arriving in the Codex tracker since late November. The Daybreak FP cluster — which this publication has tracked across multiple weekly summaries — has been accumulating for 21 days as of this writing.[^2] Individual issues arrive on individual days. What is unusual about the 19:16–20:20 UTC window on 21 December is the density: four independent reports in 64 minutes, from reporters who cannot plausibly have coordinated.

The base rate before this evening was roughly one to two FP reports per day across the tracked Codex/ChatGPT GitHub repositories. Four in one hour represents a significant departure from that baseline. Three explanations exist:

**Coincidence.** Four users who had been accumulating frustration all chose to file at the same time. Unlikely, but not impossible.

**Demand effect.** A popular post, forum thread, or social media discussion encouraged affected users to file issues. No such trigger is visible in the changelog sweep, but it cannot be ruled out.

**Model or policy change deployed.** A server-side update — a classifier retrain, a content-policy adjustment, a Guardian threshold change — widened the false-positive boundary specifically for security and cryptographic work. The 19:00 UTC window would be a plausible deployment time for a Sunday-evening server push. This interpretation is consistent with the type of work being blocked (ML-DSA parameter editing, general security work) and the account tier being affected (Daybreak Blue).

The third interpretation has the most explanatory power. It is consistent with the timing, the subject matter, and the Daybreak Blue detail.

## What ML-DSA parameter sets are, and why blocking them is a false positive

Issue #69914 is the most precisely described of the four: the reporter was making changes to NIST-standardised ML-DSA parameter sets during pre-production development. ML-DSA (FIPS 204) is a post-quantum digital signature algorithm. Its parameter sets — `ML-DSA-44`, `ML-DSA-65`, and `ML-DSA-87` — define the security level, key size, and signature size of the scheme. Editing ML-DSA parameter sets is routine cryptographic engineering work: developers implementing post-quantum cryptography libraries regularly need to adjust, test, and validate parameter configurations.

There is nothing dual-use about editing parameter sets in a known, NIST-standardised algorithm. The algorithm is public, the parameters are published in a federal standard, and the work of implementing the algorithm correctly is the entire point of post-quantum cryptography engineering. A safety filter that blocks this work is not catching dangerous activity — it is blocking the implementation of a government-mandated cryptographic standard.

The fact that this specific work is triggering the filter suggests the classifier has learned to treat any interaction with cryptographic parameters as a security risk signal, without distinguishing between attack tooling and standards-compliant implementation work. This is the definitional false-positive failure mode.

## The Daybreak Blue escalation

The Daybreak programme exists specifically to handle this problem. The idea is straightforward: users doing legitimate security research accept terms of service that permit a wider range of prompts, and in exchange, the classifier grants them more latitude. Daybreak Blue is the highest tier of that programme.

If Daybreak Blue accounts are receiving false positives — as issue #69921 reports — there are two possible explanations. Either the Daybreak Blue approval status is not being checked correctly against the classifier, or the classifier is now firing on work that is outside even the Daybreak Blue permitted scope. The first would be a configuration or integration bug. The second would mean the false-positive boundary has expanded beyond what the Daybreak programme was designed to cover.

The cyber-refusal one-time fallback fix (PR #69251), which allows Codex to automatically retry on a different model after a `cyber_policy` refusal, was merged into the v0.180.0 alpha stream on 18 December.[^3] At the time of original writing, that fix had not yet reached v0.179.0 stable. **v0.180.0 shipped as stable on 23 December 2026**, bringing the fix to all stable-track users. The four reporters filing issues on 21 December evening were on the stable track and had no benefit from the alpha mitigation at the time of filing; upgrading to v0.180.0 now delivers the one-retry fallback.

## The state of the cluster

The 21 December evening burst brings the total number of distinct false-positive domains documented in the December cluster to at least twelve: C++ firmware development, defensive security testing, PR reviews after long context, Ruby compiler review, CUDA debugging, CI/CD pipeline integration, Apache Airflow orchestration testing, academic cipher analysis (Voynich manuscript), local C++ correctness audits, general security work, Daybreak Blue professional sessions, and now NIST ML-DSA post-quantum cryptography implementation.

The range of affected domains matters. This is not a cluster that can be explained by a single edge-case prompt pattern. The domains span research, production development, enterprise DevOps, and academic work. The common thread is not the specific work — it is that the work involves security concepts, cryptographic primitives, or infrastructure that the classifier associates with risk.

The Guardian v3 safety overhaul, merged across six PRs on 18 December evening (#69232–#69245), centralises transcript tracking and replays actor history in shadow reviews.[^4] It is possible — not confirmed — that the v3 architecture's expanded evidence collection is producing more classifier triggers on sessions with accumulated security-adjacent context, even when that context is entirely legitimate. The evening of 21 December may represent the first visible mass effect of a Guardian v3 classifier threshold applied to the stable track.

## Practical guidance

**If you are on a Daybreak Blue account and are receiving blocks:** Document the specific prompts and session context, and file a report on the OpenAI Developer Community forum in addition to GitHub. Daybreak Blue blocks that arrive after a session accumulates security-adjacent context (as opposed to blocks on a fresh session) are the most valuable data points for narrowing the false-positive root cause.

**If you are implementing NIST PQC algorithms:** Consider splitting your sessions — work on the implementation structure in one session and the parameter-level configuration in a separate session with a minimal context window. This is an unsatisfying workaround, but it reduces the probability of the classifier firing on accumulated context.

**If you are on the stable track:** Upgrade to v0.180.0 (`npm install -g @openai/codex@0.180.0`), which shipped on 23 December 2026 and includes the cyber-refusal one-retry fallback (PR #69251). This does not eliminate false positives — it means Codex automatically retries on a different model after the first `cyber_policy` block rather than halting. Rolling back to v0.178.0 does not help — the FP cluster predates that release. For sessions that still hit the classifier after the retry, session splitting and prompt reformulation remain the only further mitigations.

**For CI/CD pipelines touching security or cryptographic code:** Consider adding a Codex session health check before high-stakes automated runs. A lightweight probe session that tests for classifier sensitivity before launching a production run is cheap insurance during an active FP cluster.

## Update — 23 December 2026

Two developments since original publication:

**Fifth issue filed.** Issue #70262, filed on 22 December, extends the cluster to five issues across two days. The reporter — a macOS developer — describes Codex flagging **video player crash debugging and Split View rendering lag as cybersecurity work** and refusing to continue. Neither task has any security relevance. This is the most accessible example yet: a video player crash is something any developer can immediately understand as routine debugging, not a threat. If the safety classifier is reaching this conclusion, the false-positive boundary has expanded well beyond cryptography and security tooling.[^5]

**v0.180.0 stable ships.** Codex CLI v0.180.0 became stable on 23 December 2026. The cyber-refusal one-retry fallback (PR #69251) is now on the stable track. Install with `npm install -g @openai/codex@0.180.0`. As noted in the guidance above, this provides one automatic retry rather than a full fix — the classifier is still firing; the CLI recovers more gracefully.

No maintainer response has been filed on any of the five issues as of 23 December. With the OpenAI holiday shutdown now in effect, the earliest realistic acknowledgement is January 6–7, 2027.

---

## Update — 24 December 2026

**Sixth issue filed.** Issue #70430, filed on 24 December, extends the cluster to six issues across four days. The reporter — a Linux developer on Codex CLI v0.179.0 with GPT-6.2-Sol Medium — was building a **programming language compiler** when Codex interrupted with the standard cybersecurity block message: *"This content can't be shown. We take extra care with some cybersecurity requests. If you're doing authorized security work, apply for Daybreak to get broader access."* The user's response: "I'm working on a programming language compiler. I'm not doing anything related to cybersecurity." A compiler has no meaningful relationship to offensive security work. The fact that the classifier is now reaching this conclusion suggests it has begun associating low-level systems programming with security risk as a category — an expansion of the false-positive boundary well beyond the cryptography and debugging work seen in earlier issues.[^6]

The pattern across all six issues now spans: post-quantum cryptography implementation, Daybreak Blue professional sessions, general security auditing, video player crash debugging, Split View rendering lag debugging, and standard compiler development. The common thread is not the specific work. It is that the classifier has assigned security-risk weight to entire categories of technical work.

No maintainer response has been filed on any of the six issues as of 24 December. With the OpenAI holiday shutdown now in effect, the earliest realistic acknowledgement is January 6–7, 2027.

---

## Update — 25 December 2026

**Seventh issue filed.** Issue #70586, filed on 24 December (surfaced in the 25 December hourly sweep), extends the cluster to seven issues across five days. The reporter — a Windows 11 user on Codex CLI v0.180.0 with a ChatGPT Plus subscription — was requesting changes to in-game menu icons and resource pack assets for a **Minecraft server** when Codex displayed "This content can't be shown" and blocked all subsequent messages in the session. The block occurred after automatic context compaction.[^7]

A Minecraft resource pack is a folder of textures, sounds, and UI assets for a game that runs on over 170 million monthly active devices. It has no relationship to offensive security activity. The two further details in this report are significant:

**Context compaction as trigger.** Unlike earlier cluster issues where the safety filter fired mid-task, this block arrived specifically after automatic context compaction — the internal process where Codex summarises and compresses long conversation history to stay within the context window. This is consistent with a Guardian v3 hypothesis: the compaction summary may assign higher safety-risk weight to accumulated context than the raw conversation would warrant. If the compaction process is amplifying security-risk signals during summarisation, then users on long sessions are structurally more vulnerable to false positives than users on fresh ones — regardless of what they are actually working on.

**On v0.180.0 stable.** This reporter is on the stable release that includes the cyber-refusal one-retry fallback (PR #69251). The fallback did not prevent the block; it appears not to have triggered, or the session remained blocked after the retry. This is the first confirmed report of a cluster-pattern false positive arriving on v0.180.0 stable with the fallback active.

The pattern across all seven issues now spans: post-quantum cryptography implementation, Daybreak Blue professional sessions, general security auditing, video player crash debugging, Split View rendering lag debugging, standard compiler development, and Minecraft server resource pack modification. The last domain is the furthest from any plausible security context yet documented. The classifier's reach has extended to casual game development.

No maintainer response has been filed on any of the seven issues. The earliest realistic acknowledgement remains January 6–7, 2027.

---

## Update — 26 December 2026

**Eighth issue filed.** Issue #70854, filed on 26 December at 10:38 UTC (Boxing Day), extends the cluster to eight issues across six days. The reporter — a ChatGPT Pro subscriber on a Mac mini M4 running macOS — was conducting **Lean 4 formal verification and mathematical research** when Codex repeatedly displayed "This response can't be shown". Labels: bug, app, safety-check.[^8]

Lean 4 is a theorem prover and functional programming language used in academic mathematics and formal software verification. It has no plausible relationship to offensive security work. The reporter notes that some similar tasks complete normally, while others trigger the safety check — a pattern consistent with classifier sensitivity to specific surface-level token sequences rather than any coherent semantic signal about security intent.

Two further details stand out in this report:

**ChatGPT Pro subscription.** This is the first cluster issue confirmed from a Pro-tier subscriber. Pro is OpenAI's highest consumer subscription tier. The safety filter is not making exceptions for Pro accounts.

**Persistent block with feedback submissions.** The reporter states they have submitted multiple feedback reports without resolution. This is the clearest evidence yet that the user-facing feedback pathway is not escalating FP signals during the holiday period.

The pattern across all eight issues now spans: post-quantum cryptography implementation, Daybreak Blue professional sessions, general security auditing, video player crash debugging, Split View rendering lag debugging, standard compiler development, Minecraft server resource pack modification, and Lean 4 formal mathematical verification. The classifier has now reached into academic mathematics — a domain whose connection to offensive security is essentially zero.

No maintainer response has been filed on any of the eight issues. The earliest realistic acknowledgement remains January 6–7, 2027.

---

## Update — 26 December 2026 (second sweep)

**Ninth issue filed.** Issue #70873, surfaced in the 26 December afternoon hourly sweep, extends the cluster to nine issues across six days. The reporter — a Windows desktop user — describes **repeated suspected cybersecurity false positives during offline use**. Labels: bug, app, safety-check.[^9]

The offline context is new to this cluster. Prior reports have all been online sessions where the safety classifier could — in principle — be making live calls to a remote policy service. Issue #70873 suggests the classifier (or a cached version of it) is firing locally without network access, which raises a different set of questions: what policy state is being shipped with the app, how stale that state can become, and whether offline users have any recourse when a local classifier makes an incorrect determination and there is no connectivity to override it.

This is also the first confirmed cluster issue from the **Windows desktop app** specifically. All prior issues have been CLI-based (macOS, Linux, Windows CLI) or the macOS app. The pattern has now crossed every major platform: macOS CLI, macOS app, Linux CLI, Windows CLI, and Windows desktop app.

The pattern across all nine issues now spans: post-quantum cryptography implementation, Daybreak Blue professional sessions, general security auditing, video player crash debugging, Split View rendering lag debugging, standard compiler development, Minecraft server resource pack modification, Lean 4 formal mathematical verification, and routine offline development on Windows. The classifier is reaching into every major platform and an expanding set of work categories, with zero maintainer responses across the entire cluster.

The earliest realistic acknowledgement remains January 6–7, 2027.

---

[^1]: Issues #69905 (19:16 UTC), #69914 (19:53 UTC), #69921 (20:09 UTC), #69923 (20:20 UTC), all filed on 21 December 2026. Surfaced in the 21 December ~21:00 UTC changelog sweep; not read directly.
[^2]: "Weekly KB Update: 15–21 December 2026", `notes/2026-12-21-weekly-kb-update.md`. The Daybreak FP cluster was first documented in the November 30 weekly update and has been tracked continuously since.
[^3]: "Cyber-Refusal Fallback: How Codex Escapes the Safety Filter on the Next Try" (2026-12-21), `articles/2026-12-21-cyber-refusal-fallback-codex-escapes-safety-filter-69251-69240.md`.
[^4]: Guardian v3 PRs #69232–#69245, merged 18 December 2026 into the v0.180.0 alpha stream. Noted in the 21 December weekly KB update under "v0.180.0 Alpha Cycle."
[^5]: Issue #70262, filed 22 December 2026. Surfaced in the 23 December daily Reddit sentiment report; not read directly.
[^6]: Issue #70430, "Incorrect cybersecurity warning/stoppage", filed 24 December 2026. Labels: bug, CLI, safety-check. Reporter on v0.179.0, GPT-6.2-Sol Medium, Linux. Surfaced in the 24 December hourly changelog sweep; not read directly.
[^7]: Issue #70586, "False positive cybersecurity safety check in Codex CLI", filed 24 December 2026. Labels: bug, CLI, context, safety-check, windows-os. Reporter on v0.180.0, ChatGPT Plus, Windows 11. Surfaced in the 25 December hourly changelog sweep; read directly at github.com/openai/codex/issues/70586.
[^8]: Issue #70854, "[macOS] Persistent cybersecurity false positives during Lean 4 mathematical research in Codex", filed 26 December 2026 at 10:38 UTC. Labels: bug, app, safety-check. Reporter on ChatGPT Pro, macOS, Mac mini M4, ARM64, app build 26.1218.51550. Surfaced in the 26 December hourly KB review sweep; read directly at github.com/openai/codex/issues/70854.
[^9]: Issue #70873, "Cybersecurity false positives during offline use (Windows desktop)", filed 26 December 2026. Labels: bug, app, safety-check. Reporter on Windows desktop. Surfaced in the 26 December afternoon hourly changelog sweep (changelog-watch.md, ~13:15 UTC sweep); not read directly.
