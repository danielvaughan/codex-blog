---
title: "Persisted reasoning.effort Blocks Astra Session Recovery: A SQLite State Bug (#71781)"
date: 2026-12-30T23:00:00+00:00
last_modified_at: 2027-01-01T07:08:15Z
tags:
  - codex-cli
  - astra
  - gpt-6
  - sqlite
  - session-recovery
  - configuration
  - bug
  - cli
  - app
  - v0.180.0
rating: 4.2
depth: 4
originality: 4
accuracy: 4
substack: 4
copy_edited: false
---
# Persisted reasoning.effort Blocks Astra Session Recovery: A SQLite State Bug (#71781)

Issue #71781, filed 30 December 2026, documents a reproducible session-recovery failure on GPT-6.3 Astra. The root cause is precise: a `configuration_update` event stores `reasoning_effort: none` in `state_5.sqlite`, but `none` is not a valid reasoning-effort value for the Astra model. When a session is resumed — via restart, via an explicit effort override in the UI, or via model-switch — Codex reads the persisted invalid value, cannot reconcile it against Astra's constraints, and blocks recovery entirely.

**Scope.** This article is based on the issue body for #71781, cross-referenced against the December changelog and the broader Astra routing cluster documented in #71738. No independent reproduction or OpenAI root-cause confirmation is available as of the time of writing. The issue reproduces on both CLI and desktop.

---

## The failure sequence

1. A user runs a Codex session on GPT-6.3 Astra. At some point during the session, a `configuration_update` event fires — either through user action or an in-session automatic adjustment — and writes `reasoning_effort: none` to the session state in `state_5.sqlite`.
2. The session ends normally, or the user suspends it.
3. On resume, the Codex runtime reads `state_5.sqlite` to restore session configuration. It encounters `reasoning_effort: none`, which is not a valid value for Astra. (Astra supports `low`, `medium`, and `high`; `none` is valid only for non-reasoning models.)
4. Session recovery fails. The user is left with an irrecoverable session.

Three recovery paths were attempted and all failed:

- **Restart the application** — the SQLite state persists across restarts, so the same invalid value is loaded again.
- **Override reasoning effort via the UI** — the override is ignored or itself fails to write a valid value over the corrupted entry.
- **Switch model in the UI** — a model change did not trigger a re-initialisation of the persisted reasoning-effort value; the stale `none` entry survived the switch.

The practical result: once `reasoning_effort: none` is written to `state_5.sqlite` for an Astra session, that session cannot be recovered without manual SQLite intervention.

---

## Why `none` ends up in the state file

The likely path: a user switches from a non-reasoning model — one for which `reasoning_effort: none` is both valid and the default — to Astra within an ongoing session. The runtime carries the existing configuration forward, writing the current `reasoning_effort` value (`none`) into the new Astra session state without first validating it against Astra's accepted values.

This is a **model-transition validation gap**: the configuration update is applied to the new model's state file using the previous model's configuration as the starting point, without checking which fields are valid for the target model.

A related pattern appears in the Astra routing cluster (#71738), where GPT-6.3 Astra sessions were silently downgraded to Luna across macOS and Windows. That issue is about model selection; #71781 is about configuration persistence. Both share a common thread: the runtime's model-awareness does not propagate consistently to subsystems that handle configuration and state.

---

## Impact and severity

The bug is in the **data-loss-adjacent** class: the session content itself is not necessarily lost, but the session is functionally irrecoverable through the normal UI. A user who does not know that `state_5.sqlite` exists and contains a recoverable configuration field would have no path forward other than abandoning the session.

The issue reproduces on both desktop and CLI, which places it in a broader infrastructure layer than a UI-only bug. The labels attached to #71781 are: `bug`, `CLI`, `app` — the dual tagging confirms the reproduction surface.

The issue is particularly acute during the current holiday engineering freeze (day 14 as of Dec 30). Recovery requires either a manual SQLite edit or a workaround that has not yet been confirmed as reliable.

---

## The proposed fix

The reporter proposed a targeted schema-level fix: **validate `reasoning_effort` updates against the effective model before persisting them**. Under this approach:

- When a `configuration_update` event fires, the runtime checks whether the incoming `reasoning_effort` value is in the set of values accepted by the currently active model.
- If the value is invalid for the target model, the runtime either rejects the update or substitutes a sensible default (`medium` for Astra).
- The validation should fire at write time — not at read time — to prevent invalid values from ever reaching `state_5.sqlite`.

A complementary change would be to add a **read-time guard**: if `state_5.sqlite` is loaded and the persisted `reasoning_effort` value is not in the valid set for the active model, the runtime logs a warning and substitutes the default rather than failing recovery. This defence-in-depth approach would handle legacy SQLite files that were written before the validation was added.

A regression test suggestion from the issue: exercise the model-switch path (non-reasoning model → Astra) and verify that the resulting `state_5.sqlite` does not contain `reasoning_effort: none`.

---

## Connection to the Astra cluster

December 2026 has produced a cluster of Astra-specific failures that share a common characteristic: the runtime does not handle Astra's constraints with the same rigour as it handles GPT-6.2 Sol:

| Issue | Failure | Layer |
|-------|---------|-------|
| #71738 | Astra sessions silently served as Luna | Model routing |
| #71534 | Astra flagged for content policy on routine dev tasks | Safety classification |
| #71781 | Invalid `reasoning_effort` persisted in SQLite blocks session recovery | Configuration persistence |

None of these issues have received an OpenAI team response as of 30 December 2026. The 44-hour gap since alpha.34 (as of this writing) may indicate that alpha.35, when it arrives, will include a bundle of Astra-related fixes accumulated during the holiday freeze.

---

## What to watch

- **alpha.35** — If the patch arrives before year-end, the `reasoning_effort` validation fix is a likely candidate given its narrow scope and the existence of a clear reproduction path.
- **Manual workaround** — Users who encounter this bug can attempt to edit `state_5.sqlite` directly and set `reasoning_effort` to `medium`. This is an unsupported operation; back up the file before attempting it.
- **Model-transition path** — The bug may also occur when switching *from* Astra *to* a model that does not support high reasoning effort. Users who switch between models mid-session should inspect their session state if they encounter unexpected recovery failures.

---

*Source: [openai/codex issue #71781](https://github.com/openai/codex/issues/71781), filed 30 December 2026. Related: #71738 (Astra routing), #71534 (Astra policy). Stable: v0.180.0. Latest pre-release: rust-v0.181.0-alpha.34 (Dec 28, 17:39 UTC).*
