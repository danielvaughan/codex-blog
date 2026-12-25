---
title: "Codex Reasoning Summaries: What the /config Picker Sets, What None Actually Does, and the Default You Did Not Choose"
date: 2026-12-05T09:00:00+00:00
last_modified_at: 2026-12-25T13:07:55Z
tags:
  - codex-cli
  - v0.174.0
  - reasoning-summaries
  - configuration
  - tui
  - model-reasoning-summary
  - source-reading
copy_edited: true
---
# Codex Reasoning Summaries: What the /config Picker Sets, What None Actually Does, and the Default You Did Not Choose

Codex CLI v0.174.0 lets you choose Auto, Concise, Detailed or None for reasoning summaries under **Sessions** in `/config`, and says OpenAI models default to Auto in the terminal.[^1] The picker is small, but the behaviour behind it is more specific than the four labels suggest. This article reads four pull requests and the request-building code to say what each choice changes on the wire, what applies to new chats only, and where the default came from. Nothing here was run; claims come from the release notes, the pull requests and the source at `openai/codex` commit `443bf28`.[^2]

## What the picker writes

The picker saves one config key, `model_reasoning_summary`, through the connected app server, and only for new chats.[^3] The `/config` row reads "Choose the reasoning summary style for new chats on the connected server", and the panel shows the effective value and reports when a config file or launch setting overrides your saved choice.[^3] The four values are the variants of the `ReasoningSummary` enum: `auto`, `concise`, `detailed` and `none`, serialised in lowercase.[^4]

Three consequences follow from the PR:

- **The active chat keeps its setting.** The PR's tests verify that a chat already running does not change when you pick a new value.[^3]
- **Auto is saved explicitly.** If the key is unset and you choose Auto, the picker writes `auto` into config rather than leaving it blank.[^3]
- **Overrides win.** A profile or a launch setting overrides the saved choice; the PR tests that the panel reflects a profile override.[^3]

## What None does: it removes the parameter

The levels are passed to the model API as a `reasoning.summary` field. None is different in kind. In `build_reasoning`, the summary is included only when the provider supports reasoning summaries, the model supports the summary parameter, and the configured value is not `None`; otherwise the field is simply absent.[^5] So None does not ask for an empty summary. It does not ask at all.

The test matrix in the TUI's reasoning-defaults tests shows the same thing from the outside. With `model_reasoning_summary = 'none'`, the outgoing request has no summary and no stream options; with `'detailed'` it carries `detailed`; with nothing set it carries `auto`.[^6]

The same condition has a second effect: if the provider does not support summaries, or the model does not accept the parameter, your setting has no effect even if you chose Detailed. I did not trace which bundled models fall in that group.

## Where the Auto default came from

PR #62904 explains why the default exists. Before it, the TUI left the summary unset when submitting a turn, so OpenAI requests "could use `concise` even when the user had chosen no summary setting."[^7] The fix sends the configured value with every TUI turn and falls back to `auto` when the provider is an OpenAI one.[^7] In the code, the fallback is conditional on `is_openai()`; a custom provider with no setting gets no default from this change.[^7]

The PR also fixed a performance detail. With embedded WebSocket prewarming, the warmup request and the first turn must use the same summary setting for the first turn to reuse the warmup response; the PR's test asserts that the warmup request carries `auto` and that the first turn reuses it.[^7] The practical point: changing the summary setting is not free of side effects on latency, because a mismatch between warmup and first turn would forfeit the prewarm. That is my reading of the PR's stated reason, not something I measured.

## Streaming: `sequential_cutoff`

The same release made `concurrent_reasoning_summaries` stable and on by default. When summaries are requested from OpenAI, Codex sets `stream_options.reasoning_summary_delivery` to `sequential_cutoff`.[^8] In the source, the stream option is attached only when the feature is enabled, the provider is OpenAI, and a summary was actually requested, so None also drops the stream option.[^5] You can switch the behaviour off with `[features] concurrent_reasoning_summaries = false`; the tests show the request then carries no stream options while still sending `auto`.[^6] What `sequential_cutoff` does on the server side is not described in the PRs, and I have not consulted the API documentation, so I do not describe it.

## Summary versus raw reasoning

These are separate settings. `model_reasoning_summary` controls whether the model is asked for a summary. `hide_agent_reasoning` (default `false`) hides reasoning events from output, and `show_raw_agent_reasoning` (default `false`) shows raw reasoning content when present.[^9] In `codex exec`, reasoning is printed to stderr in dimmed text unless `hide_agent_reasoning` is set.[^10] So None removes the request for summaries; it is not the same as hiding what arrives.

One oddity worth knowing: `codex exec` prints a "reasoning summaries" header line that shows `none` when `model_reasoning_summary` is unset.[^10] The enum's own default is `Auto`.[^4] I did not trace what `exec` sends when the key is unset, so treat that header line as unverified for what the request contains.

## What the code does not say

The code defines four names but not how long each summary is. Level wording such as "compact" or "verbose" comes from the model service, not from Codex. The existing [v0.174.0 summary](2026-12-04-codex-cli-v0174-stable-cloud-chat-agent-command-centre-reasoning-config.md) in this repository describes each level in terms of length and context use; the source I read does not confirm those descriptions, so check the OpenAI reasoning documentation before relying on them.[^4]

## A reading for practice

| Situation | What the source supports |
|---|---|
| You want summaries on, no opinion | Leave Auto; it is the TUI default for OpenAI providers[^7] |
| You want none requested | Choose None; the parameter and stream option are omitted[^5][^6] |
| You set it in `/config` and nothing changed | Check for a profile or launch override, and remember it applies to new chats only[^3] |
| You use a custom provider | The Auto fallback applies to OpenAI providers; set the key yourself[^7] |

## Limits of this article

I did not run Codex, did not read the OpenAI API documentation for the meaning of each level, and did not check which models accept the summary parameter. Sources are release notes, four pull requests and one commit of the source; later commits may differ.

---

[^1]: [openai/codex release rust-v0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0), "New Features", 4 December 2026.
[^2]: [openai/codex at 443bf28](https://github.com/openai/codex/tree/443bf281ecd6191f515a00c9a6f4a9943b463c6a), `main` on 5 December 2026.
[^3]: [PR #62905, "Add a reasoning summary picker to `/config`"](https://github.com/openai/codex/pull/62905), merged 21 November 2026.
[^4]: [`codex-rs/protocol/src/config_types.rs`](https://github.com/openai/codex/blob/443bf281ecd6191f515a00c9a6f4a9943b463c6a/codex-rs/protocol/src/config_types.rs): `enum ReasoningSummary` (`Auto` default, `Concise`, `Detailed`, `None`).
[^5]: [`codex-rs/core/src/client.rs`](https://github.com/openai/codex/blob/443bf281ecd6191f515a00c9a6f4a9943b463c6a/codex-rs/core/src/client.rs): `build_reasoning` and `build_responses_request`.
[^6]: [`codex-rs/tui/src/app_server_session/reasoning_defaults_tests.rs`](https://github.com/openai/codex/blob/443bf281ecd6191f515a00c9a6f4a9943b463c6a/codex-rs/tui/src/app_server_session/reasoning_defaults_tests.rs): `reasoning_defaults_reach_responses`.
[^7]: [PR #62904, "Use automatic reasoning summaries by default in the TUI"](https://github.com/openai/codex/pull/62904), merged 21 November 2026; see also [PR #62932](https://github.com/openai/codex/pull/62932), a follow-up fix to the config lookup.
[^8]: [PR #62903, "Enable concurrent reasoning summaries by default"](https://github.com/openai/codex/pull/62903), merged 21 November 2026.
[^9]: [`codex-rs/config/src/config_toml.rs`](https://github.com/openai/codex/blob/443bf281ecd6191f515a00c9a6f4a9943b463c6a/codex-rs/config/src/config_toml.rs): `hide_agent_reasoning`, `show_raw_agent_reasoning`, `model_reasoning_summary`.
[^10]: [`codex-rs/exec/src/event_processor_with_human_output.rs`](https://github.com/openai/codex/blob/443bf281ecd6191f515a00c9a6f4a9943b463c6a/codex-rs/exec/src/event_processor_with_human_output.rs).
