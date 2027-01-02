---
title: "runWithFileCheckpoint in the Codex TypeScript SDK: A Source Reading (In-Memory Undo for One Turn, Not a Git Checkpoint)"
date: 2026-12-31T07:30:00+00:00
last_modified_at: 2027-01-02T07:07:03Z
copy_edited: true
rating: 4.4
depth: 5
originality: 4
accuracy: 5
substack: 3
tags:
  - codex-cli
  - typescript-sdk
  - file-checkpoint
  - undo
  - source-reading
  - sdk
---

# runWithFileCheckpoint in the Codex TypeScript SDK: A Source Reading (In-Memory Undo for One Turn, Not a Git Checkpoint)

The backlog idea for this article described SDK "file checkpoints" as a recoverable snapshot of in-progress edits that could be invoked at any point in a long task, and asked how it interacts with `--git-auto-commit`. The source describes something narrower. **`runWithFileCheckpoint` wraps one local turn, holds copies of a few named files in memory, and lets you preview and undo the net edits that turn reported, without touching the Git index or the conversation history. It covers only direct children of one directory, and it refuses to restore whenever it cannot be sure.** This article sets out what the code and README say.

I read the source and did not run the SDK. All references are to `openai/codex` at commit [`6c71cc9`](https://github.com/openai/codex/commit/6c71cc93ad51056ecef27fb73830c42e3c1f3a37), the merge of [#71114](https://github.com/openai/codex/pull/71114) on 27 December 2026. I did not check which published SDK version, if any, contains it; the repository's newest release at the time of reading was `rust-v0.181.0-alpha.34` (a pre-release, 28 December), and I did not look inside it. The backlog's `--git-auto-commit` question has no source: that string does not appear in the SDK's README or the new files, so I leave it out.

## What it is for

The PR description gives the motivating case: a file may already contain uncommitted edits when a local turn starts, and undoing the turn should preserve those drafts and leave the Git index and conversation history untouched ([#71114](https://github.com/openai/codex/pull/71114)). That is the gap with `git checkout` or `git stash`: Git cannot tell the agent's edit from your earlier uncommitted draft once both are in the working tree.

## The API

The SDK exports one function and two types from `src/index.ts`: `runWithFileCheckpoint`, `FileCheckpoint` and `FileCheckpointChange`. The README example, lightly shortened ([README](https://github.com/openai/codex/blob/6c71cc93ad51056ecef27fb73830c42e3c1f3a37/sdk/typescript/README.md)):

```typescript
import { Codex, runWithFileCheckpoint } from "@openai/codex-sdk";

const workingDirectory = "/path/to/project";
const thread = new Codex().startThread({ workingDirectory, sandboxMode: "workspace-write" });
const { turn, checkpoint } = await runWithFileCheckpoint(
  { workingDirectory, paths: ["notes.md"] },
  () => thread.run("Use apply_patch to add a heading to notes.md.").finally(() => thread.close()),
);

console.log(turn.finalResponse, checkpoint.preview());
// When the user chooses to undo the edit
const { restored, conflicts } = checkpoint.restore();
```

The signature in `src/fileCheckpoint.ts` takes `{ workingDirectory, paths }` and a callback returning the `RunResult` of `thread.run()`. It resolves to `{ turn, checkpoint }`. `checkpoint.preview()` returns one entry per changed file; each is either `{ path, conflict: true }` or `{ path, conflict: false, before, after }`, where `before` and `after` are byte arrays, or `null` if the file was absent at that end ([fileCheckpoint.ts](https://github.com/openai/codex/blob/6c71cc93ad51056ecef27fb73830c42e3c1f3a37/sdk/typescript/src/fileCheckpoint.ts)). `checkpoint.restore()` returns `{ restored, conflicts }` as lists of names.

## How it works

1. **Before the turn**, it records the working directory's identity and lists the directory, then snapshots each selected path: bytes, mode and a version marker. An absent name is recorded as absent.
2. **During the turn** it does nothing; it only runs your callback.
3. **After the turn**, it walks `turn.items` and looks only at `file_change` items. Any item whose status is not `completed` marks the whole checkpoint unsafe to restore, because a failed patch can leave an earlier write or move applied (comment in the source). Changes whose path falls outside the workspace or outside the local environment are skipped.
4. It then compares the final state of each file with the `before` snapshot, drops files whose bytes ended up unchanged, and stores the rest as pending entries.
5. **`preview()` and `restore()`** re-list the directory and recheck every pending file against the "after" snapshot. A file that was edited again after the turn shows as a conflict and is left alone; other files still restore. Restored entries are consumed, so a second `restore()` does not repeat them.

The README says the same in prose: `restore()` "rechecks each path, skips conflicts and consumes restored entries", and the tests cover restoring drafts, preserving later edits, detecting moves and file replacements, and retrying after an interrupted write ([PR description](https://github.com/openai/codex/pull/71114)).

## What it deliberately does not cover

From the README and the code comments:

- **Only what the turn reported.** It tracks net changes from successful `file_change` items of the parent turn. Shell-only changes and child-agent changes are missed, as are changes made by other writers to the same path. Intermediate edits are not recoverable, only the before and after of the turn.
- **One local turn.** The callback wraps a single `thread.run()`. A failed turn rejects without producing a checkpoint at all.
- **Direct children only.** Nested paths such as `docs/notes.md` are rejected before the turn starts, because another process could redirect a writable subdirectory. Select absent names or regular files owned by the app user, up to 8 MiB each. Symlinks and hard-linked files are rejected.
- **Moves block restore.** A patch that moves a file marks the checkpoint unsafe. On older CLIs that omit move metadata, an update to an unselected or unreadable path also blocks restore, because it might have moved a draft over a selected file.
- **Renames are conflicts.** If the file's spelling changed, even to a name that resolves to the same bytes, the entry is a conflict rather than an in-place undo. The code handles case-insensitive and Unicode-normalising filesystems by probing for aliases, and the README notes a conflict may be reported for a different Unicode spelling after deletion.
- **Memory only.** The snapshot lives in the returned object. Nothing is written to disk or Git, so it does not survive a process restart. That follows from the "in-memory copy" wording; I did not search for any persistence code.

## Requirements the README puts on the caller

These are the part most easily skipped, and they are not cosmetic:

- Give the helper and the thread the **same fixed, private app directory**, which the agent must have no way to rename or replace, along with its ancestors.
- Select only files the agent may read.
- **Exclude other writers** during the turn and during each preview or restore.
- **Close the thread inside the callback** (the example's `.finally(() => thread.close())`) so retained commands stop before the final snapshot. Stop other background tools before restoring, since a process holding an open file descriptor could see in-place writes.
- `preview()` and `restore()` use synchronous local I/O. Restore writes in place and is **not atomic**; a write failure triggers a best-effort rollback of the current file only.
- On POSIX, restore keeps the owner permission bits and clears group and other bits; recreated files lose file-specific ACLs. On Windows, Node can only change the read-only flag, so use a directory where inherited access is private.

The runnable sample, `samples/file_checkpoint.ts`, builds a disposable temporary workspace, writes `draft.md`, runs a turn asking for a heading via `apply_patch`, prints the proposed content, then calls `restore()`. It also sets `exclude_slash_tmp` and `exclude_tmpdir_env_var` so the workspace's parent is outside the sandbox's writable roots ([sample](https://github.com/openai/codex/blob/6c71cc93ad51056ecef27fb73830c42e3c1f3a37/sdk/typescript/samples/file_checkpoint.ts)).

## When this helper fits, from the source

The backlog suggested rules for choosing between checkpoints and new threads. The source offers none, and I will not invent them. What it does support:

- It fits an app that shows the user an agent's proposed edit to a few top-level files, lets them keep or discard it, and can guarantee nobody else writes there meanwhile.
- It does not fit an agent that edits nested source trees, uses shell commands to write files, or spawns child agents; those changes are invisible to it or block restore.
- For anything else, Git remains the record. The helper is explicitly not a Git replacement; it leaves the index alone.

## What I did not verify

- Whether this has reached a stable SDK release, and under which version.
- Behaviour on Windows or macOS; the code and tests were read, not run.
- Whether `file_change` items are emitted for edits by tools other than `apply_patch`.
- Anything about interaction with other CLI flags, since the source does not mention them.

## Sources

- [PR #71114, Add file checkpoints to the TypeScript SDK](https://github.com/openai/codex/pull/71114)
- [openai/codex@6c71cc9, `sdk/typescript/src/fileCheckpoint.ts`](https://github.com/openai/codex/blob/6c71cc93ad51056ecef27fb73830c42e3c1f3a37/sdk/typescript/src/fileCheckpoint.ts)
- [`sdk/typescript/README.md`, "Preview and undo file edits"](https://github.com/openai/codex/blob/6c71cc93ad51056ecef27fb73830c42e3c1f3a37/sdk/typescript/README.md)
- [`sdk/typescript/samples/file_checkpoint.ts`](https://github.com/openai/codex/blob/6c71cc93ad51056ecef27fb73830c42e3c1f3a37/sdk/typescript/samples/file_checkpoint.ts)
- [Releases list, openai/codex](https://github.com/openai/codex/releases)
