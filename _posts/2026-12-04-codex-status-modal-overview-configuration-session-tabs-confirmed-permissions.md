---
title: "What Codex /status Actually Reports: Three Tabs, Confirmed Permissions, and the Fields It Hides"
date: 2026-12-04T12:00:00+00:00
last_modified_at: 2026-12-25T07:11:23Z
tags:
  - codex-cli
  - v0.174.0
  - status
  - permissions
  - tui
  - rate-limits
  - transparency
  - source-reading
copy_edited: true
---
# What Codex /status Actually Reports: Three Tabs, Confirmed Permissions, and the Fields It Hides

Codex CLI v0.174.0 changed `/status` from a card written into your scrollback into a tabbed modal. The release note says it "opens a tabbed report with live usage, rate limits, and the active chat's confirmed permissions."[^1] This article reads the code behind that sentence to say what the three tabs hold, why "confirmed" matters, and where `/status` stops. Nothing here was run; every claim comes from the pull requests and the source at `openai/codex` commit `a83c6dd`.[^2]

## Why it became a modal

Rate limits and thread usage can arrive after `/status` has been drawn. The old card lived in terminal scrollback, so updating it meant rewriting history, and that depended on where the card had been rendered. PR #64772 replaced it with a scrollable modal that applies late rate-limit and usage results to the open report without writing anything to the transcript or scrollback.[^3] It also moved copying into the modal: you can copy one selected field or the whole report, and the status fields were removed from the `/copy` picker.[^3]

## The three tabs

The source defines the tab titles as `Overview`, `Configuration` and `Session`.[^4] The v0.174.0 release note describes the panels as "usage, rate limits, and the active chat's confirmed permissions" — that is a description of content, not the tab titles; the source does not use those as names.

| Tab | Rows the source builds |
|-----|------------------------|
| Overview | `Token usage` (hidden for ChatGPT-signed-in accounts), `Context window` (with a progress bar when it fits), the rate-limit rows, and `Thread usage` |
| Configuration | `Server` (only when connected to a remote or background server), `Model`, `Model provider` (when set), `Directory`, `Permissions`, `Agents.md` |
| Session | `Account`, `ChatGPT workspace`, `Thread name`, `Collaboration mode`, `Session`, `Forked from` |

Several of these rows are conditional. `Token usage` is hidden when the account is a ChatGPT subscriber, so an API-key user sees a token count that a ChatGPT user does not.[^4] The model row carries its details in brackets: for the Responses wire API they include `reasoning effort` and `reasoning summaries` (defaulting to `auto` when unset), but the summaries entry is skipped when you are connected to a remote server.[^4] That is the only place the new reasoning-summary setting shows up in `/status`.

Rate-limit rows are labelled from the limit window, for example, `5h limit` or `Monthly limit`, plus `Credits`; a non-default limit bucket gets a prefix of its model display name.[^5] When the provider does not use the first-party auth path, the ChatGPT usage link is not shown, because providers such as Bedrock manage limits and billing elsewhere.[^4]

## "Confirmed" permissions

PR #64396 is the quiet change that matters most. Before it, the TUI reported permissions and approvals from its own local configuration. A pending profile selection could make that differ from what the displayed thread was actually running with, and legacy sandbox policies could hide the restrictions of a named profile.[^6] After it, `/status`, the built-in status line and status-line provider data all use the displayed thread's confirmed permissions and approval settings, and show an unknown value when the thread has none.[^6]

In the card code that surfaces as a label built from the confirmed profile:[^4]

- Built-in read-only profile: `Read Only (approval)`, or `Read Only with network access`.
- Built-in workspace profile: `Workspace (approval)`, optionally extended with `with network access` and a workspace-roots suffix when extra roots exist.
- Danger-full-access with the sandbox disabled: `Full Access` if approvals are `never`, otherwise `No Sandbox (approval)`.
- A named custom profile: `Profile <id> (approval)`, adding the workspace roots where applicable.
- No confirmed settings at all: `Unknown`.

The practical reading: if `/status` says `Unknown`, Codex has not confirmed what this thread runs under. That is different from a reassuring default, and the PR's tests cover switching threads and keeping confirmed settings after a rejected profile selection.[^6]

## `/status` versus `/usage`

The two commands answer different questions. `/usage` requires a ChatGPT sign-in (the source returns "Sign in with ChatGPT to use /usage." otherwise) and takes `daily`, `weekly` or `cumulative`, opening a token-activity chart; the chart code lays out 52 weeks of calendar cells.[^7] `/status` reports the current thread's state and limits. I did not verify when `/usage` was introduced, so this article does not date it.

## What `/status` does not tell you

- It does not prove enforcement. The PR says ambiguous enforcement is omitted from provider data unless the embedded app server can resolve it.[^6] A label reports the confirmed profile; it is not a test that the sandbox blocks a given command.
- It does not cover hooks. Whether a hook fails open or closed is a separate setting; see the [hooks failure-policy article](2026-12-03-codex-hooks-failure-policy-default-continue-fail-open-cases.md).
- It reports the displayed thread. Switching threads changes what you see, by design.[^6]

## A habit worth adopting

Before a long unattended run, open `/status`, read the Configuration tab's `Permissions` row, and check that it is not `Unknown` and that the profile and approval mode are the ones you intended. Then check the Overview tab's limit rows for headroom. This is a reading of what the source displays, not a tested workflow.

## Limits of this article

The docs site was not consulted; the sources are the release notes, two pull requests and the code at one commit. Behaviour in later commits may differ.

---

[^1]: [openai/codex release rust-v0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0), "New Features", 4 December 2026.
[^2]: [openai/codex at a83c6dd](https://github.com/openai/codex/tree/a83c6dd5d3867f067d841ac4ba234fd57a88d16f), `codex-rs/tui/src/status/`.
[^3]: [PR #64772, "Open /status in an interactive TUI modal"](https://github.com/openai/codex/pull/64772), merged 30 November 2026.
[^4]: [`codex-rs/tui/src/status/card.rs`](https://github.com/openai/codex/blob/a83c6dd5d3867f067d841ac4ba234fd57a88d16f/codex-rs/tui/src/status/card.rs): `TAB_TITLES`, the row construction, `status_permissions_label`.
[^5]: [`codex-rs/tui/src/status/rate_limits.rs`](https://github.com/openai/codex/blob/a83c6dd5d3867f067d841ac4ba234fd57a88d16f/codex-rs/tui/src/status/rate_limits.rs).
[^6]: [PR #64396, "Show confirmed thread permissions in TUI status"](https://github.com/openai/codex/pull/64396), merged 27 November 2026.
[^7]: [`codex-rs/tui/src/chatwidget/slash_dispatch.rs`](https://github.com/openai/codex/blob/a83c6dd5d3867f067d841ac4ba234fd57a88d16f/codex-rs/tui/src/chatwidget/slash_dispatch.rs) and [`analytics/activity_chart.rs`](https://github.com/openai/codex/blob/a83c6dd5d3867f067d841ac4ba234fd57a88d16f/codex-rs/tui/src/analytics/activity_chart.rs).
