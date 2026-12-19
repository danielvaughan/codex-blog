---
title: "Codex's OpenTelemetry Gateway Exporter: What `exporter = \"gateway\"` Requires, and What the Backlog Idea Got Wrong"
date: 2026-12-13T09:00:00+00:00
last_modified_at: 2026-12-19T01:05:01Z
tags:
  - codex-cli
  - opentelemetry
  - observability
  - gateway
  - enterprise
  - oauth
  - source-reading
copy_edited: true
---

The backlog idea for this article described v0.177.0's OpenTelemetry change as "no local collector needed", a gateway "configured via `codex.toml` with an endpoint URL and optional headers", and a worked Grafana Cloud setup. The source says something different. The new `gateway` exporter is not a generic managed endpoint you point at. It sends telemetry only to a managed inference gateway that an administrator has enrolled, and it authenticates with that gateway's saved OAuth login.[^1][^2] I read `openai/codex` at commit `cc9222fb04` (`origin/main`, 13 December 2026), mainly the commit for pull request #66513, which I could read in full.[^1][^3] The checkout had no usable working tree, so I read files with `git show`. Nothing was run, and I did not read the documentation site.

## What the change adds

Before #66513, sending telemetry to the gateway "required configuring a separate OTLP endpoint and supplying its credentials separately".[^1] The change adds a `gateway` value to the three `[otel]` exporter settings: `exporter` (logs), `trace_exporter` and `metrics_exporter`. The config schema describes it as "Binary OTLP/HTTP to the managed inference gateway using its saved OAuth login."[^1][^4]

```toml
# config.toml: sketch of the three settings, valid only under managed enrolment
[otel]
exporter         = "gateway"   # logs
trace_exporter   = "gateway"   # traces
metrics_exporter = "gateway"   # metrics
```

Each signal is chosen independently. The defaults are `none` for logs and traces, and `statsig` for metrics, where Statsig follows the `analytics.enabled` setting.[^5] Setting `trace_exporter = "gateway"` alone moves only traces.

The release note for v0.177.0 lists #66513, and the earlier v0.177.0 article in this knowledge base reported it as "no separate OTel credential configuration".[^6][^7] That is accurate as far as it goes, but it hides the precondition below.

## The precondition: an administrator-enrolled `[gateway]`

`resolve_gateway` in `core/src/otel_init.rs` decides what `"gateway"` means. It returns an error unless all of these hold:[^2]

1. The configuration requirements include a managed `[gateway]` enrolment. A new `gateway_enrolled` flag is set only when the requirements layer stack processes a gateway source; a provider that merely has the same name and URL does not count.[^2][^8]
2. That provider has a `base_url`.
3. It has gateway OAuth configured, and the credential delivery is a header.

A unit test pins the third point from the other side. With a `[config_server]` and a `[model_providers.gateway]` whose name and URL match the real gateway, but no enrolment, `resolve_gateway` returns an error. The test comment reads "A managed provider with the same name and URL is not an enrollment."[^9] The app-server analytics test does the same for the success case: it writes a `requirements.toml` with a `[gateway]` table (`base_url` plus an `authorization_url`, `token_url` and `client_id`) before building a config that uses the gateway exporter.[^10] The code comment in that test says "The gateway exporter only accepts an administrator-enrolled provider."[^10]

So for an individual developer with a plain `config.toml`, setting `exporter = "gateway"` has nothing to resolve against. The error text is "OTLP gateway export requires a managed [gateway] enrollment".[^2] I did not run it to see how that error surfaces to a user.

The code also separates telemetry from inference. The pull request says gateway exports use the saved gateway OAuth session "even when another provider handles inference", and a test switches `model_provider` to `openai` and still resolves the gateway.[^1][^9]

## Where the data goes

The endpoint is built from the gateway's `base_url` plus the signal name. `for_signal` formats `{base_url}/{signal}`, called with `logs`, `traces` and `metrics`.[^2] The test confirms the metrics case: a `base_url` of `https://gateway.example/team/` yields the endpoint `https://gateway.example/team/v1/metrics`.[^9] That `v1` comes from the resolved configuration in the test, not from a constant I found in `for_signal`, so treat the exact path as deployment-specific.

The export is always binary OTLP over HTTP (`OtelHttpProtocol::Binary`) with no TLS override and an empty header map; authentication is attached separately.[^2] That is why a team using the gateway exporter does not choose a protocol: the gRPC and JSON-over-HTTP options belong to the explicit OTLP exporters.

Three safeguards come from the pull request text:[^1]

- Requests "bind the credential to the configured signal endpoint"; the `GatewayAuth` struct carries that endpoint, and the unit test asserts `auth.endpoint == endpoint`.[^2][^9]
- Redirects are disabled for these requests, so a redirect cannot carry the credential elsewhere.[^1]
- The credential header is whatever the enrolment configured. The test uses `X-Gateway-Authorization` with the `Bearer` scheme; the default and custom header cases are both covered by the added tests.[^1][^9]

## How authentication survives a long session

```mermaid
sequenceDiagram
    participant T as Telemetry batch
    participant S as Saved OAuth session
    participant G as Gateway
    T->>S: access_token(rejected = none)
    S-->>T: current token (no interactive login)
    T->>G: OTLP batch with token header
    G-->>T: 401
    T->>S: access_token(rejected = old token)
    S-->>T: refreshed token
    T->>G: same batch, once more
```

`OAuthSessionManager` implements a new `GatewayTokenProvider` trait. Its `access_token` method first calls `without_interactive_login()`, so a background exporter never opens a sign-in prompt. If no token was rejected, it resolves the current one; if the previous one was rejected, it calls `refresh_access_token` with that token.[^11] The pull request describes the effect: background exports "can refresh the credential and replay the same batch once after an HTTP 401".[^1] Tests cover that replay for identical log, metric and trace batches with default and custom authorization headers.[^1]

I did not read the exporter code that performs the replay (it is in `codex-otel`), so "once" rests on the pull request description, not on code I inspected.

## Startup order: the signal stays off until discovery finishes

The app server can start with local requirements alone, so an operator can sign in or repair a failed discovery. In that state, `resolve_gateway` returns `None` and the signal is `OtelExporter::None`. The code comment says "Never fall back to another exporter."[^2] A new watcher, `pending_gateway` in `app-server/src/otel_reloader.rs`, waits until the cloud configuration policy becomes active, then rebuilds the provider, swaps the logger layer, and shuts down the old provider on a blocking task.[^12] It logs `codex.app_server.otel_reloaded` when it succeeds, and `failed to reload telemetry config` or `failed to rebuild telemetry exporters` as warnings when it does not.[^12]

The practical reading: telemetry for the first moments of a session, before enrolment discovery completes, is not sent to a fallback destination. I did not check whether it is buffered; the diff does not show that.

## Privacy: what the gateway exporter does and does not change

The source suggests a conservative design, with content logging separate from the exporter choice:

- `log_user_prompt` defaults to `false`; `log_agent_responses` and `log_guardian_assessments` default to `false` too, and the latter two are capped at 64 KiB.[^5]
- Those two opt-ins take effect only with an explicit OTLP log destination. #66513 made `Gateway` count as one through a new `is_explicit_otlp` helper, alongside `OtlpHttp` and `OtlpGrpc`; `None` and `Statsig` do not.[^13]

That means switching logs to `"gateway"` makes the gateway a valid destination for response text if `log_agent_responses = true` is also set. Without that second flag, the exporter choice alone does not turn it on.[^13] Other `[otel]` fields in the same struct include `environment` (default `dev`), `span_attributes`, `tracestate`, `log_sse_deltas` (default `true`) and `tool_result`.[^5] The source also says repository-local configuration cannot set OTel options, so these belong in the user or managed layer.[^5]

## What this means for a team

- If your organisation already runs an enrolled gateway, the change is a three-line addition to the user or managed `[otel]` table. You do not manage a separate token.
- If it does not, the `gateway` exporter is unavailable to you. The existing explicit exporters, `otlp-http` with `headers` or a `headers_helper`, and `otlp-grpc`, are the route to your own collector.[^5]
- A trace-level view of which signals leave the machine is simple to check: each of the three settings is independent, so audit `exporter`, `trace_exporter` and `metrics_exporter` separately.

## What I could not source

- The backlog's Grafana Cloud walkthrough, Loki dashboard and p95 tool-call latency alert. Nothing in these files connects the gateway to a specific vendor, and the gateway's own receiving side is not in the repository.
- The list of signals "per tool call, model latency, session lifecycle". Related commits show spans and metrics being added (for example steer requests linked to turn spans in #65315, and model catalog lookups measured in #65123), but I did not enumerate them, so I make no claim about the full set.[^14]
- The data-residency question. Where the gateway stores telemetry is a property of the gateway deployment, which this repository does not describe.
- Comparison with `codex exec --json`. The two have different purposes, and I have no source for the relationship the idea described.
- Behaviour on a real enrolled gateway. Nothing was run.

## Sources

[^1]: Commit `ffa343fa9f`, "Export OpenTelemetry signals through the managed gateway (#66513)", 9 December 2026: https://github.com/openai/codex/pull/66513
[^2]: `core/src/otel_init.rs`, `GatewayExporter::for_signal`, `resolve_gateway`, `build_provider`, in the diff of #66513: https://github.com/openai/codex/pull/66513/files
[^3]: Source read in the `openai/codex` repository at `cc9222fb04` (`origin/main`, 13 December 2026); files read with `git show`.
[^4]: `core/config.schema.json`, new `"gateway"` enum value for the OTel exporter kind, in the diff of #66513.
[^5]: `config/src/types.rs`, `OtelConfigToml` and the `Default` for `OtelConfig`: https://github.com/openai/codex/blob/cc9222fb04/codex-rs/config/src/types.rs
[^6]: Release notes, rust-v0.177.0: https://github.com/openai/codex/releases
[^7]: [Codex CLI v0.177.0 Stable](2026-12-11-codex-v0177-stable-plugin-search-conversation-switching-vim-counts-otel-gateway.md), this knowledge base, 11 December 2026.
[^8]: `config/src/config_requirements.rs` and `config/src/requirements_layers/stack.rs`, `gateway_enrolled`, in the diff of #66513.
[^9]: `core/src/otel_init_tests.rs`, `gateway_export_uses_resolved_enrollment_after_provider_switch`, in the diff of #66513.
[^10]: `app-server/tests/suite/v2/analytics.rs`, in the diff of #66513.
[^11]: `login/src/oauth_session.rs`, `impl GatewayTokenProvider for OAuthSessionManager`, in the diff of #66513.
[^12]: `app-server/src/otel_reloader.rs`, `spawn` and `pending_gateway`, in the diff of #66513.
[^13]: `config/src/types.rs`, `OtelExporterKind::is_explicit_otlp`, `agent_response_logging_enabled`, `guardian_assessment_logging_enabled`, in the diff of #66513.
[^14]: Commits `ce1c27aa01` (#65315) and `6adca62116` (#65123), subject lines only.
