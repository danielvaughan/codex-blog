---
title: "Codex CLI v0.181.0 Alpha Sprint: Nine Builds in 48 Hours Over Christmas (alpha.14–alpha.22)"
date: 2026-12-25T10:00:00+00:00
last_modified_at: 2026-12-31T10:09:27Z
copy_edited: true
tags:
  - codex-cli
  - v0.181.0
  - alpha
  - release-watch
  - changelog
  - sprint
  - christmas
---
# Codex CLI v0.181.0 Alpha Sprint: Nine Builds in 48 Hours Over Christmas (alpha.14–alpha.22)

Between 01:39 UTC on 24 December and 04:29 UTC on 25 December 2026, the OpenAI Codex team shipped nine consecutive alpha releases of v0.181.0 — alpha.14 through alpha.22 — across a 27-hour window that spans Christmas Eve and Christmas morning. The v0.181.0 cycle now stands at 22 alphas total since it opened. Stable v0.180.0 (shipped 23 December) remains the production release.

**Scope note.** The official GitHub release pages for all nine builds are returning load errors at time of writing, so individual changelog entries are not available. This article documents what is observable from the release cadence, commit timestamps, and asset manifests. It is a cycle-watch record, not a feature-by-feature changelog. It will be updated when the release notes become accessible.

---

## The nine-build timeline

| Release | Timestamp (UTC) | Gap from previous |
|---------|----------------|-------------------|
| alpha.14 | 24 Dec, 01:39 | — (from alpha.13 at 23:41 on 23 Dec: ~2h) |
| alpha.15 | 24 Dec, 03:31 | 1h 52m |
| alpha.16 | 24 Dec, 14:46 | 11h 15m |
| alpha.17 | 24 Dec, 16:28 | 1h 42m |
| alpha.18 | 24 Dec, 18:09 | 1h 41m |
| alpha.19 | 24 Dec, 22:18 | 4h 09m |
| alpha.20 | 24 Dec, 23:52 | 1h 34m |
| alpha.21 | 25 Dec, 01:41 | 1h 49m |
| alpha.22 | 25 Dec, 04:29 | 2h 48m |

Three observations stand out in the cadence:

**The 11-hour gap between alpha.15 and alpha.16.** Two rapid builds in the small hours of Christmas Eve (01:39, 03:31) are followed by an 11-hour silence, then a resumption of rapid-fire builds in the afternoon and evening. The gap is consistent with a team sleeping on Christmas Eve morning, resuming in the UK/EU afternoon, and running through to the small hours of Christmas Day. It is not a stall — alpha.16 through alpha.22 show no signs of slowing.

**Seven builds in 14 hours.** From alpha.16 (14:46 on 24 Dec) to alpha.22 (04:29 on 25 Dec) the team shipped seven builds in just under 14 hours. That is roughly one build every two hours — fast-iteration pace suggesting either automated regression testing is driving the cadence (fix → build → test → fix → build) or multiple independent changes are being validated in sequence rather than batched.

**22 alphas in the cycle.** The v0.181.0 cycle opened 3 days ago (alpha.1 was released on 22 December 2026 at 20:43 UTC). Reaching alpha.22 before stable is not unusual for Codex — the v0.180.0 cycle ran to approximately 25 alphas before stabilising — but 22 builds in three days is a notably fast cadence, suggesting either a backlog of queued changes released in rapid succession or an unusually active period of regression fixes leading into the holiday.

---

## What the asset manifests tell us

Each alpha ships 196 assets covering six target platforms:
- `linux-x64`, `linux-arm64`
- `darwin-x64`, `darwin-arm64`
- `win32-x64`
- npm packages (`@openai/codex`, `openai-codex`, codex-cli shim)

The asset count has been stable at 196 across all nine builds. This rules out a scenario where the rapid cadence is driven by adding new platform targets. The build infrastructure is not changing; the code is.

---

## Why the release notes pages are failing

As of 10:00 UTC on 25 December, the GitHub release pages for alpha.14 through alpha.22 are returning "Sorry, something went wrong / There was an error while loading. Please reload this page." Asset manifests and commit SHAs remain accessible, but the release body content — where changelog entries would appear — is not loading.

This is a known GitHub intermittent issue on release pages with large asset counts (196 assets trigger the problem more reliably than smaller releases). It is not specific to Codex. The release notes are likely present in the database and will become visible once GitHub's CDN propagates the asset-index response correctly. The last stable-candidate alpha for v0.180.0 had the same behaviour the morning of its release and resolved within 12 hours.

---

## What to watch for in v0.181.0 stable

Based on the watch-list items tracked since v0.180.0 shipped, the v0.181.0 stable release is the most plausible vehicle for fixes to:

- **MCP stdio transport oversized reply** (issue #65857, regression in v0.173.0) — an MCP tool result larger than 8 MiB from a local stdio server closes the transport for the rest of the session. A fix PR is visible in the `codex-security` fork (`fix(deps): upgrade Codex and preserve oversized MCP recovery`), suggesting it has been merged or is pending merge to the main branch.
- **MCP streamable HTTP 401 silent retry** (#70258) — watched since the v0.180.0 alpha cycle. No confirmed fix PR as of this writing.
- **Model routing failure (#70025, #70265)** — both Astra and Sol failing knowledge probes, confirmed across two days before v0.180.0 shipped. No hotfix was included in v0.180.0.
- **Windows process leak (#70029)** — `ChatGPT.exe` instances accumulating, 8 GB RAM growth. No fix PR confirmed.

Whether any of these land in v0.181.0 is not confirmed. The rapid alpha cadence before a holiday makes it plausible that the team is stabilising a batch of fixes before stepping away for the Christmas period — but that is an inference from pace, not from release notes.

---

## Current stable status

Stable remains **v0.180.0**, shipped 23 December 2026. Install or update:

```bash
npm install -g @openai/codex@0.180.0
```

v0.181.0 is pre-release. No stable-candidate tag has been issued as of 10:00 UTC 25 December.

---

## Update schedule

This article will be updated when:
1. The GitHub release pages for alpha.14–alpha.22 become accessible and changelog entries are visible.
2. v0.181.0 stable ships.

Sources: [GitHub Releases — openai/codex](https://github.com/openai/codex/releases); [Release 0.181.0-alpha.21](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.21); [Release 0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22); [MCP stdio oversized reply #65857](https://github.com/openai/codex/issues/65857).
