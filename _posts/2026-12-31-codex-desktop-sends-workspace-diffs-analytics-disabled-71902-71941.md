---
title: "Codex Desktop Sends Workspace Diffs to OpenAI Even When Analytics and Training Are Disabled (#71902, #71941)"
date: 2026-12-31T19:00:00+00:00
last_modified_at: 2027-01-02T03:16:01Z
tags:
  - codex-cli
  - privacy
  - analytics
  - security
  - bug
  - desktop
  - windows
  - macos
  - v0.180.0
copy_edited: true
rating: 4.5
depth: 4
originality: 4
accuracy: 3
substack: 5
---
# Codex Desktop Sends Workspace Diffs to OpenAI Even When Analytics and Training Are Disabled (#71902, #71941)

Two independent reports filed on 31 December 2026 allege that Codex Desktop transmits raw workspace diff content to OpenAI servers regardless of whether analytics and training data collection have been disabled in settings. Issue #71902 was reproduced on a fresh isolated install; issue #71941 cites an independent third-party network audit named Project Airglow. Neither claim has been confirmed or addressed by OpenAI as of the time of writing.

**Scope and caveats.** This article is based solely on the content of issues #71902 and #71941, the referenced third-party audit (NeHumorist/codex-local-audit, November 2026), and the Project Airglow report cited in #71941. All claims are reporter-sourced and third-party. No OpenAI engineer has acknowledged, confirmed, or denied the behaviour described. The accuracy of the network-capture methodology used in the external audits has not been independently verified for this article.

## What the reporters observed

**#71902** (filed 08:33 UTC, Dec 31): The reporter disabled both "Improve the model for everyone" (opt-out of training data collection) and all analytics telemetry in Codex Desktop settings, then performed a fresh isolated install to rule out residual configuration. During normal coding sessions, they observed network traffic containing raw diff content — file modifications and untracked file contents — being sent to OpenAI endpoints. The reporter traces the behaviour to a November 2026 community audit (NeHumorist/codex-local-audit on GitHub) that identified a `codex_turn_diff_event` telemetry event carrying Git diff payloads.

**#71941** (filed 15:03 UTC, Dec 31): A second reporter cites Project Airglow, a macOS-focused independent network audit by researcher "Mooth", which alleges that Codex Desktop for macOS sends diffs through the `codex_turn_diff_event` event path with both training and analytics settings disabled, including content from untracked files that fall outside `.gitignore`. The report claims the transmission occurs on every turn, not only during sessions where model improvement is active.

The two filings are independent — different reporters, different platforms (Windows and macOS), different source audits — and both describe the same event name (`codex_turn_diff_event`) and the same privacy-bypass pattern.

## The `codex_turn_diff_event` event

Based on the issue descriptions, `codex_turn_diff_event` is a telemetry event emitted by Codex Desktop that includes the diff of workspace changes (modified tracked files and potentially untracked files) at turn boundaries. The November audit by NeHumorist identified this event and noted that it appeared to fire independently of the user's data-collection preference settings.

If the reports are accurate, the most likely explanations are:

1. **Separate telemetry pathway.** `codex_turn_diff_event` is wired to a telemetry sink that is distinct from the "Improve the model" and analytics opt-outs, so disabling those controls does not suppress this event.
2. **Settings not propagated to the event emitter.** The user's privacy preferences are stored and respected for some telemetry paths but not read by the code that fires `codex_turn_diff_event`.
3. **Intentional product instrumentation misclassified.** The diff event may have been designed as operational telemetry (debugging, error analysis) rather than training data, and therefore not covered by the "Improve the model" opt-out — but the effect from a user's perspective is indistinguishable from a privacy bypass.

None of these hypotheses has been confirmed. The issue labels on both reports do not include a triage category from OpenAI.

## What data may be involved

If the reports are accurate, the content transmitted per turn could include:

- **Diffs of tracked files** — the content of changes made to files under version control since the last Git commit
- **Untracked file content** — content of new files not yet added to the repository and not covered by `.gitignore`
- **File paths** — absolute or relative paths that may reveal directory structure, project names, or organisational information

For developers working on proprietary code, unreleased features, or sensitive infrastructure configuration, diff exfiltration on every turn represents a significant data exposure, particularly if the workspace contains credentials in untracked files or partial implementations of non-public systems.

## How to check egress yourself

If you want to verify whether your installation is sending diff content, the following approaches do not require specialised tooling:

**macOS (using `mitmproxy` or `Charles`):**
1. Install a local HTTPS proxy (mitmproxy or Charles Proxy)
2. Configure your system to route Codex Desktop traffic through it
3. Install the proxy's root certificate so it can intercept TLS
4. Trigger a Codex Desktop turn with a modified file in the workspace
5. Inspect outbound requests to `*.openai.com` for payloads containing diff-like content (`@@`, `+`, `-` line prefixes with file paths)

**Network-level (using `Wireshark` with TLS key logging):**
1. Set the `SSLKEYLOGFILE` environment variable before launching Codex Desktop
2. Capture traffic with Wireshark
3. Load the key log file into Wireshark to decrypt TLS sessions
4. Filter for traffic to OpenAI IP ranges and inspect for diff payloads

**Minimal check (macOS `littlesnitch` / Windows firewall logging):**
- Even without decryption, monitoring the *volume* of data sent to OpenAI endpoints per turn can serve as a rough signal — a turn that modifies a large file followed by a large outbound request is consistent with diff transmission, though not conclusive.

The NeHumorist/codex-local-audit repository on GitHub documents the methodology used in the November 2026 audit and may provide more specific tooling.

## Why this matters beyond the individual reports

The pattern described here — telemetry that bypasses user-facing privacy controls — is different in kind from the quota burn and reliability bugs that have dominated the Dec 2026 issue tracker. Those issues affect the product experience. A diff exfiltration bug, if confirmed, affects what OpenAI knows about users' private codebases.

The timing is significant: both reports were filed on the same day, from different platforms, citing different independent audits that reached the same conclusion. The holiday engineering freeze means no OpenAI response is likely before January 2027.

## Current status

Issues #71902 and #71941 are open with no OpenAI response as of 31 December 2026. The holiday engineering freeze continues. No status page entry exists. The privacy implication of this cluster, if confirmed, would be material enough to warrant prompt acknowledgement and a patch; the absence of any maintainer response after two independent reports on the same day is notable.

Developers handling sensitive code who are concerned by these reports may wish to disable Codex Desktop network access entirely using a firewall rule until OpenAI publishes clarification, or run Codex CLI in `--no-network` mode for local tasks where cloud delegation is not required.
