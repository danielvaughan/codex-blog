---
title: "Leaked stdio MCP Processes in Codex (#30408): Per-Thread Copies, Six Months of Reports, and the Fixes That Have Landed"
date: 2026-12-30T09:00:00+00:00
last_modified_at: 2026-12-31T07:08:05Z
tags:
  - codex-cli
  - mcp
  - stdio
  - process-leak
  - app-server
  - subagents
  - memory
  - plugins
  - source-reading
copy_edited: true
rating: 3.8
depth: 4
originality: 3
accuracy: 4
substack: 4
---
# Leaked stdio MCP Processes in Codex (#30408): Per-Thread Copies, Six Months of Reports, and the Fixes That Have Landed

Issue #30408 in `openai/codex` is titled "MCP server processes leak: per-thread processes never cleaned up (9+ GB RSS)". It was opened on 28 June 2026, was still open on 30 December 2026, and had 24 reactions and about 80 comments when I read it.[^1] The reporter counted 133 leftover MCP processes holding about 9.3 GB after roughly 25 threads in Codex Desktop 0.142.3 on macOS.[^1] Later commenters on macOS, Linux and Windows describe the same shape on builds up to 0.180.0.

A correction to the backlog entry that prompted this piece: the issue is about the Desktop app-server and per-thread MCP processes, not specifically about subagents. Subagents show up in later comments as a probable contributor, not as the original cause.

## What I read, and what I did not

I read the issue body and its comments through the GitHub API, plus the bodies of four pull requests: #19753, #57978, #66779 and #67290.[^1][^2][^3][^4][^5] I did not read the Rust code, run any command, reproduce the leak, or check which release contains each pull request. The local source checkout I had did not include the `codex-rs` tree, so statements about what the code does are the pull request authors' own descriptions, not something I confirmed. The latest stable release I saw was `rust-v0.180.0`.

## What the original report says

The reporter's account:[^1]

- The app-server spawns a full set of global MCP servers for each new thread and does not kill them when the thread is archived or closed.
- All the leftover processes had the app-server as their parent.
- The 133 processes split into playwright (52, 2.9 GB), a Python server (26, 3.5 GB), `node_repl` (26, 266 MB) and `npm exec` wrappers (29, 2.6 GB).
- Their suggested fixes: track MCP ownership per thread, kill on close or archive, offer a `shared` or `reuse` mode, and add an `idle_timeout`.

Their own diagnosis ("the app-server does not track which MCP processes belong to which thread") is a hypothesis from outside the code. Treat it as such.

## What six months of comments add

```mermaid
flowchart TD
    A[Thread or subagent opens] --> B[App-server starts configured stdio MCP servers]
    B --> C[Thread goes idle, is archived or finishes]
    C --> D{Cleanup reaches the process?}
    D -->|yes| E[Process exits]
    D -->|no| F[Process stays as a live child of the app-server]
    F --> G[Count grows with threads times servers]
```

The comments are independent reports, not one author repeating themselves:

- **Multiplication.** One commenter with 24 configured servers saw 101 direct children of a single app-server, about five copies of every server. They point out that a server launched through `npm exec` is two processes, so the count is roughly 2 × servers × threads.[^1]
- **Not only macOS.** Reports come from Ubuntu (a systemd-managed `codex app-server`, with the unified-exec/PTY failure and a file-descriptor limit of 1,024), Debian with the terminal `codex-cli` 0.144.3, and Windows 11 Desktop builds.[^1] So it is not confined to the Desktop GUI.
- **Scale.** The worst numbers: 945 MCP-related Node processes and about 19.2 GiB aggregate RSS after roughly 24 hours (RSS double-counts shared mappings, as that commenter notes), and on Windows a process tree of 522 descendants and 17.69 GB private memory.[^1]
- **Side effects beyond memory.** One commenter reports leaked processes holding deleted files open and eating disk space; another reports `Too many open files (os error 24)` on macOS where the shell inherited a soft limit of 256.[^1] These are single-reporter claims.
- **Ownership by timing.** On 30 December a commenter on Desktop build 26.1218.102019 (bundled CLI 0.180.0-alpha.5.1), with `mcp_connection_sharing` and `mcp_lazy_stdio_startup` both reporting enabled, found 83 `npm exec xcodebuildmcp@latest mcp` launchers after 7h40m. All were still connected to the app-server by open pipes, so they were not orphans re-parented to PID 1. Forty-two launchers started within three seconds of a persisted subagent creation. The commenter calls this correlation, not proof.[^1]
- **Plugins count too.** A November comment found that plugins from `openai-curated-remote` also start their stdio servers once per thread, and that `plugins.<id>.enabled = false` alone did not stop them on 0.172.0; setting `plugins._default.enabled=true` first made the explicit disable work.[^1]

The word "orphaned" in the title and the original report is therefore not quite right for recent builds. The 30 December evidence says live-connected, not parentless, which matters for any `pkill` you plan.

## What has landed

The pull request texts describe a series of fixes, each narrower than the issue:

| Pull request | What its description says |
|---|---|
| #19753 (merged 28 April 2026) | Adds an explicit shutdown for stdio MCP clients so session shutdown, manager replacement and refresh stop owned processes. It names #12491 among the issues it fixes and says earlier process-group cleanup only ran when the client was dropped.[^2] |
| #57978 | Negotiates a `codex/connection-lease` extension so pooled stdio connections get a lease per chat, released on unload. Servers without the extension keep the old behaviour.[^3] |
| #66779 (merged 10 December 2026) | Waits for local stdio process-group cleanup on shutdown and escalates to `SIGKILL` after a grace period, so a short-lived `codex exec` does not exit before descendants die.[^4] |
| #67290 | Lets idle child threads unload after `thread_unload_delay_secs` when only automatic progress observers remain, because such an observer "can keep the child's runtime and MCP connections loaded".[^5] |

Two things follow. The maintainers' own text says the problem was a lifecycle gap across several paths (shutdown, replacement, observers), which fits the pattern of the same symptom returning in later builds. And sharing with leases only helps servers that advertise the lease extension. A commenter on 0.180.0 still saw 25 instances of a plugin server without it.[^1]

## What to do today

I have not tested any of these. They come from the issue and pull requests.

1. **Count before you kill.** List the direct children of the `codex app-server` process and group them by command. If the count grows with threads, you have this problem.
2. **Remove rarely used global servers** from `~/.codex/config.toml` and add them per project, as the reporter suggests.[^1]
3. **Restart the app-server** to return to baseline. Commenters call a full restart the only reliable reset, and it interrupts running tasks.[^1]
4. **Check for subagent-heavy sessions.** The timing evidence points there, and #67290 is aimed at unloading idle child threads.[^1][^5]
5. **Disable plugin servers with the `_default` form** if they are the multiplier: set `plugins._default.enabled=true` and the named plugin to false, with the key unquoted on the command line, as that commenter did on 0.172.0. Check it still works on your build.[^1]
6. **Consider a local HTTP front for stdio servers.** One Windows commenter reports dropping 34 Node processes to 2 by putting a Streamable HTTP multiplexer on `127.0.0.1`. It is their own tool, and I have not checked it.[^1]
7. **Do not `pkill` blindly.** Stateful servers such as browser automation may be mid-task for another thread.

## Open questions

- Which release first contains each of #57978, #66779 and #67290, and whether they cover the 30 December Desktop build. I did not check.
- Whether `mcp_connection_sharing` helps servers that lack the lease extension.
- Whether the reported disk and file-descriptor effects follow from the process count or from separate bugs.
- Whether the issue will be closed, and on what evidence. No maintainer comment I read states a plan.

## Sources

[^1]: GitHub issue "MCP server processes leak: per-thread processes never cleaned up (9+ GB RSS)", `openai/codex` #30408, opened 28 June 2026 by a user, read on 30 December 2026 (body and comments, including those dated 2 July to 30 December): https://github.com/openai/codex/issues/30408
[^2]: Pull request "Terminate stdio MCP servers on shutdown to avoid process leaks", `openai/codex` #19753, merged 28 April 2026: https://github.com/openai/codex/pull/19753
[^3]: Pull request "Add per-chat leases for shared MCP connections", `openai/codex` #57978, closed: https://github.com/openai/codex/pull/57978
[^4]: Pull request "Clean up local stdio MCP descendants on Unix", `openai/codex` #66779, merged 10 December 2026: https://github.com/openai/codex/pull/66779
[^5]: Pull request "Unload idle V2 child threads with only progress observers", `openai/codex` #67290, closed: https://github.com/openai/codex/pull/67290
