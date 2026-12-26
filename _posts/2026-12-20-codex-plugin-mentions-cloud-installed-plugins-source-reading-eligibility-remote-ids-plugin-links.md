---
title: "Codex Plugin Mentions in Cloud Sessions: Which Installed Plugins Show Up, and What Gets Sent"
date: 2026-12-20T07:30:00+00:00
last_modified_at: 2026-12-26T11:35:11Z
tags:
  - codex-cli
  - plugins
  - cloud
  - tui
  - mentions
  - app-server
  - source-reading
copy_edited: true
---
# Codex Plugin Mentions in Cloud Sessions: Which Installed Plugins Show Up, and What Gets Sent

Since v0.177.0 you can type `@` or `$` in a Cloud session and get your installed plugins as suggestions. The release article for that version [described the feature in a sentence](2026-12-11-codex-v0177-stable-plugin-search-conversation-switching-vim-counts-otel-gateway.md). This article reads the code behind it: which plugins are eligible, how Cloud differs from a local session, and what the composer submits when you pick one.

**Scope.** I read [PR #66567](https://github.com/openai/codex/pull/66567) (merged 9 December 2026) and the Rust source in `openai/codex` at commit `0519eb6b04` (`main` on 20 December 2026): `codex-rs/tui/src/app/plugin_mentions.rs`, `codex-rs/core/src/plugins/mentions.rs`, `codex-rs/skills/src/mentions.rs` and `codex-rs/utils/plugins/src/mention_syntax.rs`. I did not run Codex, did not read the docs site, and did not watch any video. What the model or the Cloud backend does with a plugin after the link arrives is outside that code, so this article does not claim it.

## Why the PR exists

The PR description states the problem: "The terminal composer requested plugin suggestions for the local working directory, so Cloud users couldn't discover plugins installed in their ChatGPT account through autocomplete." [^1] The fix loads installed plugins for the ChatGPT sign-in and workspace chosen for the Cloud session instead of for a directory.

The module header in `plugin_mentions.rs` adds a design note: the mention inventory comes from the app-server `plugin/installed` request, "so loading mentions does not fetch the browsable plugin catalog." [^2] Autocomplete reads the installed list only.

## Local and Cloud ask different questions

`fetch_plugin_mentions` sends one `PluginInstalled` request. The only difference between modes is the `cwds` parameter [^2]:

| Session mode | `cwds` sent | Meaning |
|---|---|---|
| Cloud | `None` | Plugins for the signed-in account and workspace; no directory involved |
| Anything else | The session's working directory, which must be absolute | Plugins visible from that directory |

A relative working directory in a local session fails with the error "plugin installed cwd must be absolute" rather than falling back. [^2]

```mermaid
flowchart LR
    A["@ or $ opens in composer"] --> B["plugin/installed request"]
    B -->|Cloud| C["cwds = None: account and workspace"]
    B -->|Local| D["cwds = working directory"]
    C --> E["Eligibility filter"]
    D --> E
    E --> F["Suggestion list"]
```

## The eligibility filter

A plugin becomes a suggestion only if `plugin_is_eligible_for_mentions` passes [^2]:

- `installed` is true,
- `enabled` is true,
- `availability` is not `DisabledByAdmin`.

The unit test `plugin_mentions_use_installed_summaries_and_gui_eligibility` builds five plugins (active, active-shared, disabled-by-admin, disabled, uninstalled) and asserts that only the first two survive. [^2] The test name says the rule mirrors the GUI's eligibility; the source does not say more than that.

Cloud mode adds two conditions [^2]:

1. The plugin's `source` must be `Remote`, and it must have no `disabled_reason`.
2. It must carry a non-empty `remote_plugin_id`.

A plugin that fails either check is dropped silently. The test `cloud_mentions_bind_remote_ids_and_normalize_dotted_names` sets `remote_plugin_id` to `None` and asserts that no mention is produced. [^2] So a plugin you can see in your account may still be missing from Cloud autocomplete if it is not a remote plugin or has no remote ID.

## What a suggestion contains

Each eligible plugin becomes a `PluginCapabilitySummary` [^2]:

| Field | Local session | Cloud session |
|---|---|---|
| `config_name` | `plugin.id` (`<plugin>@<marketplace>`) | `remote_plugin_id` (the tests use `plugins~active`) |
| `plugin_namespace` | `plugin.name` | `plugin.name` with every `.` replaced by `-` |
| Display name | `interface.display_name` if non-empty, else `name` | same |
| Description | `interface.short_description` if non-empty, else the marketplace name | same |

The code comment explains the dot rule: "Plugin names may contain dots, which delimit composer mentions." [^2] A plugin named `active.plugin` is therefore mentioned as `active-plugin`, and the test asserts exactly that pair. The `config_name` stays the real remote ID, so the display tweak does not change which plugin is meant.

The same function sets `has_skills` to `false` and leaves the MCP server and app connector lists empty. The module comment gives the reason: the API exposes "plugin-level mention metadata, but not effective per-session capability summaries." [^2] The suggestion tells you the plugin's name and one line of description. It does not list what the plugin can do.

## What the composer submits

The PR says selected plugins are submitted "as `plugin://` links keyed by their remote IDs." [^1] On the receiving side, `collect_explicit_plugin_ids` finds those links in two places [^3]:

- structured `UserInput::Mention` items whose `path` is a plugin path, and
- linked plaintext in the message text, scanned with the `@` sigil, because "Plugins use `@` in linked plaintext outside TUI." [^4] Tools use `$` by default. [^4]

A path counts as a plugin when it starts with `plugin://`. [^5] The plugin ID is the text after the prefix and before any `?`; the source comment says "Desktop app/browser mentions append `?app=...` or `?browserFamily=...`" and these targeting parameters are ignored when matching. [^5] Matching then compares the ID against each known plugin's `config_name`. The code comment is explicit that `config_name` "stores the full plugin ID, not its display or mention name." [^3] Typing the display name by hand does not select a plugin; the link does.

Other mention kinds use their own prefixes: `app://`, `mcp://` and `skill://` (a path ending in `SKILL.md` also counts as a skill). [^5]

```mermaid
flowchart TD
    A["Pick a suggestion"] --> B["plugin:// link with the plugin ID"]
    B --> C["Strip any ? query parameters"]
    C --> D["Compare with each plugin's config_name"]
    D --> E["Matching plugins collected as explicit mentions"]
```

## Refresh and failure behaviour

From the PR description [^1]:

- The list refreshes in the background each time an `@` or `$` mention query opens, even when the list is empty.
- Suggestions are kept on transient failures.
- They are cleared when the sign-in no longer matches the one the list was loaded for.
- Responses from superseded requests are ignored.

The PR says its tests cover "empty-catalog refreshes, hosted plugin link submission, and credential checks across token refreshes and changes of user or workspace." [^1] I read the two unit tests in `plugin_mentions.rs`; I did not read those other tests, so I take the list from the PR text.

## Practical consequences

1. **A missing suggestion has a short list of causes.** Not installed, not enabled, disabled by an administrator, and in Cloud, not a remote plugin or no remote ID. Check those before assuming a bug.
2. **Dots in plugin names are cosmetic.** Type the hyphenated form; the link carries the real ID.
3. **Suggestions are not a capability list.** Because `has_skills` and the connector lists are empty in this path, the popup cannot tell you what a plugin exposes.
4. **Switching account or workspace clears the list.** If suggestions vanish after a sign-in change, that is the credential check described in the PR, not a loss of the installation.

## What this article does not cover

How Cloud executes a mentioned plugin, how plugins are installed or shared, any sandboxing or data-exposure properties, and whether the docs site describes this feature. None of that is in the files I read. The earlier [Agent Plugin hooks article](2026-12-18-codex-agent-plugin-hooks-extensions-com-openai-hooks-source-reading-events-trust-plugin-data.md) covers plugin hooks, which are a separate subject.

---

[^1]: [openai/codex PR #66567, "Enable mentions for installed plugins in Codex Cloud"](https://github.com/openai/codex/pull/66567), merged 9 December 2026.
[^2]: [`codex-rs/tui/src/app/plugin_mentions.rs`](https://github.com/openai/codex/blob/0519eb6b04/codex-rs/tui/src/app/plugin_mentions.rs) at commit `0519eb6b04`.
[^3]: [`codex-rs/core/src/plugins/mentions.rs`](https://github.com/openai/codex/blob/0519eb6b04/codex-rs/core/src/plugins/mentions.rs) at commit `0519eb6b04`.
[^4]: [`codex-rs/utils/plugins/src/mention_syntax.rs`](https://github.com/openai/codex/blob/0519eb6b04/codex-rs/utils/plugins/src/mention_syntax.rs) at commit `0519eb6b04`.
[^5]: [`codex-rs/skills/src/mentions.rs`](https://github.com/openai/codex/blob/0519eb6b04/codex-rs/skills/src/mentions.rs) at commit `0519eb6b04`.
