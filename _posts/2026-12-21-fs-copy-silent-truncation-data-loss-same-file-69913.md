---
title: "Silent Data Loss: The fs/copy Truncation Bug When Source and Destination Are the Same File"
date: 2026-12-21T22:00:00+00:00
last_modified_at: 2026-12-26T11:06:38Z
tags:
  - codex-cli
  - app-server
  - fs-copy
  - data-loss
  - bug
  - v0.179.0
  - community-report
  - agentic-workflows
copy_edited: true
---
# Silent Data Loss: The fs/copy Truncation Bug When Source and Destination Are the Same File

GitHub issue #69913, filed on 21 December 2026, documents a data-loss bug in Codex's `app-server fs/copy` operation: when the source and destination paths in an `fs/copy` call both resolve to the same file, the operation silently truncates the file rather than refusing the request or producing an error.[^1] The file's content is destroyed with no warning, no error message, and no recovery path from within Codex.

**Scope.** This article is based on issue #69913 as summarised in the 21 December ~21:00 UTC changelog sweep. The issue was not read directly. The description of silent truncation on same-file copy is as recorded; the analysis of risk contexts and affected workflows is my inference from the described behaviour.

## What the bug does

An `fs/copy` call with identical source and destination should, at minimum, be a no-op — copy a file onto itself, produce no change. That is the behaviour most file system operations implement for this case: if `src == dst`, do nothing, return success.

What issue #69913 describes is worse than a no-op failure. The operation:

1. Opens the source path for reading
2. Opens the destination path for writing (truncating it on open, as write-mode file opens typically do)
3. Reads from the source — but the source is now the same, already-truncated file
4. Writes the result to the destination: zero bytes

The file is now empty. No error was raised. The operation returned, presumably successfully. The data is gone.

This is a classic same-file copy hazard. Standard implementations prevent it by comparing the resolved paths (or inode numbers) before opening the destination for writing, and bailing out if they match. Issue #69913 indicates that `app-server fs/copy` does not implement this check.

## Why this is different from a typical file operation bug

Most file operation bugs produce visible failures: an exception is thrown, an error is returned, the user sees a stack trace. The developer knows something went wrong. The data-loss bug in #69913 is in a different category because it is silent. The operation completes. The app-server returns without error. The agent or workflow that issued the `fs/copy` call receives a success response. The data has been destroyed, but nothing in the execution trace indicates that destruction occurred.

In a non-agentic context, this is a nuisance: a developer who accidentally passes the same path twice immediately notices the empty file and recovers from a backup or version control. The damage is bounded by the developer's attention.

In an agentic context — which is Codex's primary use case — the damage is not bounded by attention. A Codex agent running autonomously does not look at the file after the `fs/copy` call. It records a successful `fs/copy` in its transcript and proceeds to the next step. By the time the user reviews the results, the agent may have continued working on the now-empty file, generated downstream outputs based on empty inputs, or committed the truncated result to a repository.

## The specific risk in refactoring and in-place transformation workflows

The same-file hazard is most likely to occur in workflows where the agent is transforming a file and writing the result back to the original location. This is a common pattern in Codex agentic workflows:

- **Refactoring:** Read a source file, apply transformations, write the transformed version back to the same path.
- **Format conversion:** Read a configuration file, convert its format, write to the same path.
- **In-place annotation:** Read a file, add metadata or comments, write back to the original.
- **Template rendering:** Read a template, fill in values, write to the same path (overwriting the template).

In each case, the agent knows what path the source file is at. The natural `fs/copy` call writes to the same path. If the agent constructs the destination path by any mechanism that resolves to the source path — directly (same path string), through a symlink, through an alias, or through a directory normalisation that collapses `./foo/bar.txt` and `foo/bar.txt` to the same file — the truncation occurs.

This is not a scenario that requires user error. It is a natural consequence of how agentic transformation workflows are structured.

## The December context: data loss on top of billing loss

Issue #69913 arrives during a week when the December billing regression cluster is the dominant negative signal in the Codex community.[^2] Users are already experiencing quantified quota losses — allowances draining before first prompt, 100% quota in 18 minutes, idle drain with no active task. The Luna substitution finding (#69755) raised the possibility that some of that quota was consumed delivering a lower-tier model than the user paid for.[^3]

A data-loss bug is a distinct category of harm from billing loss. Allowance drain is a financial cost with potential recovery paths (refund requests, subscription adjustments). Silent file truncation destroys work product. For a developer using Codex to refactor a codebase autonomously — a canonical Codex use case — the discovery that a critical source file has been silently emptied may mean hours of lost work, or worse, a commit to a repository from which recovery requires archaeology through git history.

The two failure modes — quota loss and data loss — reinforce each other's impact on trust. A user who has already lost confidence in Codex's billing accuracy is now learning that file operations can silently destroy content. These are not the same failure, but they have the same effect on the user's ability to run Codex unattended.

## Mitigations available now

**Use version control as your safety net.** For any agentic workflow that modifies existing files, run Codex inside a repository with a clean working tree before the session begins. After the session completes, run `git diff` or `git status` before committing. A silently truncated file will show as a deletion or as a file reduced to zero bytes in the diff.

**Avoid in-place transformation patterns in autonomous sessions.** For workflows where the agent reads and rewrites the same file, structure the task so the agent writes to a temporary path and you manually rename. This adds a manual step but removes the same-file hazard entirely.

**Audit `fs/copy` calls in your session transcripts.** The 21 December ~21:00 UTC changelog sweep notes that this is an `app-server fs/copy` call — meaning it appears in the agent's tool call log. If you review your session transcript after an autonomous run, look for `fs/copy` calls where source and destination paths look identical or may resolve to the same file.

**Treat this as a known regression in v0.179.0.** There is no patch available as of 21 December. The fix — a path-equality check before opening the destination for writing — is straightforward and expected in the next stable release. Watch the v0.180.0 release notes for a mention of `fs/copy` same-file handling.

## What a correct implementation looks like

For completeness: the correct implementation of `fs/copy` should resolve both paths to their canonical absolute forms (resolving symlinks, normalising separators, eliminating `.` and `..` components) before opening either file for I/O. If the canonical forms are equal, the operation should return immediately with either a success (no-op semantics) or an informative error indicating that source and destination are the same file. The key invariant is that the destination must not be opened for writing before the path comparison is complete.

This is not a novel requirement. POSIX `cp` implements it. Most file copy library functions in production languages implement it. The `app-server fs/copy` implementation, as described in #69913, did not.

---

[^1]: GitHub issue #69913 (21 December 2026): `app-server fs/copy` silently truncates source file when both paths refer to the same file — data-loss risk for in-place copy operations. Surfaced in the 21 December ~21:00 UTC changelog sweep; not read directly.
[^2]: "Three Ways Codex Quota Destroys Itself in December 2026" (2026-12-21), `articles/2026-12-21-three-ways-codex-quota-destroys-itself-69340-69778-69755.md`.
[^3]: "The Luna Substitution: How Model Fingerprinting Caught GPT-6.3 Astra Serving GPT-5.6 Luna to Pro Subscribers" (2026-12-21), `articles/2026-12-21-luna-substitution-model-fingerprinting-astra-serving-luna-69755.md`.
