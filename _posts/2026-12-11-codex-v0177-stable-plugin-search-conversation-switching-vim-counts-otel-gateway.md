---
title: "Codex CLI v0.177.0 Stable: Plugin Search, Conversation Switching, Vim Counts, and OTel Gateway"
date: 2026-12-11T01:00:00+00:00
last_modified_at: 2026-12-25T10:27:01Z
tags:
  - codex-cli
  - v0.177.0
  - release-notes
  - plugins
  - vim
  - tui
  - observability
  - opentelemetry
  - cloud
copy_edited: true
---
# Codex CLI v0.177.0 Stable: Plugin Search, Conversation Switching, Vim Counts, and OTel Gateway

**Release date:** 11 December 2026, 00:32 UTC
**Version:** rust-v0.177.0 stable
**Previous stable:** rust-v0.176.0 (10 December 2026, 19:52 UTC)
**Note:** v0.176.0 and v0.177.0 carry a known SIGILL regression on pre-Haswell / non-BMI2 x86-64 CPUs (Sandy Bridge, Ivy Bridge — these CPUs have AVX but lack BMI2/SHLX). Users on those CPUs should upgrade to v0.177.1 or later immediately (fix confirmed in rust-v0.177.1, released 11 December 2026, 05:52 UTC).

---

Codex CLI v0.177.0 reached stable on 11 December 2026, less than five hours after v0.176.0 — an unusually short stable-to-stable window driven by an urgent CPU-compatibility regression in v0.176.0 and a cluster of UX improvements already staged in the alpha queue. The release ships plugin discovery via `/plugins` in Cloud threads, the ability to switch between conversations and Command Center tasks without losing live output, Vim numeric count support, automation review cards in Dot conversations, and OpenTelemetry export through a managed gateway.

This article covers the user-facing changes in v0.177.0 stable. For background on the SIGILL regression, see the notes below on v0.176.0.

---

## New Features

### Plugin Search in Cloud — `/plugins` and Mention Autocomplete

Cloud threads now support searching installed ChatGPT plugins with the `/plugins` command. After finding a plugin, you can mention it directly in a prompt via autocomplete (PRs #66558, #66567, #66589).

This closes the discovery gap: previously, you had to know the exact plugin name to invoke it. With `/plugins`, you can browse installed plugins and pipe the right one into a conversation without leaving the TUI. Plugin mentions are also preserved when recalling or resubmitting previous prompts (#66559), so iterating on a prompt that referenced a plugin no longer drops the reference.

### Conversation and Task Switching Without Losing Context

You can now switch between conversations, side chats, and Command Center tasks while keeping live output and editor state intact (PRs #66555, #66565, #66586, #66599).

Previously, navigating away from an active conversation while output was streaming would cause the stream to detach from the view. In v0.177.0, the TUI preserves the live output buffer and editor state across navigation — you can jump to a side chat, check a Command Center task, and return to find your in-progress output exactly where you left it.

### Vim Mode Numeric Counts and New Bindings

Vim mode now supports numeric count prefixes for motion and edit commands: `3w` (move forward three words), `2dd` (delete two lines), and so on (PR #66562). Three new bindings are also added: `P` (paste before cursor), `X` (delete character before cursor), and `S` (substitute line) (PR #66588).

These are standard Vim primitives that have been absent from the TUI's Vim emulation until now. Users who rely on count-prefixed motions for efficiency will notice an immediate improvement.

### Automation Review Cards and Task Statuses in Dot Conversations

Automation review cards and task statuses now appear inside Dot conversations (PR #66536). Dot is Codex's ambient-notification surface for background tasks; this change surfaces structured review requests and task state directly in the conversation thread rather than requiring a switch to the Command Center.

For teams running automated review workflows (Guardian, approval policies), this means reviewers can see and act on pending reviews without navigating away from their current conversation context.

### OpenTelemetry Export Through Managed Gateway

Codex can now export OpenTelemetry signals (traces, metrics, logs) through the managed gateway using existing credentials (PR #66513). This extends the credential-forwarding work from recent releases to observability signals — you no longer need a separate OTel credential configuration if your team already has gateway credentials set up.

Related gateway work also merged in this cycle:

- **#66999** — actionable spend-limit errors from the gateway (instead of generic failures)
- **#66973** — forward OpenAI credentials through authenticated gateways
- **#66968** — broker file-based credentials through the HTTPS proxy
- **#66987** — file credential placeholders in Bearer/Basic auth

---

## Fixes

| Issue | Fix |
|-------|-----|
| Steering messages sent during auto-compaction lost | Now delivered to the next request (#66531) |
| Plugin mentions dropped on prompt recall/resubmit | Now preserved (#66559) |
| Project instructions had insufficient load time | Five minutes now allocated (#66604) |
| Hook-controlled shell/patch arguments leaked into model metadata | No longer included (#66517) |
| Sandbox metadata protections dropped on worker resume | Protections now retained (#66576) |
| OpenBSD clipboard broken | Fixed (#66545) |

---

## v0.176.0 SIGILL Regression — What You Need to Know

v0.176.0 (released 10 December 2026, 19:52 UTC) introduced a SIGILL crash on x86-64 CPUs that pre-date Haswell — specifically CPUs that lack BMI2/SHLX support. Sandy Bridge and Ivy Bridge processors have AVX but not AVX2 or BMI2, making them vulnerable; the faulting instruction is SHLX (GitHub issues #67000, #66990, #66984). v0.177.0 also carries the regression — the fix was not yet included at the time v0.177.0 was published.

PR #66998 ("Preserve baseline x86-64 compatibility for Linux musl releases") was merged at 00:28 UTC on 11 December 2026 — four minutes before v0.177.0 was published at 00:32 UTC. The fix is confirmed absent from v0.177.0 and present in **rust-v0.176.1** (released 11 December 2026, 04:46 UTC), **rust-v0.177.1** (released 11 December 2026, 05:52 UTC), and rust-v0.178.0-alpha.3+.

If you are running Codex on a pre-Haswell x86-64 machine, upgrade to v0.177.1 (or v0.176.1) to resolve the crash.

---

## What's Next

The v0.178.0-alpha track opened on 10 December 2026, with alpha.1 (17:31 UTC) and alpha.2 (23:58 UTC) already published. Release notes for both are empty, so the direction of the 0.178.0 cycle is not yet clear. Given the pace of recent gateway and plugin work, further credential-management and plugin-catalog features are plausible candidates.

Also still open: PR #66530 (`HostToolPolicy` callback), which adds per-tool policy callbacks for host-side tool registration. It was in the alpha queue during the 0.177.0 cycle but did not make the stable cut. It is likely a candidate for 0.178.0.

---

*Sources: changelog-watch.md entries for 2026-12-11; GitHub PRs #66558, #66567, #66589, #66555, #66565, #66586, #66599, #66562, #66588, #66536, #66513, #66531, #66559, #66604, #66517, #66576, #66545, #66998, #66999, #66973, #66968, #66987, #66530. Verified against codex-resources changelog-watch.md at commit 05bb0ddb.*
