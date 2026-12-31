---
title: "Silent Data Loss: Local Compaction Drops Your Second Message When the First Starts With the Summary Header (#71666)"
date: 2026-12-31T07:30:00+00:00
last_modified_at: 2026-12-31T13:04:58Z
copy_edited: true
tags:
  - codex-cli
  - compaction
  - data-loss
  - rust
  - compact-rs
  - bug
  - cli
  - v0.180.0
rating: 4.5
depth: 5
originality: 4
accuracy: 5
substack: 4
---
# Silent Data Loss: Local Compaction Drops Your Second Message When the First Starts With the Summary Header (#71666)

Issue #71666, filed 30 December 2026, documents a reproducible data-loss class bug in the Codex CLI's local compaction logic. When a user sends a two-part message — pasting an earlier Codex handoff as the first text input and appending a correction or update as the second — the second input is silently dropped if the pasted text begins with the exact 400-byte summary header that Codex itself generates. The correction never reaches the model. The session continues with stale context, and the user has no indication that anything was discarded.

**Scope.** This article is based on the full issue body for #71666, which includes a minimal reproduction test, a root-cause analysis pointing to `compact.rs` lines 685–687, and a proposed fix. The issue reproduces on codex-cli v0.180.0 (stable) and v0.180.0-alpha.5.1 on macOS 27.2.1 arm64 running app-server over stdio. No OpenAI team response or fix confirmation is available as of 31 December 2026.

---

## What goes wrong

The scenario that triggers the bug is a common one in multi-session Codex workflows: a user finishes a session, saves the compacted handoff for continuity, then opens a new session, pastes the handoff as context, and appends a correction or update in the same user turn. In Codex, a single user turn can contain multiple text inputs — the pasted handoff and the correction are sent together as a `[{type: "text", text: "..."}, {type: "text", text: "..."}]` array within one `turn/start`.

Here is what happens in the compaction layer:

1. The two text inputs are **concatenated without delimiters** to form a single string for analysis.
2. The compaction logic calls `is_summary_message()` on the concatenated string.
3. `is_summary_message()` tests whether the string starts with `SUMMARY_PREFIX + "\n"` — the exact 400-byte header Codex prepends to every generated summary.
4. The pasted handoff begins with this exact sequence (it *is* a Codex summary). The test returns `true`.
5. The compaction logic classifies the entire concatenated content as a **generated summary** and filters it out during message retention.
6. The user's correction — the second text input — is gone. It was never transmitted to the model.

The session proceeds as if the user had sent nothing meaningful. The model works from the previous compacted state without the correction the user appended.

---

## The root cause in `compact.rs`

The reporter traced the fault to three lines in `codex-rs/core/src/compact.rs`:

```rust
// compact.rs, lines 685–687 (approximate)
fn is_summary_message(message: &str) -> bool {
    message.starts_with(format!("{SUMMARY_PREFIX}\n"))
}
```

`SUMMARY_PREFIX` is a fixed 399-byte template string — the structured header Codex writes at the top of every summary it generates. The check is a prefix test on the **concatenated** text of all inputs within a turn.

The flaw is a **false-positive provenance test**: the function treats any user message that begins with the summary header as *being* a summary, when in fact it may be user-pasted content that happens to start with that text. Because summaries are deterministic templates, any user who pastes back a previous Codex summary will trigger the false positive.

The reporter confirmed the boundary precisely with a test matrix:

| Scenario | First input (A) present | Second input (B + correction) present |
|----------|------------------------|---------------------------------------|
| Exact header, two inputs in same turn | 2/2 | 0/2 |
| One character changed in header, two inputs | 2/2 | 2/2 |
| Exact header, correction in separate turn | 1/1 | 1/1 |

The last row is the workaround: sending the correction as a separate turn avoids concatenation and prevents the false positive. But users are not aware of this constraint, and the failure is invisible — there is no warning, no error, no model response indicating that input was discarded.

---

## Three affected functions

The false positive cascades through several functions in `compact.rs`:

- **`is_summary_message()`** — the direct source of the false positive; returns `true` for any user message beginning with the summary prefix.
- **`is_user_turn_boundary()`** — uses `is_summary_message()` to determine turn boundaries during compaction; a false positive here can cause the entire turn to be misclassified.
- **`is_real_user_or_agent_message()`** — also downstream of the provenance check; a summary-classified message is filtered from the set of "real" messages retained after compaction.

The core error propagates through the message retention pipeline. Any message that `is_summary_message()` returns `true` for is treated as infrastructure content — a generated artefact — rather than live user input. The correction is simply never forwarded.

---

## Why this is data-loss class

The bug meets the definition of a data-loss class issue because:

1. **The user's input is discarded** without acknowledgement, error, or any way to recover it from within the session.
2. **The session state is silently wrong**: the model proceeds without the correction the user sent, potentially producing work that contradicts or ignores the user's most recent intent.
3. **The trigger is invisible**: the bug fires based on the internal structure of the compacted summary, which is an implementation detail users are not expected to know.
4. **The workaround is non-obvious**: a user who does not know the internal compaction rules has no reason to split the pasted handoff and the correction into separate turns.

The practical impact scales with workflow length. In long-running Codex sessions where users frequently pass summaries between contexts — a common pattern in the agentic development workflows the KB covers — a silently-dropped correction can cause hours of downstream work to diverge from the user's actual intent.

---

## The proposed fix

The reporter proposed replacing the prefix-matching provenance test with a metadata-based one, using the `content_item_kinds` field that Codex already uses elsewhere to tag compaction summaries:

```rust
// Preferred: use provenance metadata where available
fn is_summary_message(message: &str, content_kind: Option<&str>) -> bool {
    if let Some(kind) = content_kind {
        return kind == "compaction.summary";
    }
    // Fallback for older histories without metadata
    message.starts_with(format!("{SUMMARY_PREFIX}\n"))
}
```

Under this approach:

- For messages that carry `content_item_kinds: "compaction.summary"`, the classification is based on the metadata tag — which is accurate by construction, since the runtime writes it at generation time.
- For older session histories that predate the metadata field, the prefix check is used as a fallback, preserving backward compatibility.

The key property of the fix is that **user-pasted content never carries the metadata tag**, even if its text begins with the summary prefix. The false positive cannot occur for new messages.

A regression test was also suggested: reproduce the two-input turn scenario where the first input begins with the exact summary header, and verify that both inputs reach the model's request payload.

---

## Workarounds (until a fix ships)

Three workarounds were confirmed by the reporter:

1. **Send the correction as a separate turn.** Instead of pasting the handoff and appending the correction in the same turn, send them as two consecutive messages. The compaction logic processes each turn independently; splitting the inputs prevents concatenation and the false positive.

2. **Quote the pasted handoff.** Prefix the pasted summary with a `>` character. This breaks the prefix match — `is_summary_message()` tests for `SUMMARY_PREFIX` at position zero; a leading `>` shifts the match to position 1, and the test returns `false`.

3. **Insert a line break before the pasted content.** A blank line prepended to the handoff similarly prevents the prefix match.

Of these, the separate-turn approach is the most reliable because it does not depend on the internal structure of `SUMMARY_PREFIX` remaining stable across CLI versions. If the prefix ever changes, options 2 and 3 would need to be re-evaluated.

---

## Connection to the broader compaction cluster

Issue #71666 is not an isolated compaction edge case. December 2026 has produced several compaction-related issues:

| Issue | Failure | Severity |
|-------|---------|----------|
| #71608 | `ContextWindowExceeded` recovery removes only one item per round-trip; large contexts require many API calls | Performance |
| #71666 | Two-part user turn silently loses second input if first starts with summary header | Data loss |
| #71667 | App-server resumes paused messages after their context turn is reverted | Ordering / correctness |

The pattern across all three: the compaction and context-management subsystems have edge cases around multi-part turns, turn boundaries, and content provenance that were not fully covered by existing tests. The proposed fix for #71666 — provenance metadata over prefix matching — is consistent with a broader hardening direction: use structured metadata wherever it exists, and treat prefix matching as a last-resort fallback.

---

## What to watch

- **alpha.35** — The fix is narrow in scope and low risk. If OpenAI's team addresses it during or after the holiday freeze, it is a strong candidate for the next alpha drop.
- **Multi-session handoff patterns** — Users who routinely paste Codex summaries back as context should adopt the separate-turn workaround now. The bug is silent; there is no way to detect after the fact whether a correction was dropped.
- **Metadata adoption** — The `content_item_kinds` field is already in the codebase. Wider adoption of provenance metadata across compaction subsystems would close the entire class of prefix-matching false positives.

---

*Source: [openai/codex issue #71666](https://github.com/openai/codex/issues/71666), filed 30 December 2026 00:42 UTC. Related: #71608 (compaction round-trips), #71667 (paused message resumption). Stable: v0.180.0. Latest pre-release: rust-v0.181.0-alpha.34 (Dec 28, 17:39 UTC). Holiday engineering freeze — Day 15.*
