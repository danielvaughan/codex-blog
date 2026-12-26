---
title: "Skydive on Windows Is Broken: Six Failures in Ninety Minutes"
date: 2026-12-21T12:00:00+00:00
last_modified_at: 2026-12-26T17:05:16Z
tags:
  - skydive
  - windows
  - codex-cli
  - bug
  - v0.179.0
  - community-report
  - entra-id
  - multi-monitor
copy_edited: true
---
# Skydive on Windows Is Broken: Six Failures in Ninety Minutes

Between 18 and 19 December 2026, six distinct Skydive-on-Windows bug reports were filed against the Codex repository in quick succession: #69304, #69305, #69306, #69307, #69314, and #69315.[^1] They arrived within what appears to be a single ninety-minute filing window and cover stale process conflict, input injection failure, Entra ID storage breakage, keyboard shortcut registration stall, a memory write error, and a multi-monitor crash loop. No single issue is a duplicate of another. Taken together they constitute the most concentrated single-component failure cluster reported against Codex in the December 2026 release cycle.

**Scope.** This article reads each issue as filed. I did not reproduce any of these failures, did not read the Skydive source code, and have no visibility into whether the OpenAI team has triaged, confirmed, or begun fixing any of them. All descriptions of internal behaviour are inferences from the issue text. The six issues listed above are on Windows 10 Pro and Windows 11; the macOS Skydive experience is out of scope here.

## What Skydive is and why Windows is harder

Skydive is Codex's screen-capture and annotation subsystem for the desktop application. It allows Codex agents to see the user's screen and interact with running applications — clicking, typing, and reading visual output — without relying solely on what the user pastes into the conversation. On macOS it uses native accessibility APIs that are well-understood. On Windows it must navigate a substantially more complex permissions landscape: UIAccess privileges, the Windows accessibility infrastructure, the Win32 input injection API, the Windows App Package identity model (for Microsoft Store installs), and — in enterprise contexts — Microsoft Entra ID identity overlays on file-system ACLs. Each of those surfaces is a failure point, and all six December issues expose a different one.

## Issue #69304: stale process blocks new launch

The first issue describes a race between two `Skydive.exe` instances.[^2] The original parent process had exited at some earlier point, but the `Skydive.exe` it spawned did not exit with it and continued running as an orphaned background process. When the user later opened Skydive from the ChatGPT desktop, a new `Skydive.exe` appeared, established a local settings pipe, and then — within about eight seconds — both the new process and its pipe were gone. The orphaned older instance remained.

The symptoms match a named-pipe conflict: the new process tried to open a settings connection but found a pipe with the same name already held by the older instance, failed to claim it, and exited. The error message shown was `Skydive closed its settings connection.` The fix in this case was straightforward — manually killing the orphaned process restored Skydive immediately — but the issue points to a lifecycle gap. Skydive does not appear to check for or clean up orphaned predecessors at launch, and it does not emit a user-readable explanation when it exits due to a pipe conflict rather than a true failure.

## Issue #69305: input injection unconfirmed

The second issue describes Skydive successfully launching and connecting but failing to deliver clicks and keystrokes reliably.[^3] Actions return `input_delivery_unconfirmed`. Attempted clicks sometimes triggered a context menu instead of activating the intended control. The reporter is on a `\$100 subscription plan` and noted the problem as intermittent — not a complete failure but frequent enough to disrupt agent operation.

`input_delivery_unconfirmed` is a Skydive status code for the case where the input injection call returned without an error but the expected UI state change did not occur within the confirmation window. On Windows, input injection via `SendInput` or the UI Automation `Invoke` pattern is subject to process focus requirements, UAC desktop switching, and application-level input filtering (common in games and some IDEs). Without UIAccess privilege the injecting process cannot send input to elevated processes or to processes on the secure desktop. The issue does not describe the target application — only that the behaviour was intermittent — so a definitive root cause is not available from the report alone.

## Issue #69306: Entra ID identity breaks task storage

The third issue describes a persistent storage failure specific to one Windows user profile.[^4] The user saw `Couldn't load saved tasks` on every launch. A fresh standard Windows account on the same machine, using the same ChatGPT credentials, could load saved tasks without issue.

The resolution — narrowing the permissions of a registered Microsoft Entra ID work account on the task storage path — points to an ACL inheritance problem. When a machine is registered with Entra ID (formerly Azure Active Directory) for work or school use, the work identity can acquire inherited permissions on user-profile directories, sometimes including Full Control. If Skydive's task storage directory ends up with a conflicting permission entry held by the Entra ID identity, the storage subsystem may encounter an unexpected security descriptor on open or lock operations and fail. The fix in this case was user-performed — manually adjusting the extra identity's permissions — but Skydive's error message gave no indication of an ACL conflict; the user diagnosed it independently.

This issue is marked as potentially related to #69243 and #56996, suggesting Entra ID storage interference has surfaced before.

## Issue #69307: Ctrl+Shift+Space does not advance first-time setup

The fourth issue is a first-time setup blocker.[^5] During the keyboard shortcut registration screen — where Skydive asks the user to press Ctrl+Shift+Space to register the global activation shortcut — the keypress does not advance setup. The window stays responsive and the UI renders correctly, but the shortcut is not registered and there is no skip option. The taskbar fallback method does work, suggesting the shortcut capture itself is broken rather than the underlying Skydive component.

Registering a global hotkey on Windows requires calling `RegisterHotKey` (or the equivalent WinRT API for packaged apps) while the registration window has focus. If another application has already claimed Ctrl+Shift+Space globally — a not uncommon combination for IME switching, particularly on East Asian keyboard layouts or with certain input method managers — the registration silently fails and the setup screen receives no event. The setup screen does not appear to handle this case: it neither detects failure nor offers an alternative shortcut. The issue was filed on Windows 11 build 26300.

## Issue #69314: memory write error crashes Skydive.exe

The fifth issue is a low-level crash.[^6] An application error dialog appeared with the message: `The instruction at 0x00007FFC482D49E6 referenced memory at 0x0000000000000024. The memory could not be written.` The dialog offered only `OK to terminate the program`. The reporter is on Windows 10 Pro 22H2 (build 19045.6466) and does not describe a reliable reproduction sequence.

The memory address referenced — `0x0000000000000024` — is a near-null pointer dereference: offset `0x24` (36 bytes) from the null pointer. This is a classic signature of accessing a field within a null struct: the code had a pointer to a structure, the pointer was null (or was set to null after allocation), and the code then tried to write to a field 36 bytes into it. It is not a random heap corruption event. The specific field offset may correspond to a known member of a Skydive-internal type, but without symbol information that is not determinable from the issue text alone. The error on Windows 10 Pro is consistent with a code path that assumes a Windows 11 API is available; that assumption would produce a null function pointer at the offset corresponding to the API dispatch table entry.

## Issue #69315: multi-monitor annotation crashes then loops

The sixth issue describes a reproducible crash on a two-display setup (RTX 3060, Windows 11 22H2).[^7] The user successfully completed Skydive setup and annotated both monitors. Returning to the primary display after annotating the secondary display caused Skydive to crash. Subsequent launch attempts also crashed, creating a relaunch loop. A separate observation on a Business subscription described similar symptoms when VS Code was running on one display and Skydive was used on the other.

Multi-monitor annotation requires Skydive to composite capture regions from two separate display adapters (or virtual displays), potentially at different DPI scales, and to track input coordinates correctly across the monitor boundary. If the per-monitor DPI-awareness mode is set incorrectly for the Skydive process — common in packaged apps — the coordinate mapping between logical and physical pixels can produce out-of-bounds memory accesses when switching context between monitors. The relaunch loop suggests the crash is writing corrupted state to the persistent Skydive configuration or leaving a half-initialised pipe from the failed session, which the subsequent launch then picks up and fails against. The recovery path — not described in the issue — likely requires clearing Skydive's local state manually.

## What the six reports say together

| Issue | Failure mode | Environment |
|-------|-------------|-------------|
| #69304 | Stale process / pipe conflict | Windows 11 build 26300 |
| #69305 | Input injection unconfirmed | Windows (version not collected) |
| #69306 | Entra ID ACL breaks task storage | Windows (profile + Entra ID) |
| #69307 | Hotkey registration fails at setup | Windows 11 build 26300 |
| #69314 | Memory write error / near-null deref | Windows 10 Pro 22H2 |
| #69315 | Multi-monitor crash loop | Windows 11 22H2, two displays |

None of these is the same bug. They span process lifecycle management, input subsystem permissions, file-system ACL handling, global hotkey registration, memory safety, and multi-display coordinate handling. What they share is a Windows-specific surface area that is clearly receiving less test coverage than the macOS path.

The timing — six reports in roughly ninety minutes — may indicate a community coordination effect (a Reddit thread or Discord message prompting a reporting wave) rather than a sudden new regression. Several of the issues reference build `26.1215.4371.0`, the Microsoft Store package released around 15 December, which aligns with Codex CLI v0.179.0 stable. If that package introduced or exposed any of these failure modes, they would have been reproducible since 17–18 December and may have accumulated before being reported simultaneously.

## Working around the most common failures

For the stale-process issue (#69304): open Task Manager, search for `Skydive.exe`, and end any instances not parented under the current ChatGPT desktop process before launching Skydive.

For the Entra ID storage failure (#69306): review the ACL on `%LOCALAPPDATA%\OpenAI\Codex\tasks` (or equivalent). Remove or restrict any Full Control entry held by an Entra ID work identity that is not the primary sign-in for the machine.

For the first-time setup hotkey stall (#69307): check whether Ctrl+Shift+Space is already globally registered by an IME or another application. Temporarily disabling the competing application and re-running setup is the only reported workaround until Skydive exposes an alternative shortcut configuration.

For the multi-monitor crash loop (#69315): clear Skydive's local state by removing the Skydive configuration directory at `%LOCALAPPDATA%\OpenAI\Skydive` before relaunching. This will reset any corrupted configuration written by the crashed session.

---

[^1]: Issues #69304–#69307 and #69314–#69315 were filed on 18–19 December 2026 against the openai/codex GitHub repository and were surfaced in the December 19 morning changelog sweep.
[^2]: Issue #69304: "Skydive closed its settings connection on launch while an older Skydive.exe is still running." Filed by an unnamed reporter on Windows 11 x64 build 26300.
[^3]: Issue #69305: "Skydive on Windows fails to deliver clicks and keystrokes." Filed by a \$100-plan subscriber on Windows (version not collected).
[^4]: Issue #69306: "Skydive fails to initialize task storage with inherited Full Control for a registered Microsoft Entra ID work account." Noted as potentially related to #69243 and #56996.
[^5]: Issue #69307: "Skydive setup gets stuck at Ctrl+Shift+Space even though the taskbar fallback works." Filed on Windows 11 build 26300.10251, ChatGPT desktop 26.1215.40051.
[^6]: Issue #69314: "Skydive.exe application error: memory could not be written." Filed on Windows 10 Pro 22H2 build 19045.6466.
[^7]: Issue #69315: "Returning to primary display after annotating both monitors crashes, then relaunch loops." Filed on Windows 11 22H2, RTX 3060, two displays.
