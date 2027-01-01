---
title: "Codex Flooded TCC with 1.4 Million Requests and Triggered a Kernel Panic — When ~/.codex Lives on an External Drive (#71669)"
date: 2026-12-30T05:15:00+00:00
last_modified_at: 2027-01-01T11:04:11Z
tags:
  - codex-cli
  - macos
  - sandbox
  - permissions
  - TCC
  - kernel-panic
  - bug
  - v0.180.0
copy_edited: true
rating: 4.3
depth: 4
originality: 4
accuracy: 5
substack: 4
---
# Codex Flooded TCC with 1.4 Million Requests and Triggered a Kernel Panic — When ~/.codex Lives on an External Drive (#71669)

Issue #71669 was filed at 01:36 UTC on 30 December 2026. The title says kernel panic; the body explains how a configuration that should be unremarkable — `~/.codex` symlinked to an external SSD to free internal disk space — caused the Codex daemon to generate 1,401,407 TCC approval requests over roughly three and a half hours, fill macOS's blocking-thread pool to the Tokio default limit of 512, and ultimately trigger a spinlock timeout in `tccd`.

**Scope.** This article is based entirely on the issue body filed by the reporter. No OpenAI response or official root-cause determination has been posted. All log figures and thread counts are from the reporter's panic report and unified log analysis.

## The setup

- macOS 27.3.1 (26C91), Apple Silicon (Mac16,12)
- ChatGPT.app 26.1218.51550 (bundled codex 0.180.0-alpha.5.1)
- `~/.codex` is a symlink to a directory on a removable external SSD

The motivation is mundane: internal disk space was low, so the user moved `.codex` to an external drive and left a symlink. This is a supported macOS pattern for many applications. For Codex, it was not.

## What the panic report showed

The kernel log from 03:00 to 06:29 local time contained 1,401,407 lines of the form:

```text
kernel: (Sandbox) watchdog expired for approval entry <n> (kTCCServiceSystemPolicyRemovableVolumes, pid <codex pid>)
```

That is approximately 110 lines per second, sustained for three and a half hours. 91% of the entries were attributed to the `codex` process. The same message appeared the previous day at 17:00; older logs had rotated out, so the total flood duration is unknown.

The panic itself:
- `panic: Ticket spinlock timeout`
- Panicked task: `tccd`, 513 threads (498 of them in the same in-kernel wait)
- `codex`: 527 threads, 512 in the same in-kernel wait

512 is the default limit for Tokio's blocking thread pool. The inference the reporter draws — not confirmed — is that codex spawned blocking file-system tasks to access its home directory on the external volume, each one stalled waiting for a TCC consent that never arrived, until the pool was full and nothing further could proceed.

## Why TCC consent never arrived

The reporter identifies a possible contributing factor: an unrelated application on the same machine had an unanswered permission prompt at the time. If the TCC approval queue was stalled behind that prompt, every Codex request to access the removable volume would time out, and Codex would retry. At 110 retries per second, over three and a half hours.

This is not confirmed as the definitive cause. The reporter explicitly labels it a possible contributing factor.

## What is actionable for Codex

The kernel panic itself is likely a macOS bug — a spinlock timeout in `tccd` is not something application code normally causes intentionally. But the reporter frames the Codex-side behaviour as independently problematic:

- Codex made no attempt to surface the TCC permission error to the user.
- There is no retry backoff: requests re-issued every ~9 ms (110/second) for hours.
- The blocking-thread pool filled completely, leaving the daemon unable to do anything else.
- The user noticed nothing until the machine panicked.

An application that exhausts the kernel's TCC approval queue silently, with no backoff and no user-visible error, has a bug regardless of whether the downstream kernel crash is attributable to macOS.

## Who is affected

This requires a specific configuration: `~/.codex` (or the path that resolves to it) must live on a volume that requires TCC `RemovableVolumes` consent. The reporter moved it there deliberately; a user on a Mac with limited internal storage might do the same thing. It is not an exotic configuration.

If you run Codex on macOS and `~/.codex` is on a network drive, an external SSD, or a symlinked path that crosses a TCC boundary, this issue is worth following.

## Status

As of 30 December 2026, the issue is open and has no response from OpenAI. The holiday engineering freeze is in its thirteenth day. No patch is expected before the new year.
