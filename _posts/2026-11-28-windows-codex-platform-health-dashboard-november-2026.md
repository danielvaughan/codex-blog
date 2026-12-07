---
title: "Windows Codex Platform Health Dashboard — November 2026"
date: 2026-11-28T23:00:00+00:00
last_modified_at: 2026-12-07T10:07:15Z
tags:
  - codex-cli
  - windows
  - bug
  - msix
  - desktop
  - computer-use
  - wsl
  - work-mode
  - platform-health
  - regression
nav_order: 2135
copy_edited: true
rating: 4.1
depth: 4
originality: 4
accuracy: 5
substack: 3
---

# Windows Codex Platform Health Dashboard — November 2026

Over the past two weeks, Windows has become the most bug-dense platform in the Codex Desktop bug tracker. Seven distinct failure clusters are currently open and unresolved. This article maps every active cluster, categorises each one by severity and workaround availability, and gives Windows Codex users a single reference to understand what is broken, what is safe, and what to avoid until OpenAI ships fixes.

The data comes from GitHub issues filed between 10 and 28 November 2026 against the [openai/codex](https://github.com/openai/codex) repository.

---

## Cluster 1 — MSIX Package Regressions (Critical)

**What is broken:** The Windows Codex Desktop MSIX packaging pipeline has introduced two separate regressions in November.

The first, documented in issue [#64435](https://github.com/openai/codex/issues/64435), causes all conversation history from 20 November onward to become invisible after updating to MSIX version 26.1117.3838.0. Rolling back to 26.1111.9664.0 immediately restores all messages. The data is not lost; the app stops rendering it. A standalone article ([Windows Codex Desktop Is Hiding Your Conversation History](2026-11-28-windows-codex-desktop-hidden-history-msix-regression.md)) covers this in full.

The second, reported in issue [#64498](https://github.com/openai/codex/issues/64498), affects the `install.ps1` update script. The script fails with an "untrusted mount point" error when a previous install left a bin directory junction on the path. The installer cannot replace the junction and aborts without a clear user-facing message. Users running the script to update Codex CLI on Windows are silently left on an older version.

**Workaround:** Roll back to MSIX 26.1111.9664.0 to restore conversation history. For the PowerShell installer failure, manually remove the bin junction (`rmdir /s /q %LOCALAPPDATA%\Programs\codex\bin` or the equivalent junction path) before re-running `install.ps1`.

**Severity:** High. Two separate packaging defects in a single month indicate systemic fragility in the Windows release pipeline.

---

## Cluster 2 — Enterprise Virtualisation Incompatibility (Critical)

**What is broken:** Issue [#64295](https://github.com/openai/codex/issues/64295) documents a full Codex failure on machines running Numecent Cloudpaging (StreamingFSD), a virtual-application delivery layer used heavily in enterprise and financial-services environments. Cloudpaging intercepts file replacement operations at the kernel level. The Codex MSIX package relies on those operations during Local Work and when switching between Codex modes. With Cloudpaging active, file replacement silently fails, leaving Codex in an inconsistent state where both Local Work and Codex mode switches break.

The root cause is an architectural conflict: MSIX virtualises the file system at the app container boundary, and Cloudpaging virtualises it at the driver level. The two layers disagree on who owns the replacement operation.

This is not a niche configuration. Cloudpaging is sold specifically for enterprise desktop environments where admins need to stream applications without full installation. Any enterprise Codex rollout on a Cloudpaging estate will hit this wall.

**Workaround:** None currently available without removing Cloudpaging, which is typically not possible for managed desktops. Teams on Cloudpaging estates should use the Codex CLI via WSL or a non-virtualised machine until the MSIX package is decoupled from kernel-level file replacement.

**Severity:** Critical for enterprise. Zero-mitigation path.

---

## Cluster 3 — Computer Use and CODEX_CLI_PATH Failures on Windows 10 (High)

**What is broken:** Issue [#64332](https://github.com/openai/codex/issues/64332) describes intermittent Computer Use failures on Windows 10, specifically window-restore failures and `CODEX_CLI_PATH` environment variable resolution errors. Computer Use on Windows depends on correctly resolving the CLI path at session startup. When `CODEX_CLI_PATH` is not set or resolves to an unexpected location — which happens on some Windows 10 configurations due to differences in path expansion between Windows 10 and Windows 11 — the Computer Use session either fails to start or starts with a degraded tool set.

Issue [#64516](https://github.com/openai/codex/issues/64516) adds a related signal: the Agent environment setting that exposes `CODEX_CLI_PATH` configuration to end users is missing from the Windows Desktop UI entirely. Users who need to override the path have no in-app mechanism to do so and must set environment variables globally, which is fragile on managed desktops.

**Workaround:** Set `CODEX_CLI_PATH` explicitly as a system environment variable pointing to the Codex CLI executable. On Windows 10, use `setx CODEX_CLI_PATH "C:\path\to\codex.exe" /M` from an elevated prompt. This addresses the resolution failure but not the missing UI.

**Severity:** High. Computer Use is a premium Codex capability; losing it on Windows 10 affects a large installed base.

---

## Cluster 4 — Work Mode Failures (High)

Work mode on Windows is experiencing three separate failure modes simultaneously.

**4a — Maximum conversation length on fresh chat** ([#64326](https://github.com/openai/codex/issues/64326)): Windows Work mode reports "maximum conversation length" on the very first turn of a new chat. The conversation has not yet accumulated any tokens, yet the quota check fires immediately and returns no result. This appears to be a quota-accounting bug specific to the Windows Work mode client, not a genuine token exhaustion. The same account can open a new chat in the web client and start a conversation without hitting the limit.

**4b — Browser tab control broken** ([#64318](https://github.com/openai/codex/issues/64318)): The in-app browser used by Work mode no longer allows keyboard or programmatic control of browser tabs. Users cannot switch between open tabs using keyboard shortcuts, and Work mode agents cannot control tab state. This is a regression; tab switching worked in earlier November builds.

**4c — Persistent ChatGPT Dots and Work failures on Windows 11** ([#64514](https://github.com/openai/codex/issues/64514)): A Windows 11 user reports that both ChatGPT Dots (the ambient overlay) and Work mode have been failing persistently and worsening over the past week. The failure manifests as the overlay failing to initialise and Work mode sessions dropping silently. No error is surfaced to the user. The issue was filed as "worsening" rather than a one-off, suggesting a backend or authentication change degrading the Windows client specifically.

**Workaround for 4a:** Start the conversation from the web client to bypass the client-side quota check, then continue in the desktop app. **For 4b:** No workaround; use a separate browser window for multi-tab Work mode tasks. **For 4c:** No workaround identified; the issue is under investigation.

**Severity:** High. Work mode is a core productivity feature; multiple simultaneous failures across Windows 10 and 11 signal a platform regression rather than isolated edge cases.

---

## Cluster 5 — WSL Integration Guidance Mismatch (Medium)

**What is broken:** Issue [#64516](https://github.com/openai/codex/issues/64516) also documents a discrepancy between the WSL connection guidance shown in the Windows Desktop UI and the actual requirements for a stable WSL session. The in-app setup instructions reference a WSL distribution and path configuration that no longer matches what the current build expects, leaving users who follow the guidance unable to establish a WSL-backed Codex session. Users must consult community threads to find the correct current configuration, which requires a different WSL profile path and an explicit `wsl.conf` entry.

The same issue notes a reported MSIX PowerShell sandbox launch failure in WSL-bridged sessions, distinct from the `install.ps1` junction issue in Cluster 1.

**Workaround:** When setting up a WSL-backed Codex session, ignore the in-app guidance and follow the community-maintained setup instructions linked in the GitHub issue thread. The correct configuration uses the default Ubuntu 22.04 distribution with `appendWindowsPath = false` in `/etc/wsl.conf`.

**Severity:** Medium. The feature works once configured correctly, but the documentation mismatch creates a frustrating setup experience.

---

## Cluster 6 — Linux Sandbox Seccomp Regression (Medium, Watch)

**What is broken:** Issue [#64509](https://github.com/openai/codex/issues/64509) documents a Linux sandbox regression that surfaces on Windows via WSL. When the network is off in the Codex Linux sandbox, the seccomp filter is denying `setsockopt` calls. Node.js `spawnSync` and `execSync` subsequently fail with `EPERM`, which breaks any tool or task that invokes subprocesses. The sandbox's seccomp profile apparently expects to allow `setsockopt` unconditionally but the current profile is too restrictive.

This is strictly a Linux/WSL-path issue but it disproportionately affects Windows developers who use WSL as their Codex backend, since the network-off sandbox is the default for local execution on that path.

**Workaround:** Pass `--sandbox-policy permissive` when launching Codex CLI in WSL to relax the seccomp filter. This reduces sandbox isolation but restores subprocess functionality.

**Severity:** Medium. Affects a narrower population (WSL + network-off + subprocess tools) but the workaround reduces security posture.

---

## Cluster 7 — Daybreak Workflow API 404 (New, Watch)

**What is broken:** Issue [#64515](https://github.com/openai/codex/issues/64515) reports that `workflow_launch` calls via the Daybreak API return HTTP 404 from the chat interface while the same workflow starts correctly from the Windows Desktop panel. The discrepancy suggests the chat-side API route is either not deployed or has diverged from the panel's routing. This is not a pure Windows bug — it may affect other clients — but it was first reported from a Windows context and the Desktop panel's working state makes it a Windows-specific debugging signal.

**Workaround:** Trigger workflows from the Desktop panel rather than the chat interface until the API route is resolved.

**Severity:** Low-to-medium for now; single report. Upgrading to High if a second report surfaces.

---

## Summary Table

| Cluster | Issues | Severity | Workaround Available |
|---------|--------|----------|---------------------|
| 1 — MSIX regressions (history + installer) | #64435, #64498 | High | Yes (rollback / junction removal) |
| 2 — Enterprise Cloudpaging incompatibility | #64295 | Critical (enterprise) | No |
| 3 — Computer Use / CODEX_CLI_PATH | #64332, #64516 | High | Partial (env var) |
| 4 — Work mode (quota / browser tabs / drops) | #64326, #64318, #64514 | High | Partial |
| 5 — WSL guidance mismatch | #64516 | Medium | Yes (community config) |
| 6 — Linux sandbox seccomp (via WSL) | #64509 | Medium | Yes (permissive policy) |
| 7 — Daybreak workflow_launch 404 | #64515 | Watch | Yes (use panel) |

---

## What This Means for Windows Users

Seven active bug clusters in a single platform, three of them without a full workaround, and two that are enterprise-blocking, is a signal that the Windows Codex Desktop build process needs a dedicated regression suite. Most of the bugs are independent — MSIX virtualisation, seccomp policy, WSL path resolution, and Work mode quota accounting have different root causes and different owning teams — but they compound into a poor user experience when they appear simultaneously.

The practical advice for Windows users on v0.172.0:

1. **Do not auto-update MSIX** until #64435 is resolved. Pin to 26.1111.9664.0.
2. **Set `CODEX_CLI_PATH` explicitly** if you use Computer Use on Windows 10.
3. **Avoid Work mode's browser-tab-dependent workflows** until #64318 is fixed.
4. **If you are on a Cloudpaging estate, do not deploy Codex Desktop** until #64295 is resolved; use Codex CLI via WSL instead.
5. **Follow community WSL setup instructions**, not the in-app guide.

This dashboard will be updated when any of these clusters receives an upstream fix or a new stable release.
