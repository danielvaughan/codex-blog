---
title: "Codex on Vertex AI: How the GCP Provider Finds Your Project, Gets a Token, and Validates Setup"
date: 2026-12-21T07:30:00+00:00
last_modified_at: 2026-12-26T03:11:36Z
tags:
  - codex-cli
  - gcp
  - vertex-ai
  - model-providers
  - authentication
  - app-server
  - source-reading
copy_edited: true
---
# Codex on Vertex AI: How the GCP Provider Finds Your Project, Gets a Token, and Validates Setup

The built-in `gcp` provider routes Codex through Vertex AI. The [October announcement article](2026-10-23-gcp-vertex-ai-provider-codex-cli-alpha11-1.md) covered the first version: set `model_provider = "gcp"`, export a project, log in with `gcloud`. The code has since gained config keys, a credential-file override and a setup validator. This article reads that code to answer three practical questions: where the project and location come from, how a token is obtained and refreshed, and what Codex checks before it saves a setup.

**Scope.** I read the Rust source in `openai/codex` at tag `rust-v0.179.0` (commit `def35dcf1e`): `codex-rs/model-provider/src/gcp/mod.rs`, `codex-rs/model-provider-info/src/lib.rs`, `codex-rs/config/src/model_provider_defaults.rs` and `codex-rs/app-server/src/request_processors/account_processor/gcp_setup.rs`. I did not run Codex, did not call Vertex AI, did not read the docs site and did not watch any video. Anything about Google's side (quotas, IAM roles, which regions serve which model) is outside these files and not claimed here.

## Project and location: config first, then environment

`vertex_base_url` builds the endpoint. For each of project and location, the provider's own config value wins over the environment variable [^1][^2]:

| Setting | Config key | Environment fallback | If neither is set |
|---|---|---|---|
| Project | `model_providers.gcp.project_id` | `GOOGLE_CLOUD_PROJECT` | Error: "Set model_providers.gcp.project_id or GOOGLE_CLOUD_PROJECT to your Google Cloud project ID, or configure model_providers.gcp.base_url." |
| Location | `model_providers.gcp.location` | `GOOGLE_CLOUD_LOCATION` | `global` |

The environment values are trimmed and empty ones are ignored. [^1] The `ModelProviderInfo` doc comments confirm the order: `project_id` "takes precedence over `GOOGLE_CLOUD_PROJECT`", and `location` "takes precedence over `GOOGLE_CLOUD_LOCATION`; defaults to `global` when neither is set". [^2]

The resulting URL has one fixed shape [^1]:

```text
https://aiplatform.googleapis.com/v1/projects/{project}/locations/{location}/publishers/openai/v1
```

Two details are easy to miss:

1. **Strict characters.** Both values must be non-empty and contain only ASCII letters, digits and hyphens. Anything else fails with "must be non-empty and contain only ASCII letters, digits, and hyphens", and the message names the config key or environment variable the bad value came from. [^1] The check stops a value from injecting path or host text into the URL.
2. **`base_url` skips all of this.** If `base_url` is set, `runtime_base_url` returns it as is and neither project nor location is read. [^1] That is also why the missing-project error offers `base_url` as an alternative.

The module header calls the target "Vertex AI's OpenAI-compatible endpoint" [^1], which matches the `publishers/openai/v1` path.

## Where the token comes from

The provider declares `requires_openai_auth: false` and reports its account as `ProviderAccount::Gcp`, so an OpenAI sign-in is not needed. [^1] Credentials come from a command. When the config sets no `auth` block, `apply_default_gcp_auth` fills in [^3]:

| Field | Value |
|---|---|
| Command | `gcloud` (`gcloud.cmd` on Windows) |
| Arguments | `auth application-default print-access-token` |
| Timeout | 30,000 ms |
| Refresh interval | 3,000,000 ms (50 minutes) |
| Working directory | The directory Codex resolved at config load |

A comment explains the working-directory choice: registry construction "must not depend on the process cwd, which may be deleted". [^3] The 50-minute interval is read from the constant; the source does not say why it was chosen, but Google access tokens are commonly valid for an hour, which would make it a safety margin. That reasoning is mine, not the code's.

If no token is available at request time, the error tells you what to do: "Google Cloud credentials are unavailable or expired. Run `gcloud auth application-default login` to reauthenticate." [^1]

### `credential_file`

`credential_file` is an optional absolute path to an Application Default Credentials file. Its doc comment says that for GCP it "overrides GOOGLE_APPLICATION_CREDENTIALS in the auth command's environment only". [^2] So it does not change your shell. It changes what the token command sees. A relative path is rejected with "provider credential_file must be an absolute path". [^2]

### What you may override

`merge_gcp_provider_overrides` accepts only six keys under `model_providers.gcp`: `base_url`, `auth`, `http_headers`, `project_id`, `location` and `credential_file`. Any other non-default field fails with "only supports changing …; other non-default provider fields are not supported". [^2] Headers are merged into the built-in set rather than replacing it. [^2]

```mermaid
flowchart TD
    A["Request needs credentials"] --> B{"auth block in config?"}
    B -->|No| C["Default: gcloud auth application-default print-access-token"]
    B -->|Yes| D["Your command"]
    C --> E["Token cached, command re-run every 50 min"]
    D --> E
    E --> F["Bearer token on the Vertex request"]
    G["credential_file set?"] -.->|"sets GOOGLE_APPLICATION_CREDENTIALS for the command only"| C
```

## What Codex changes for Vertex models

Beyond routing, the provider edits the model list [^1]:

- It keeps only seven slugs from the bundled catalogue: `gpt-6-astra`, `gpt-6-luna`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6.2-astra`, `gpt-6.2-sol` and `gpt-6.3-astra`. Unless you supply your own catalogue, nothing else appears.
- It removes Fast service tiers ("Vertex does not support Fast, advertised as `fast` or `priority`").
- It clears `apply_patch_tool_type` for every model: "Vertex disables the standalone apply_patch tool."
- It removes audio input from `gpt-6.3-astra`: "Vertex launches with text and image input."

Capabilities are fixed in code: no reasoning summaries, no image generation, no web search, no external web access, and remote compaction V2. [^1] For the Guardian approval reviewer and memory extraction the provider names `gpt-6-luna`, and for memory consolidation `gpt-6.1-terra`; a code comment notes the Guardian model should move to `gpt-5.6-luna` once that is available on GCP. [^1] Check [the models page](https://developers.openai.com/codex/models) for current recommendations, since this list is what one tag ships, not a recommendation.

## The setup validator

The app-server handler `handle_gcp_setup` is what a client calls to save a GCP setup. Its module comment says it "validates and persists GCP setup without changing saved login credentials or existing threads". [^4] The order of operations matters because nothing is written until the end [^4]:

1. Confirm the GCP login provider is allowed for this account.
2. Prepare a candidate config with `base_url` cleared, `project_id` trimmed, `location` defaulting to `global`, and the optional `credential_file`.
3. Take a network permit before verifying; the comment says "Even checking a Windows UNC credential path can contact the remote host."
4. Run `verify_credentials` (below).
5. Only then commit the config, cancel any active login and invalidate the model catalogue.

`verify_credentials` [^4]:

- Rejects a relative `credential_file`.
- Builds a candidate provider with the default `gcloud` auth if you set none.
- If a credential file is in play (the configured one, or `GOOGLE_APPLICATION_CREDENTIALS` when using default `gcloud`), it must be a regular file. For default `gcloud` auth it must also parse as a JSON object with a non-empty string `type`. The reader streams the file "without retaining the credential contents", and the code insists on an object because serde "also accepts positional arrays when deserializing a struct".
- Resolves the base URL, which applies the project and location rules above.
- Runs the token command once through a fresh auth manager.

Failures carry a machine-readable `reason` [^4]:

| Reason | When |
|---|---|
| `gcloudNotInstalled` | Default `gcloud` auth, command not found, and the working directory exists. The message: "Cannot find gcloud on the app-server host. Check its installation and PATH." |
| `credentialFileInvalid` | Relative path, unreadable file, not a regular file, or bad ADC JSON |
| `authCommandFailed` | Any other token failure: "The Google Cloud auth command could not obtain an access token." |

The "app-server host" wording is worth noting: the check runs where the app server runs, not necessarily where a thin client is.

## Practical consequences

1. **Pin the project in config for shared machines.** `project_id` beats `GOOGLE_CLOUD_PROJECT`, so a stray environment variable cannot redirect a configured setup.
2. **Keep the values plain.** Anything beyond letters, digits and hyphens fails the check, so a typo shows up at setup rather than as a malformed URL.
3. **For CI, set `credential_file` or your own `auth` command.** Both are supported overrides. I did not test either in a pipeline.
4. **`gcloud` must be on PATH for the default.** The validator distinguishes a missing binary from a failed login, so the two have different fixes.
5. **Expect a short model list and no `apply_patch` tool.** Both are deliberate edits to the catalogue in this tag.

## What this article does not cover

Whether the Vertex endpoint accepts a given model in your project and region, what IAM roles the token needs, billing, latency, and how the CLI first-run flow presents these settings. None of that is in the files I read, and the earlier backlog idea of comparing quota behaviour across regions had no source, so I left it out.

---

[^1]: [`codex-rs/model-provider/src/gcp/mod.rs`](https://github.com/openai/codex/blob/def35dcf1e/codex-rs/model-provider/src/gcp/mod.rs) at commit `def35dcf1e` (`rust-v0.179.0`).
[^2]: [`codex-rs/model-provider-info/src/lib.rs`](https://github.com/openai/codex/blob/def35dcf1e/codex-rs/model-provider-info/src/lib.rs) at commit `def35dcf1e`: the `project_id`, `location` and `credential_file` fields, `validate_gcp_credential_file` and `merge_gcp_provider_overrides`.
[^3]: [`codex-rs/config/src/model_provider_defaults.rs`](https://github.com/openai/codex/blob/def35dcf1e/codex-rs/config/src/model_provider_defaults.rs) at commit `def35dcf1e`: `apply_default_gcp_auth`.
[^4]: [`codex-rs/app-server/src/request_processors/account_processor/gcp_setup.rs`](https://github.com/openai/codex/blob/def35dcf1e/codex-rs/app-server/src/request_processors/account_processor/gcp_setup.rs) at commit `def35dcf1e`.
