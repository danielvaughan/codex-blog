---
title: "The Web Search Tax: Why Codex Takes 20 Minutes to Recover"
date: 2026-12-21T15:00:00+00:00
last_modified_at: 2026-12-24T11:38:52Z
tags:
  - codex-cli
  - web-search
  - reconnect
  - reliability
  - latency
  - v0.179.0
  - community-report
copy_edited: true
---
# The Web Search Tax: Why Codex Takes 20 Minutes to Recover

GitHub issue #69075, filed on the morning of December 18 2026, describes a failure mode that is both specific and reproducible: after a Codex web search completes, the chat session enters a reconnection loop — five consecutive reconnect attempts — and does not recover for more than twenty minutes.[^1] The search result is delivered eventually. The twenty-minute wait is the cost of obtaining it.

**Scope.** This article is based on the issue summary as captured in the December 18 changelog sweep. I did not read issue #69075 directly, did not reproduce the described behaviour, and cannot confirm the platform, search query type, reproduction frequency, or whether the issue was filed against v0.179.0 stable or an earlier version. All mechanistic claims are labelled as inference where the basis is interpretive rather than directly stated.

## What the issue describes

The core behaviour is a reconnect loop. After web search completes — the search engine returns a result, Codex processes it — the session does not seamlessly resume. Instead, the chat layer attempts to reconnect to the backend: five attempts, each presumably waiting out a timeout before retrying, with the session blocked throughout.

The twenty-plus-minute block is the sum of these attempts. Five reconnects at four-to-five minutes each produces the reported duration. During that window, the user cannot submit prompts, cannot view partial results, and cannot determine from within the application whether the session will recover or whether a manual restart is necessary.[^2]

The result does arrive. The issue is not that web search is broken in the sense of returning nothing. It is that the post-search reconnection is broken — the handoff from "search complete" back to "ready for input" fails in a way that the system eventually recovers from, but only after an interval long enough to destroy the working context of a productive session.

## Why reconnection follows a web search

Codex's web search is not a simple fetch. It involves at minimum: issuing a search query through a configured provider, receiving and processing the result, potentially following links or summarising content, and injecting the result into the conversation context before passing control back to the main conversation loop.

The reconnection step is not part of the search itself. It is part of the handoff — the moment when the search tool call completes and the session needs to re-establish the main conversation channel. In a well-functioning session, that handoff is invisible: the tool call result is returned to the model, the model resumes, and the user sees the follow-up response within a few seconds.

The failure described in #69075 suggests that the handoff is failing to signal completion cleanly. The session's backend connection is in a state — after the search tool call returns — that the client interprets as disconnected. Rather than receiving a "search complete, model resuming" signal, the client receives a disconnect or timeout, initiates a reconnect, and enters the retry loop.[^3]

This is a structural inference from the described symptoms. The word "reconnects 5/5" in the issue summary implies a fixed retry count — the system attempts reconnection exactly five times before either recovering or giving up. Whether the fifth attempt succeeds because the backend connection has actually stabilised by then, or because the reconnect loop exhausts its budget and falls back to a cold session resume, is not specified.

## The capacity crisis context

The December 18 changelog sweep that surfaces #69075 also documents ongoing capacity-related issues: model availability gaps, Astra capacity pressure, and the billing drain cluster.[^4] The reconnection failure after web search could be a consequence of capacity pressure rather than a bug in the reconnection logic per se.

If the OpenAI API endpoint that serves the post-search response is under load, the backend connection may genuinely drop before the response is delivered. The client's reconnect logic would then be functioning correctly — it is reconnecting because the connection was lost — but the root cause would be server-side load rather than a client-side protocol failure. Under this interpretation, the fix is on the capacity side, not the reconnection-loop side, and the issue would resolve automatically if the load pressure subsides.

The alternative interpretation — that the reconnection loop is a client-side bug introduced in v0.179.0 — is equally consistent with the timing of the report. v0.179.0 shipped on December 17 at 22:51 UTC; the December 18 morning sweep that surfaces #69075 runs approximately nine hours later. That is a plausible window for early-adopter reports of a regression introduced in the new stable.[^5]

The two interpretations are not mutually exclusive. A latent reconnection bug that fires rarely in normal load conditions could become reliably reproducible under the capacity pressure that characterised the December 2026 period.

## The twenty-minute figure

Twenty minutes is a specific claim. It is not "a long time" or "several minutes" — it is a precise duration that implies the reporter measured or estimated it. Five reconnect attempts of roughly four minutes each is consistent with a standard exponential backoff capped at four or five minutes per attempt, which is a common reconnection strategy.

The specificity matters because it affects how users recognise the failure. A user who submits a web search prompt and sees no response for two or three minutes might reasonably assume the search is in progress. A user who waits five or ten minutes might begin to wonder whether the session has stalled. A user who waits twenty-plus minutes is either very patient or has not yet correlated the stall with the web search that preceded it.

If the reconnection loop is not surfaced as a visible indicator in the TUI — if the user sees only "waiting" rather than "reconnecting (1/5)" — the twenty-minute block is effectively invisible from inside the session. The user cannot distinguish it from a slow search, a slow model response, or a network problem on their end.

## Practical implications

**Avoid web search in long or high-value sessions until the issue is tracked.** If the reconnection failure is reproducible — the issue says "reconnects 5/5 and takes 20+ minutes," implying a consistent failure rather than an intermittent one — submitting a web search prompt in a session where losing twenty minutes is costly is inadvisable until a fix ships. Reserve web search for sessions that can absorb the potential wait.

**Use a manual timeout as a heuristic.** If a web search result has not appeared within five minutes of the prompt, it is likely in the reconnection loop rather than still searching. At that point, force-quitting the session and resuming on a fresh connection is faster than waiting out the remaining reconnect attempts. Resuming a session does preserve context in v0.179.0, though the macOS ARM64 notarization issue in the same release may complicate session resumption on Apple Silicon.[^6]

**Keep web search sessions separate from deep coding sessions.** The twenty-minute block is most disruptive when it interrupts a session with significant accumulated context — a long coding task, an in-progress code review, an agentic workflow with active state. Using a separate session for research and web search, then bringing results back to the main session manually, isolates the reconnection risk.

**Watch for a v0.179.1 patch.** The December 21 weekly KB update lists v0.179.1 as a P1 watch item for the following week, alongside v0.180.0 stable.[^7] A patch addressing the macOS ARM64 notarization failure, the OAuth token_revoked loop, and the billing regressions introduced in v0.179.0 is anticipated. If the web search reconnection failure is confirmed as a v0.179.0 regression rather than a capacity-side issue, it would be a natural candidate for the same patch.

## A note on web search and the billing cluster

Issue #69075 was filed in the same morning sweep that surfaces the app-server cold-start issues (#69071, #69073) and within twenty-four hours of the first quantified cold-start billing report (#69340).[^8] The overlap is worth noting.

If a web search prompt that enters the reconnection loop also produces billable operations during the twenty-minute wait — if each reconnect attempt contacts the billing layer, or if the interrupted session is metered for the duration of the stall — then the web search reconnection failure is not purely a latency problem. It may also be a billing problem: a user who submits a web search prompt and waits twenty minutes pays for twenty minutes of session time plus any model calls made during the reconnect loop, in exchange for a result that should have arrived in under a minute.

This is structural inference. The issue description does not mention billing, and the allowance drain cluster focuses on different failure modes. But the intersection of a twenty-minute blocked session with the December billing regression period makes it a reasonable watch item for users who are monitoring their allowance consumption carefully.

## Status

As of December 21 2026, issue #69075 appears in the article backlog as an unwritten story and in the changelog sweep as an open issue with no recorded maintainer response. The December 21 weekly KB update does not list it in the confirmed fixed issues for the v0.180.0 alpha cycle. Its status going into the Christmas and New Year period is: open, unacknowledged, and directly affecting any user who relies on web search in their standard Codex workflow.

---

[^1]: GitHub issue #69075 (December 18 2026): Codex chat reconnects 5/5 and takes 20+ minutes after web search completes. Surfaced in the December 18 changelog sweep; not read directly.
[^2]: The five-reconnect limit and the twenty-plus-minute duration are as described in the issue summary in `notes/changelog-watch.md`. Duration is interpreted as approximately five consecutive reconnection attempts each consuming four-to-five minutes.
[^3]: Structural inference from the issue description and the Codex app-server architecture as documented in earlier KB material. Not stated in the issue.
[^4]: December 18 changelog sweep: model availability gaps (#69066, #69065, #69060), billing drain reports (#69180, #69179, #69172). Documented in `notes/changelog-watch.md`.
[^5]: Codex v0.179.0 stable shipped December 17 2026 at 22:51 UTC. See `articles/2026-12-18-codex-v0179-stable-sidebar-toggle-vim-copy-sandbox-retry-approval-cloud-pins.md`.
[^6]: v0.179.0 macOS ARM64 notarization failure: issue #69547, December 20 2026. Documented in `notes/2026-12-21-weekly-kb-update.md` section 7.
[^7]: December 21 weekly KB update watch list: v0.179.1 patch and v0.180.0 stable listed as P1. See `notes/2026-12-21-weekly-kb-update.md`.
[^8]: GitHub issue #69340 (December 19 2026): cold-start billing anomaly. GitHub issues #69071 and #69073 (December 18 2026): app-server cold-start stall. See `articles/2026-12-21-codex-cold-start-tax-allowance-drain-before-first-prompt-69340.md` and `articles/2026-12-21-app-server-cold-start-codex-stalls-at-hello-69071-69073.md`.
