---
title: "History and Notes in Daybreak: Persistent Context Outside the Token Budget, Coming in v0.180.0"
date: 2026-12-22T10:00:00+00:00
last_modified_at: 2026-12-25T11:06:37Z
tags:
  - codex-cli
  - v0.180.0
  - daybreak
  - history
  - notes
  - persistent-memory
  - context-window
  - token-budget
  - community-report
copy_edited: true
---
# History and Notes in Daybreak: Persistent Context Outside the Token Budget, Coming in v0.180.0

Three pull requests merged into the Codex CLI main branch on 22 December 2026 add History and Notes as independently configurable settings inside Daybreak, the AI-assisted mode that handles long-running and autonomous tasks.[^1] The change is significant because, until now, persistent context in Daybreak has been tied to the token-budget controls — compact or trim the context window and you lose the Notes the model was relying on. That coupling is being broken.

**Scope.** This article is based on the three PR titles as summarised in the 22 December ~09:30 UTC changelog sweep. The PR diffs were not read directly. All behaviour below is inferred from the PR titles and their sequencing; none has been confirmed by running the software. Current stable is v0.179.0 (Dec 17). v0.180.0 has not yet shipped; the pre-release head was rust-v0.180.0-alpha.23 at 07:21 UTC on 22 December.

## What the three PRs do

The three merges arrived in quick succession on the morning of 22 December.

**PR #70013 — Add independent History, Notes, and preload settings to Daybreak.**
This PR introduces the settings themselves. History controls whether Daybreak carries prior conversation turns into the next turn. Notes is a separately managed block of persistent context — think of it as a scratchpad the model can read and write independently of the conversation thread. Preload is a related concept, likely controlling what gets loaded into context at session start. All three are now independently togglable in the Daybreak settings panel.

**PR #70026 — Honor History/Notes settings independently of token-budget controls.**
This is the structural change. Previously, compaction or token-budget trimming could remove Notes content along with older turns. This PR ensures that the History and Notes toggles are respected regardless of what the token-budget controls do. If Notes is on, the model keeps its Notes even if the context is aggressively compacted. The two subsystems no longer share a control path.

**PR #70036 — Keep context-window hints current as History/Notes content changes.**
A housekeeping PR that ensures the model always has an accurate picture of how much of the context window is consumed as History and Notes content grows or shrinks. Without this, the model could make poor decisions about compaction or truncation based on a stale token count.

## Why this matters

Daybreak sessions can run for minutes or hours, spanning many turns. The model builds up Notes as it works — partial results, decisions taken, resources identified — and those Notes are what allow it to resume coherently if interrupted or to carry context from one task phase to the next.

The existing coupling between Notes and the token-budget controls created a sharp failure mode: a Daybreak session that was running long would eventually trigger compaction, and compaction could silently remove the Notes the model needed to continue. The result was a session that looked alive but had quietly forgotten its own context. Users who noticed this typically saw the model re-asking questions it had already answered, or re-attempting steps it had already completed.

Separating the controls removes this failure mode. Notes can now survive any amount of token-budget pressure. History — older conversation turns — can still be trimmed by token-budget controls if the user has configured them that way, but that is now a separate decision from what happens to Notes.

## Likely v0.180.0 headline feature

The three-PR cluster, arriving together and all targeting the same Daybreak subsystem, is consistent with an intentional feature landing ahead of a stable release. v0.180.0 is currently at alpha.23 — 23 pre-release builds in this cycle, the highest sustained cadence observed for this version — and a stable release is likely within hours or days of this article.

If that is the case, History and Notes in Daybreak will be the headline feature of v0.180.0: the first version of Codex CLI where autonomous sessions can maintain persistent, compaction-safe context natively, without requiring users to manage Notes files outside the tool.

## What to watch

- v0.180.0 stable release notes: will likely name History/Notes as a named feature with configuration documentation.
- The Daybreak settings panel in v0.180.0: look for a Notes toggle and a History toggle, separate from the token-budget slider.
- Edge case: how preload interacts with cold-start quota drain (#69340). If preload loads Notes into context at session start, and cold-start is draining allowance before the first user message, a large Notes block could amplify the drain.

---

[^1]: PR #70013 (Add independent History, Notes, and preload settings to Daybreak), PR #70026 (Honor History/Notes settings independently of token-budget controls), and PR #70036 (Keep context-window hints current as History/Notes content changes) — all merged 22 December 2026, as summarised in the internal changelog sweep at ~09:30 UTC.
