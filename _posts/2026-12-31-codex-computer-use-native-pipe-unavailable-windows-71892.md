---
title: "Computer Use Native Pipe Unavailable on Windows: os error 2 After 26.1218 (#71892)"
date: 2026-12-31T11:00:00+00:00
last_modified_at: 2027-01-01T13:07:25Z
tags:
  - codex-cli
  - windows
  - bug
  - computer-use
  - v0.181.0
  - v0.180.0
copy_edited: true
rating: 3.0
depth: 3
originality: 3
accuracy: 4
substack: 2
---
# Computer Use Native Pipe Unavailable on Windows: os error 2 After 26.1218 (#71892)

Issue #71892, filed 31 December 2026 by a Pro subscriber running Windows 11, reports that the Computer Use feature fails immediately with a native pipe connectivity error. The error message is unambiguous:

```text
Computer Use native pipe is unavailable: failed to connect native pipe:
The system cannot find the file specified. (os error 2)
```

**Scope.** This article is based solely on the issue body. The reporter provided the error string and a session identifier (`44916fac-7179-46fd-935a-ff7c284d095b`) but no reproduction steps, Codex version number, or additional context. No OpenAI response or confirmed root cause has been posted. All observations below are inferred from the error class and the existing Windows regression cluster.

## What os error 2 means

`os error 2` is `ERROR_FILE_NOT_FOUND` on Windows — the operating system cannot locate a named pipe at the path the Codex process is trying to open. Named pipes on Windows live under `\\.\pipe\<name>`; if the server end of the pipe has not been created before the client attempts to connect, the connection fails with this error.

The error prefix "Computer Use native pipe is unavailable" indicates that Codex's Computer Use subsystem relies on a local named pipe to communicate between the desktop application shell and the component that captures screen state and injects input. If that helper process is not running — or if the pipe name has changed between application versions — the client-side connection fails at startup before any task is submitted.

## Relationship to the 26.1218 regression cluster

The backlog labels this issue as potentially related to the 26.1218 release series. That release introduced a set of Windows-specific regressions tracked across more than a dozen issues since late November 2026, including:

- Zero-tool-call delegation failures on recipient chats (#71724)
- Tool-call loops exhausting quota in fifteen minutes (#71536)
- Persistent `reasoning_effort` state blocking session recovery (#71781, Astra variant)

A native pipe missing at application start-up is consistent with a packaging or installer regression: if a companion executable or service that creates the pipe is not registered, launched at login, or included in the application bundle, the pipe server never starts and every Computer Use session fails at the connection step. The holiday engineering freeze (Day 15 as of this writing) means no patch is expected before v0.181.0 ships stable.

## Affected configuration

| Field | Value |
|---|---|
| Feature | Computer Use |
| Platform | Windows 11 |
| Subscription | ChatGPT Pro |
| App version | Latest (26.1218 series implied) |
| Error class | `ERROR_FILE_NOT_FOUND` (os error 2) on named pipe |

## What to try

No confirmed workaround exists. Steps worth attempting while awaiting a patch:

1. **Reinstall Codex Desktop.** A clean reinstall may restore a missing companion executable or re-register a startup service that creates the pipe.
2. **Check Task Manager / Services.** Look for a Codex helper process that should be running in the background. If it is absent after reinstall, the issue is likely an installer packaging regression.
3. **Run as administrator.** Named pipe creation sometimes requires elevated permissions depending on the pipe's security descriptor. Try launching Codex Desktop with "Run as administrator" to rule out permission-related pipe creation failures.
4. **Roll back to a prior version.** If a previous installer is available, reverting to the pre-26.1218 build may restore Computer Use functionality until a fix ships.

## Current status

Issue #71892 is open in backlog with no OpenAI response as of 31 December 2026. The holiday engineering freeze continues. This issue extends the Windows Computer Use reliability cluster; the native-pipe error class distinguishes it from the tool-call and model-behaviour failures elsewhere in the cluster.
