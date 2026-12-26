---
title: "What Codex Actually Does With Your AGENTS.md: Root-to-Directory Concatenation, an Override File, a 32 KiB Budget, and No Keys to Parse"
date: 2026-12-08T09:00:00+00:00
last_modified_at: 2026-12-26T11:35:11Z
tags:
  - codex-cli
  - agents-md
  - configuration
  - project-instructions
  - trust
  - monorepo
  - source-reading
copy_edited: true
---
# What Codex Actually Does With Your AGENTS.md: Root-to-Directory Concatenation, an Override File, a 32 KiB Budget, and No Keys to Parse

A backlog idea for this article described AGENTS.md as a file whose "specific keys the Codex runtime reads" include `allowed-tools`, `disallowed-tools` and `trusted-commands`. I could not find that in the source. The loader I read treats each file as text: it finds files, reads bytes, and joins them into the model's instructions.[^1] A code search of `openai/codex` for `trusted-commands` and for `disallowed-tools` returned zero results when I ran it.[^2] So this article reads the loader itself, in `openai/codex` at commit `44bad110a3`, and says what it does, what you can tune, and what it leaves to the model. Nothing was run, and I did not read the OpenAI documentation site.[^3]

## Where the files come from

There are two sources, and they are loaded by different code.

**Project files.** The module comment in `agents_md.rs` gives the algorithm: walk up from the working directory until a project-root marker is found (the default marker is `.git`), collect every AGENTS.md from that root down to the working directory inclusive, and concatenate them in that order. It does not walk past the root.[^1] If no marker is found, only the working directory is considered, and an empty marker list disables parent traversal.[^1] The marker list is the `project_root_markers` setting, whose schema text says it detects the project root "when searching parent directories for `.codex` folders" and defaults to `[".git"]`.[^4]

A test pins the result: a repo root doc `root doc` and a nested `workspace/crate_a` doc `crate doc` produce the text `root doc\n\ncrate doc`.[^5] So the more specific file comes last, which matters if two files disagree: later text sits nearer the end of the instructions. Whether the model weighs later text more heavily is a model behaviour I did not test.

**The global file.** A separate provider reads from the Codex home directory, trying `AGENTS.override.md` then `AGENTS.md`, and keeps the first it can read as a non-empty file.[^6] A test named `instruction_sources_include_global_before_agents_md_docs` pins the order: global first, then project files.[^5]

## The override file replaces, it does not add

In each directory the loader tries filenames in a fixed order: `AGENTS.override.md`, then `AGENTS.md`, then any names in `project_doc_fallback_filenames`, skipping duplicates.[^1] The first candidate that exists as a regular file wins for that directory and the rest are not read.[^1] The test `agents_local_md_preferred` writes both files with contents `versioned` and `local` and asserts the result is exactly `local` from a single discovered path.[^5] The comment on the constant calls the override name the "preferred local override".[^1]

Two consequences follow from the code, not from guesswork. First, an override file does not layer on top of AGENTS.md in the same directory; it hides it. If you use one for personal tweaks, copy anything you still want. Second, the rule is per directory: a nested directory can use its own override file while the root keeps a plain AGENTS.md.[^1] Directories and special files with those names are ignored, and a directory named `AGENTS.override.md` falls back to the AGENTS.md file beside it, per the tests.[^5] Whether to commit an override file is a team decision the source does not make for you.

## The fallback names are filtered

`project_doc_fallback_filenames` lets Codex read another name when AGENTS.md is missing, which is how a repo with only a differently named instruction file can be picked up.[^4] The code rejects entries that are `.`, `..`, or that contain `/` or a NUL byte, and on a Windows working path also those with `\` or `:`. The comment explains why: resolving a Windows network path can send ambient credentials even during metadata probes.[^1] Rejected entries are logged and skipped. A test checks they are dropped before any filesystem probe.[^5] The practical limit is that a fallback is a bare filename, searched in each directory on the path; it cannot point at a file elsewhere.

## The 32 KiB budget is shared, and the root file is read first

The default `project_doc_max_bytes` is 32768, and the schema describes it as the maximum total bytes of project instruction content across all selected environments.[^4][^7] The loader subtracts each file's length from a running remainder, root first. When a file is larger than what remains, it is truncated to fit and a warning is added: "Loaded only N of M bytes from `path`… Trim your project instructions to fit the budget. If you need to keep them all, increase `project_doc_max_bytes`."[^1] Once the budget is spent, later files are skipped with a second warning naming the first skipped path.[^1] Tests cover truncation of a single oversized file and of later files under a total limit.[^5]

Because the root file is read first, the budget protects the root and starves the deepest file. In a monorepo with a long root AGENTS.md, the package-level file nearest your working directory is the one that gets cut or skipped.[^1] That is the opposite of what many people assume about "more specific wins". Set `project_doc_max_bytes` to 0 and project docs are disabled altogether.[^1][^5] Files are decoded with lossy UTF-8, and a file that is empty or only whitespace is dropped without using any budget.[^1] A test covers the invalid UTF-8 case.[^5]

I did not check whether the interface shows these warnings in every surface, only that the loader produces them.

## Trust gates the project files

The first check in `load_project_instructions` returns nothing if `config.active_project.is_untrusted()` or the byte limit is zero.[^1] So in a project Codex has not been told to trust, repository AGENTS.md files are not loaded at all by this function. I did not trace how a project becomes trusted or where the prompt appears, and I did not test the behaviour. The global file comes from a different provider and is not subject to this check in the code I read.[^6] This is the nearest thing to a security boundary on the file's contents: an AGENTS.md in a cloned, untrusted repository is not injected by this path. Once the project is trusted, the text goes to the model as instructions, so a change to the file is a change to what the agent is told and belongs in code review. That last point is advice, not something the loader enforces.

## What the file is not

Nothing in the loader parses structure. There is no front matter handling, no key lookup and no allow or deny list in `agents_md.rs`; the entries hold `contents` as a string plus where it came from.[^1] Rules about commands and sandboxing live in other configuration, which this article did not read, and the loader gives you no way to make AGENTS.md text binding on the model.[^3] Treat every line as a request the model may follow, not as a rule Codex enforces. If you need a command refused, use the mechanism that refuses commands, not a sentence in AGENTS.md.

Entries also carry their provenance: the source path, the environment and the working directory. When more than one environment is selected, the text is grouped under labels of the form "for `environment` with root path", and the budget is shared across environments in order.[^1][^5] With a single environment the layout is unchanged.[^5]

## What this means for the file you write

| If you want | What the source supports |
|---|---|
| Package rules that apply only inside a package | A nested AGENTS.md; it loads when you start Codex in or below that directory, after the root file[^1][^5] |
| A personal version of a repo's file | `AGENTS.override.md` in the same directory, remembering it replaces the AGENTS.md there[^1][^5] |
| Personal rules across every repo | The global file in the Codex home directory[^6] |
| The deepest file never to be dropped | Keep the root file short, or raise `project_doc_max_bytes`; the root is read first[^1][^4] |
| Another tool's instruction file to be read | Add its bare filename to `project_doc_fallback_filenames`[^1][^4] |
| Enforcement | Not here; the loader only supplies text[^1] |

## Limits of this article

I read one commit of the loader, its tests and the config schema. I did not run Codex, did not read the documentation site, and did not trace how trust is granted, how the text is placed in the request, or how instructions interact with skills, hooks or the model's own priorities. Later commits may change any of this. The idea that prompted this article, a set of runtime-read keys, may reflect a tutorial's description of another tool or an older behaviour; I make no claim about the video, which I did not watch.

---

[^1]: [`codex-rs/core/src/agents_md.rs`](https://github.com/openai/codex/blob/44bad110a3b971f06f9e133e81f6cd6af0986770/codex-rs/core/src/agents_md.rs): module comment, `load_project_instructions`, `read_agents_md`, `agents_md_paths`, `batched_instruction_paths`, `select_instruction`, `candidate_filenames`, `LoadedAgentsMd`, and the constants `DEFAULT_AGENTS_MD_FILENAME`, `LOCAL_AGENTS_MD_FILENAME` and `PROJECT_DOC_BUDGET_GUIDANCE`.
[^2]: GitHub code search on `openai/codex` for `trusted-commands` and for `disallowed-tools`, run 8 December 2026; each returned a total count of 0. Code search covers the default branch only and may lag; I did not search for `allowed-tools`, which is too common a term to be informative.
[^3]: Sources read: the loader, its tests, the config schema and the global-instructions provider at commit `44bad110a3`. The OpenAI documentation site was not consulted.
[^4]: [`codex-rs/core/config.schema.json`](https://github.com/openai/codex/blob/44bad110a3b971f06f9e133e81f6cd6af0986770/codex-rs/core/config.schema.json): `project_doc_fallback_filenames`, `project_doc_max_bytes` (default 32768) and `project_root_markers`.
[^5]: [`codex-rs/core/src/agents_md_tests.rs`](https://github.com/openai/codex/blob/44bad110a3b971f06f9e133e81f6cd6af0986770/codex-rs/core/src/agents_md_tests.rs): `concatenates_root_and_cwd_docs`, `agents_local_md_preferred`, `override_directory_falls_back_to_agents_md_file`, `fallback_paths_are_rejected_before_filesystem_probes`, `doc_larger_than_limit_is_truncated`, `total_byte_limit_truncates_later_project_docs`, `zero_byte_limit_disables_docs`, `project_doc_invalid_utf8_uses_lossy_text`, `instruction_sources_include_global_before_agents_md_docs`, `multiple_environment_docs_use_labeled_layout_and_preserve_source_order`.
[^6]: [`codex-rs/codex-home/src/instructions/mod.rs`](https://github.com/openai/codex/blob/44bad110a3b971f06f9e133e81f6cd6af0986770/codex-rs/codex-home/src/instructions/mod.rs): `CodexHomeUserInstructionsProvider::load_from_codex_home`.
[^7]: [`codex-rs/config/src/config_toml.rs`](https://github.com/openai/codex/blob/44bad110a3b971f06f9e133e81f6cd6af0986770/codex-rs/config/src/config_toml.rs): `DEFAULT_PROJECT_DOC_MAX_BYTES = 32 * 1024`.
