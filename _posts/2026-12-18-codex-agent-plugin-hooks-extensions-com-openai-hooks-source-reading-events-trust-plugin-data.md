---
title: "Codex Agent Plugin Hooks: Declare Them Under extensions.com.openai.hooks, Not a Top-Level hooks Key"
date: 2026-12-18T09:00:00+00:00
last_modified_at: 2026-12-26T10:07:43Z
tags:
  - codex-cli
  - agent-plugins
  - hooks
  - plugin-json
  - security
  - trust
  - source-reading
copy_edited: true
---
# Codex Agent Plugin Hooks: Declare Them Under extensions.com.openai.hooks, Not a Top-Level hooks Key

The backlog idea was a guide to `plugin.json` hook declarations, and my own 9 December release article already described them with a `post-write` event and a top-level `"hooks"` object. I checked that against the source and it does not hold. This article replaces it with what `openai/codex` at `3acc776` (18 December 2026) actually does.

## Where the declaration goes

PR #65316, "Support explicitly declared hooks in Agent Plugins", merged on 2 December 2026. Its description says Codex had skipped hooks in the Agent Plugin format even when the root `plugin.json` declared them, and that hooks are now discovered through the root manifest's `extensions.com.openai.hooks` declaration.[^1]

The code agrees. The loader reads the `extensions` object of the root manifest, takes the `com.openai` namespace from it, and applies that object's `hooks` field to the plugin.[^2] The base manifest the loader builds for an Agent Plugin sets only skills, MCP servers and interface, so a top-level `hooks` key is not read.[^3] The example in my 9 December article (`"hooks": {"post-write": {"command": "npx prettier --write {{file}}"}}`) matches nothing I found in the loader or the event list, and I retract it.

```json
{
  "$schema": "https://agent-plugins.org/schemas/…",
  "name": "my-checks",
  "extensions": {
    "com.openai": {
      "hooks": "./hooks/hooks.json"
    }
  }
}
```

The `…` stands for the schema URI, which I did not copy in full. The nesting and the `hooks` value forms are from the source, but I did not install a plugin to confirm this exact file.

## Four ways to write the value

The `hooks` value is an untagged enum with four accepted shapes: one path string, a list of path strings, one inline object, or a list of inline objects.[^4] An inline object has the same shape as a hooks file: an optional `description` and a `hooks` map, and unknown keys are rejected.[^5]

- **Paths** must point to a regular file inside the plugin root. For Agent Plugins, the loader rejects a path that passes through a symlink or leaves the bundle, and records the warning "expected a regular hooks file inside the plugin root". The stated reason is that a symlink to another directory passes containment but disappears on install.[^6]
- **Inline** hooks are reported with the source name `plugin.json#hooks[N]`, where N is the index.[^7]
- A hooks file that is unreadable, fails to parse, or declares nothing produces a warning or is skipped. It does not fail the plugin.[^8]
- The old `hooks/hooks.json` default applies only to legacy-format plugins. An Agent Plugin without a declaration gets no hooks.[^9]

## Which events exist

The event names are the PascalCase keys of the hooks map. There are 14: `PreModelRequest`, `PostModelRequest`, `PreToolUse`, `PermissionRequest`, `PostToolUse`, `PreCompact`, `PostCompact`, `SessionStart`, `SessionEnd`, `UserPromptSubmit`, `SubagentStart`, `SubagentStop`, `Stop` and `Interrupt`. Each holds a list of matcher groups, each with an optional `matcher` and a list of handlers.[^10] There is no `post-write` event.

A handler is either `"type": "command"` or `"type": "mcp_tool"`. A command handler takes `command`, optional `commandWindows`, `timeout` (seconds), `async`, `statusMessage`, `onFailure`, `includeWorkspaceRoots` and `additionalContextLimit`. By the field comment, `onFailure` defaults to continue, and `additionalContextLimit` defaults to about 2,500 tokens before context spills to disk.[^11]

## What a hook command can rely on

When Codex runs a plugin's hook, it sets `PLUGIN_ROOT` and `PLUGIN_DATA`, plus `CLAUDE_PLUGIN_ROOT` and `CLAUDE_PLUGIN_DATA` aliases, which the comment says exist for compatibility with existing plugins.[^12] The PR says Agent Plugin hooks get the same isolated data directory as the plugin's stdio MCP servers. If Codex cannot create that directory, it disables all of that plugin's hooks and reports a warning.[^13]

## Trust: declared does not mean running

A hook does not run until it is trusted. Discovery gives each hook a status of `Trusted`, `Modified`, `Untrusted` or `Managed`, by comparing a hash of the declaration against the stored approval for that hook.[^14] For plugin hooks, the approval also records a hash of the plugin's contents, and each execution re-hashes the bundle. If it changed, the run fails with "plugin contents changed; hook approval required".[^15]

So editing a script inside an approved plugin invalidates the approval, not just editing the declaration. The content hash covers bundle files but skips `__pycache__`, `.venv`, `.pyc` and `.egg-info`. The source comment says it detects source changes, not tampering inside those runtime artifacts.[^16]

## What this means

- Put hooks under `extensions.com.openai.hooks`, use a real event name, and expect an approval prompt on first use and again after any change to the bundle.
- Use `PLUGIN_DATA`, not paths inside the plugin root, for anything a hook writes. Writing into the root would change the content hash and revoke trust.
- Treat the 9 December release article's hook example as wrong.

## What I did not check

- I did not install a plugin or run a hook. This is a source and PR reading only.
- I did not read the approval UI code, so I cannot confirm how the prompt looks.
- Matcher semantics per event, the output format a handler must print, and the exit-code rules.
- Which stable release first carried #65316. I did not read release tags.

## Sources

[^1]: PR #65316, "Support explicitly declared hooks in Agent Plugins", merged 2026-12-02 (https://github.com/openai/codex/pull/65316).
[^2]: `codex-rs/plugin-materialization/src/agent_plugin_manifest.rs`, `CODEX_AGENT_PLUGIN_EXTENSION_NAMESPACE` (line 17) and `apply_codex_agent_plugin_extension` (line 205), `openai/codex` at `3acc776`.
[^3]: Same file, base `RawPluginManifest` at lines 160-181, which ends in `..RawPluginManifest::default()`. Line 194 adds: "A root manifest must opt in to hooks through its own OpenAI extension."
[^4]: `codex-rs/plugin-materialization/src/manifest.rs`, `RawPluginManifestHooks`, line 152, and `resolve_manifest_hooks`, line 407.
[^5]: `codex-rs/config/src/hook_config.rs`, `HooksFile` with `#[serde(deny_unknown_fields)]`, line 15.
[^6]: `codex-rs/core-plugins/src/loader.rs`, `load_plugin_hooks` (line 1197) and `is_installable_hook_file` (line 1266).
[^7]: `loader.rs`, `source_relative_path: format!("plugin.json#hooks[{index}]")`, line 1241.
[^8]: `loader.rs`, `append_plugin_hook_file`, lines 1291-1340.
[^9]: `loader.rs`, `DEFAULT_HOOKS_CONFIG_FILE` (line 75) and the `None if manifest_format == PluginManifestFormat::Legacy` arm, line 1246.
[^10]: `codex-rs/protocol/src/hooks.rs`, `HookEventsToml` and `MatcherGroup`, lines 13-140.
[^11]: `hooks.rs`, `HookHandlerConfig`, line 155 onwards.
[^12]: `codex-rs/hooks/src/engine/discovery.rs`, `append_plugin_hook_sources`, lines 331-339.
[^13]: `loader.rs`, lines 947-958, and the PR #65316 description.
[^14]: `discovery.rs`, `hook_trust_status`, line 1127, and the handler admission check around line 999.
[^15]: `codex-rs/hooks/src/engine/plugin_trust.rs`, `PluginHookTrust::verify`, line 28.
[^16]: `codex-rs/hooks/src/engine/plugin_fingerprint.rs`, module comment and `plugin_content_hash`.
