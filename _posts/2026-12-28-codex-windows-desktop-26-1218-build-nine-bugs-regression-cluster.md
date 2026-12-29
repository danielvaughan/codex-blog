---
title: "Codex Windows Desktop 26.1218: Thirteen Bugs Traced to a Single Build"
date: 2026-12-28T11:30:00+00:00
last_modified_at: 2026-12-29T03:12:03Z
copy_edited: true
tags:
  - codex-cli
  - windows
  - desktop-app
  - regression
  - build
  - community-report
  - sandbox
  - session-management
  - v0.180.0
---
# Codex Windows Desktop 26.1218: Thirteen Bugs Traced to a Single Build

The Codex Windows Desktop app has accumulated thirteen GitHub issues traceable to the "26.1218" build — a Windows-specific release shipped on 18 December 2026. The issues span session management, tool calls, sandbox behaviour, UI state, and crash on launch. No single bug is catastrophic in isolation. Taken together, they represent a systematic quality regression in a single build that shipped ten days ago and has not been patched.

**Scope.** This article covers GitHub issues #71291, #71296, #71297, #71301, #71305, #71307, #71309, #71316, #71318 (filed 28 December, identified in the 06:00 UTC changelog sweep) and #71327, #71328, #71330, #71332 (filed later on 28 December, identified in the 09:30 UTC sweep). Issue summaries are drawn from the changelog sweeps; full issue text was not read in all cases. Build version "26.1218" appears in multiple issue titles and labels; no official release notes for this build have been located. All figures are as reported by the users who filed them. No official cause has been confirmed by OpenAI.

## The build

"26.1218" refers to a Windows Desktop app build dated 18 December 2026. It is not the same versioning scheme as the Codex CLI (`rust-v0.18x.x`); the Windows Desktop app uses a date-based build identifier. The 26.1218 build appears to have introduced changes across several subsystems simultaneously, without all of those changes being adequately tested before release.

The absence of public release notes for this build makes it impossible to determine what was intentionally changed versus what regressed. That absence is itself part of the story: users are filing bugs against a build they cannot read a changelog for.

## The bugs

### Session and thread management

**#71318 — Background `thread_summary` events drop to zero.** After the 26.1218 build, the background process that generates thread summaries has stopped producing events. Users who rely on summaries for navigating conversation history are losing that functionality silently.

**#71316 — Agent repeatedly calls `list_threads` with unsupported `local projectId`.** The agent is issuing `list_threads` calls with a local project identifier that the server does not support. The result is repeated failed tool calls — a feedback loop that burns turns and produces no useful output. The issue is labelled `model-behavior`, `tool-calls`, `session`, and `windows-os`, suggesting the problem is specific to how the Windows Desktop app passes project context to the underlying model.

**#71307 — Automatic conversation title generation fails.** New conversations are not receiving auto-generated titles on the 26.1218 build. This is a low-severity regression on its own, but it compounds the navigability problems caused by #71318: users lose both summaries and titles.

**#71291 — Repeated "Error in message stream" interrupts chat.** The chat interface on Windows Desktop 26.1218 is surfacing repeated "Error in message stream" errors that interrupt active conversations. The issue carries `app`, `bug`, and `windows-os` labels, confirming it has been reproduced as a build-specific regression rather than a transient network event. Stream interruptions during a multi-turn session can cause partial output loss and force the developer to re-establish accumulated context from scratch.

**#71332 — Stop button briefly disables then returns in nested side chat.** The Stop control enters a momentary disabled state in a stuck nested side chat context. A stuck side chat that cannot be interrupted is a session-management failure; a Stop button that appears disabled compounds it.

### UI and content display

**#71309 — Raw `:codex-annotation` markers leak into responses.** The annotation rendering pipeline is not stripping its own markup before displaying responses to users. Raw `:codex-annotation` markers are appearing inline in generated text and truncating the visible response. This is a rendering bug with a direct impact on the legibility of every response that contains an annotation.

**#71305 — Composer predictions disappeared.** The input composer's predictive-text functionality has stopped appearing after a week of normal use. The issue was filed after a period of regression rather than immediately after the build — the predictor was available after 26.1218 shipped and has since stopped working. This suggests a state-corruption or caching issue rather than a clean feature removal.

**#71330 — Input prediction toggle missing for some accounts.** A related but distinct issue: the toggle that controls input prediction is not visible for some accounts. Whether this is the same underlying bug as #71305 or a separate permission/configuration issue is not clear from the available summaries.

**#71327 — Desktop app crashes on startup after exiting while maximised.** The app fails to launch after a session that was closed in a maximised state. A startup crash is the most user-visible class of bug — the developer cannot use the app at all until the state is cleared. The fact that the trigger is as ordinary as "exit while maximised" suggests a window-state serialisation bug in the 26.1218 build.

### Computer use and browser integration

**#71328 — In-app browser and computer-use fail to start with MXC permission path error.** The in-app browser and computer-use features fail to initialise, returning an error referencing an MXC permission path. This disables two of the Windows Desktop app's higher-value capabilities in a single failure. "MXC" is not a documented Codex path; the error message is opaque to the user and provides no recovery guidance.

### Sandbox behaviour

**#71297 — Windows sandbox injects `GIT_CONFIG` variables.** The Codex Windows sandbox is injecting `GIT_CONFIG` environment variables into the sandboxed shell. This is unexpected and potentially security-relevant: `GIT_CONFIG` injection can alter the behaviour of git operations in ways the developer did not intend or consent to. The issue is labelled `sandbox` and `security`, which is appropriate. It is the clearest safety-adjacent regression in the cluster.

### Plugin and skill management

**#71296 — Remote plugin install fails on zero-dated bundle.** A remote plugin bundle with a zero date (epoch) fails to install. The error appears to be in the installation path's date-validation logic, which is rejecting a valid bundle because of an edge case in the date field. Remote plugin installation is core functionality for Windows Desktop users who rely on community or enterprise plugins.

### Audio

**#71301 — Dictation crash leaves audio ducked.** The dictation feature crashes during use and leaves the system audio in a "ducked" (reduced volume) state. Audio ducking is applied by Windows when a recording session is active; a crash that does not clean up the ducking state leaves the developer's entire system audio at reduced volume until they manually reset it. This is not a Codex-specific audio problem — it is a resource-cleanup failure that leaks into the host operating system.

## Pattern analysis

Thirteen bugs from a single build, filed across a 36-hour window, points to a release that was not comprehensively tested on Windows before shipping. The distribution across subsystems — session management, rendering, sandbox, audio, plugins, computer use — is wider than would be expected from a focused feature release. A build that touches this many systems simultaneously and ships without adequate regression testing will produce exactly this pattern.

The specific timing is also notable. The 26.1218 build shipped on 18 December — four days before the Dec 22 start of the holiday engineering freeze. Issues from this build appear to have been filed steadily across the Christmas period rather than in a burst immediately after release. The steady filing cadence suggests users are only now returning to work and discovering the regressions, rather than all having been blocked from day one.

The `GIT_CONFIG` injection issue (#71297) warrants particular attention. Environment variable injection in a sandboxed shell is a broader class of problem than a UI rendering bug. If the sandbox is injecting `GIT_CONFIG` values that the developer did not set, it raises the question of what other environment variables the sandbox may be setting or overriding, and whether those changes could affect the security or integrity of operations performed inside the sandbox.

## What has not happened

No patch build has been issued for the 26.1218 regression. No issue in the cluster carries an official response. The holiday engineering freeze is the most likely explanation: the team that owns the Windows Desktop app will not ship a hotfix build between Christmas and New Year. But the freeze ends shortly, and the thirteen-issue cluster will be one of the first items waiting for the Windows team when it does.

---

[^1]: See: ["Three Releases, Three Windows Regressions"](https://danielvaughan.com/codex-resources/articles/2026-11-01-three-releases-three-windows-regressions-codex-cli-platform-reliability/) (1 November 2026) for earlier context on Windows Desktop build quality.
