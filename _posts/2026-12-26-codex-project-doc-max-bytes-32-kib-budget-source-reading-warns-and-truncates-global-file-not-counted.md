---
title: "The AGENTS.md 32 KiB Budget in Codex: A Source Reading (It Warns, It Truncates, and the Global File Is Not Counted)"
date: 2026-12-26T07:30:00+00:00
last_modified_at: 2026-12-26T13:05:00Z
copy_edited: true
tags:
  - codex-cli
  - agents-md
  - project-doc-max-bytes
  - config-toml
  - monorepo
  - context
  - source-reading
---

# The AGENTS.md 32 KiB Budget in Codex: A Source Reading (It Warns, It Truncates, and the Global File Is Not Counted)

A popular claim about Codex is that it silently stops loading instructions once your AGENTS.md files add up to 32 KiB, global file included, nested sub-package files included. Reading the loader in `openai/codex` gives a different picture on three points: **Codex does emit a warning when it cuts instructions, the user-level file is not charged to the budget, and the loader only reads files from the project root down to the working directory, not every nested file in the repository.** This article sets out what the code does, with sources.

All code references are to commit [`f8cc658`](https://github.com/openai/codex/commit/f8cc658d4616a071489aa0d2d67a04b57cb20412) (25 December 2026). I read the source only; I did not run Codex, so how a warning is displayed to you is not covered here.

## The setting

`project_doc_max_bytes` is a `config.toml` key. Its documentation comment in `codex-rs/config/src/config_toml.rs` reads "Maximum total bytes of project instruction content across all selected environments", and its default is `32 * 1024`, i.e. 32 KiB ([config_toml.rs](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/config/src/config_toml.rs)). `codex-rs/core/src/config/mod.rs` falls back to that same constant when the key is unset ([config/mod.rs](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/core/src/config/mod.rs)).

```toml
# ~/.codex/config.toml
project_doc_max_bytes = 65536   # 64 KiB
```

The unit is bytes, not characters or tokens. Multi-byte text (non-Latin scripts, many emoji) uses more of the budget per visible character.

## What counts against the budget

The logic is in `codex-rs/core/src/agents_md.rs` ([source](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/core/src/agents_md.rs)).

| Instruction source | Charged to `project_doc_max_bytes`? | Evidence |
|---|---|---|
| `AGENTS.md` / `AGENTS.override.md` / fallback filenames from the project root down to the working directory | Yes | `read_agents_md` subtracts each file's loaded length from a `remaining` counter |
| User-level instructions (the global file) | No, as far as this function shows | They are held in a separate `user_instructions` field on `LoadedAgentsMd`; the budget loop only touches `entries`, which are project files |
| Thread-scoped instructions supplied by the host | No | A separate `thread_instructions` field, same reasoning |
| `AGENTS.md` files in sibling or child directories below the working directory | Not loaded at all | Discovery covers only the path from project root to the working directory |

I read this from `agents_md.rs` alone. I did not trace where the global file is read or whether another limit applies to it elsewhere, so "not counted" means "not counted by this budget".

## What gets loaded, in order

The module comment states the rule: determine the project root by walking up from the working directory to a `project_root_markers` entry (default `.git`), collect every instruction file from the root down to the working directory inclusive, concatenate in that order, and do not walk past the root. If no marker is found, only the working directory is considered. An empty marker list disables parent traversal.

Within each directory, filenames are tried in this order: `AGENTS.override.md`, then `AGENTS.md`, then any `project_doc_fallback_filenames` you configured. The first match in a directory wins, and fallback entries that contain path separators (or `.` / `..`) are ignored ([agents_md.rs](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/core/src/agents_md.rs)).

```mermaid
flowchart TD
    A[Working directory] --> B[Walk up to project_root_markers entry, default .git]
    B --> C[Per directory: override.md, then AGENTS.md, then fallbacks]
    C --> D[Files ordered root first, working directory last]
    D --> E{remaining bytes > 0?}
    E -- yes --> F[Read file, truncate if larger than remaining]
    F --> E
    E -- no --> G[Skip rest, push warning]
```

Two consequences follow from the order:

- **The root file is read first, so the file nearest your working directory is the one most likely to be cut.** If the root file and an intermediate file together use the whole budget, the most specific instructions are what you lose.
- **A monorepo only pays for the path you are on.** Working in `packages/api` charges the root and `packages/api` files, not `packages/web`.

## What happens at the limit

Three paths in the code handle exhaustion, and each pushes a message onto a `warnings` list:

1. **A file is larger than what remains.** The loader truncates the bytes to the remaining budget and warns: "Loaded only {remaining} of {size} bytes from `{path}` ... under the {max}-byte project instruction budget." It also logs a `tracing::warn!`. The cut is a byte cut, so it can land mid-sentence; the text is then decoded with `String::from_utf8_lossy`, which replaces any partial character at the cut with a replacement character.
2. **The budget is spent before the next file.** The loader stops and warns: "Skipped project instructions in environment `{id}` starting at `{path}` because the {max}-byte budget was exhausted."
3. **The budget is spent before a later environment is checked** (multi-environment sessions). The warning says the budget "was exhausted before checking environment `{id}` or any later environments."

Every message ends with the same guidance: "Trim your project instructions to fit the budget. If you need to keep them all, increase `project_doc_max_bytes`."

So the "silent truncation" claim does not match this code: there is a user-facing warning string at each cut. What I could not check is where that list is rendered in the TUI or in `codex exec`, or whether a long session scrolls it out of sight. If you have lost instructions without seeing a message, that is worth a bug report with the version and file sizes.

Two edge cases from the top of `load_project_instructions`:

- `project_doc_max_bytes = 0` returns no project instructions at all, with no warning.
- An untrusted project (`config.active_project.is_untrusted()`) also returns none. Missing instructions in a freshly cloned repository can be a trust prompt, not a size problem.

## Practical checks

1. **Measure the chain, not one file.** For the directory you launch from, add up the byte sizes of each `AGENTS.md` (or override or fallback file) from the repository root down to it: `wc -c` on each. Compare with 32,768.
2. **Do not count the global file.** Per the source above it sits outside this budget.
3. **Raise the cap if you need everything.** Codex's own warning recommends `project_doc_max_bytes`. A larger cap spends more of the model's context on instructions on every session, so raise it deliberately.
4. **Put the most important rules in the root file.** It is read first and is the last to be cut.
5. **Keep package files short.** They come last, so they are the first to lose text when the budget is tight.

## Claims in circulation that I could not support

| Claim | Status |
|---|---|
| The cap is cumulative across global, root and every nested AGENTS.md | Not supported: the global file is a separate field, and only root-to-working-directory files are read |
| Truncation is silent | Not supported: warnings are generated at each truncation or skip |
| An `#include` mechanism keeps the global file lean | No such mechanism appears in the loader; I found no include handling in `agents_md.rs` |
| Verbose mode or the session log shows truncation | Not checked; the code logs a `tracing::warn!`, but I did not verify any display path |
| Truncated instructions cause reviewer-visible guideline violations | A consequence of losing the text, but I have no measured example |

The source of the circulating claims is a YouTube walkthrough of AGENTS.md "real limits" noted in the KB backlog on 26 December 2026. I did not watch it and I did not consult the official docs page for this article, so I cannot say which of these points it makes.

## Limits of this reading

Based on `codex-rs/core/src/agents_md.rs`, `codex-rs/config/src/config_toml.rs` and `codex-rs/core/src/config/mod.rs` at commit `f8cc658`. No test file was read, nothing was run, and the global-file loading path and the warning display were not traced.
