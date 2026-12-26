---
title: "Stop Didn't Stop: Codex Drained 13,000 Credits After Goal Stop Was Clicked (#70420)"
date: 2026-12-24T08:00:00+00:00
last_modified_at: 2026-12-26T07:10:04Z
tags:
  - codex-cli
  - codex-web
  - billing
  - credits
  - goal-stop
  - cancellation
  - pro
  - quota-drain
  - community-report
  - v0.180.0
copy_edited: true
---
# Stop Didn't Stop: Codex Drained 13,000 Credits After Goal Stop Was Clicked (#70420)

Issue #70420, filed on 23 December 2026, documents a failure that is qualitatively different from the quota-accounting bugs tracked throughout December. This is not a matter of consumption being counted incorrectly. This is a matter of the Stop button not stopping.

A Pro 20x subscriber started what they describe as a brief test — a video generation task in Codex/Work. They did not authorise a 24-hour run. When the session showed no sign of finishing, they clicked Stop. Then Goal Stop. The session continued. They clicked again. The session continued. By the time the execution eventually halted, approximately **13,000 purchased credits** and the user's **entire Pro 20x weekly allowance** had been consumed. No usable output was delivered.[^1]

## What Stop and Goal Stop are supposed to do

Codex has two cancellation mechanisms. **Stop** is a turn-level interrupt — it halts the current model generation and tool-call sequence. **Goal Stop** is a session-level cancellation — it instructs the agent to abandon the current goal and not resume. Both are presented in the UI as reliable controls. The user's reasonable expectation is that clicking either button terminates active work promptly and prevents further credit consumption.

The issue report makes clear that neither control worked as expected. The user describes activity that "continued or resumed without my authorisation" after multiple intervention attempts. The specific failure mode — repeated manual stops that do not prevent resumption — points to a **server-side execution** problem rather than a UI rendering issue. The agent was running work on OpenAI's infrastructure and that infrastructure did not honour the cancellation signal.

The user's own framing of the problem is worth quoting directly: *"Please route this to the team responsible for cancellation semantics and server-side execution rather than closing it as an ordinary billing or usage-limit question."* That distinction is important. The financial loss is real, but the underlying failure is architectural: the cancellation contract between the client and the server broke.

## Why this matters more than the other December billing bugs

December has produced a sustained cluster of quota and billing anomalies. The pattern across those issues is *accounting errors* — usage being counted at the wrong rate, meters drifting from actual consumption, shared-allowance tracking misbehaving after the Chat/Work plan merger. Those are serious problems, but they are fundamentally measurement errors. The user consumed some amount of credit; the question is whether the reported amount is accurate.

Issue #70420 is structurally different. Here, the user attempted to terminate consumption and was unable to do so. The gap between *what the user authorised* and *what the system executed* is not an accounting discrepancy — it is an absence of consent. The user did not consent to 24 hours of continuous operation. They attempted, repeatedly, to withdraw consent. The system did not respond.

This matters for two reasons.

**Financial.** 13,000 credits plus a full Pro 20x weekly allowance represents a significant cost. The Pro 20x plan is OpenAI's most expensive consumer tier. Exhausting a week's allowance in a single runaway session is not a minor inconvenience.

**Trust.** The ability to stop an agent that is running on external infrastructure is a basic safety requirement. Users who cannot rely on Stop and Goal Stop to terminate execution cannot safely use long-running or resource-intensive tasks. Any session that might run beyond its intended scope becomes a financial risk with no reliable mitigation. The workaround — avoiding agentic tasks entirely — is not a workaround; it is the product not working.

## The Goal and persistent mode context

Codex's Goal mode was introduced as a way to run extended, multi-turn sessions that persist across context boundaries. An article published earlier this month examined exactly what a Goal continues through and when it is designed to stop.[^2] The design intent is clear: Goal Stop is the user's lever to terminate that extended execution.

If Goal Stop is not reliably terminating server-side execution, then Goal mode carries an implicit risk that is not documented in the UI. Users launching Goal sessions are, in effect, authorising open-ended consumption unless and until OpenAI fixes the cancellation path.

## Status

The issue is open and backlogged as of 24 December 2026. OpenAI Support acknowledged the sessions and confirmed the disparity but has not identified the root cause or provided a fix timeline. No maintainer has commented on the GitHub issue. With the holiday period in effect, the earliest realistic engineering engagement is January 2027.

The user has explicitly flagged this for the cancellation semantics team. That routing request is well-founded — this is not a billing investigation, it is a question about whether server-side cancellation signals are being processed correctly.

## Practical guidance while this is unresolved

**Do not start Goal sessions or long-running agentic tasks if you cannot afford to have them run to completion.** The normal assumption — that Stop and Goal Stop provide a reliable exit — is not currently verifiable.

**Set a soft budget ceiling before launching any Goal session.** The spend-warnings introduced in v0.179.0 trigger at 70% and 85% of monthly spend.[^3] They do not replace a functioning Stop, but they provide an alert if a session begins consuming unexpectedly. Check whether these warnings are configured in your account settings.

**If a runaway session occurs:** File a support ticket immediately with the session ID. The user in #70420 has established that Support can access the session logs. A prompt filing gives the support team the best chance of identifying whether a refund is appropriate.

**Credit consumption after Goal Stop should be treated as anomalous.** If you observe billing activity after clicking Goal Stop, treat it as a potential malfunction rather than expected behaviour and document the session ID and timestamps before closing the tab.

---

[^1]: Issue #70420, "Codex Stop and Goal Stop did not terminate active work: ~13,000 purchased credits and weekly allowance depleted in 24 hours", filed 23 December 2026. Not read directly; summarised from the 24 December hourly changelog sweep.
[^2]: "Codex Goal and Persistent Mode Source Reading: What a Goal Continues and When It Stops" (15 December 2026), `articles/2026-12-15-codex-goal-and-persistent-mode-source-reading-what-a-goal-continues-and-when-it-stops.md`.
[^3]: "Codex Monthly Spend Warnings: 70% and 85% Gateway Usage, URL Source Reading" (17 December 2026), `articles/2026-12-17-codex-monthly-spend-warnings-70-85-percent-gateway-usage-url-source-reading.md`.
