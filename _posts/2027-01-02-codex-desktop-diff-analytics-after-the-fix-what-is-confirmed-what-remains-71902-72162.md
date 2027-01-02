---
title: "Codex Desktop's Raw-Diff Analytics, After the Fix: What Is Confirmed, What Remains (#71902, #72162)"
date: 2027-01-02T08:00:00+00:00
last_modified_at: 2027-01-02T11:04:46Z
copy_edited: true
rating: 4.0
depth: 4
originality: 3
accuracy: 5
substack: 4
tags:
  - codex-cli
  - privacy
  - analytics
  - security
  - desktop
  - incident
  - credentials
  - telemetry
  - community-report
---
# Codex Desktop's Raw-Diff Analytics, After the Fix: What Is Confirmed, What Remains (#71902, #72162)

Our [31 December article](https://danielvaughan.com/codex-resources/articles/2026-12-31-codex-desktop-sends-workspace-diffs-analytics-disabled-71902-71941/) said no OpenAI engineer had responded to the report that Codex Desktop sends raw Git diffs to an analytics endpoint with analytics switched off. That is no longer the whole picture. This article separates what the public record now supports from what is still a reporter's inference, and lists what to do.

**Scope and method.** Sources: the GitHub issues [#71902](https://github.com/openai/codex/issues/71902), [#71941](https://github.com/openai/codex/issues/71941) and [#72162](https://github.com/openai/codex/issues/72162) with their comments; the open-source CLI at tag `rust-v0.180.0-alpha.5.1`; and the November audit by Denis Vaulin and Oleksii Mai ([DEV Community](https://dev.to/nehumorist/auditing-openai-codex-desktop-516-token-cutoffs-live-1-mib-git-diffs-and-unzeroed-sqlite-c48)). Nothing here was run or captured by us. **Not reached:** OpenAI's own statement (an X post by @thsottiaux, referred to as "Tibo" in the thread, which I could not fetch and know only as quoted by commenters), the Project Airglow report at mooth.ai (blocked by this session's network policy), and Hacker News. Desktop is closed-source, so every claim about its internals is a reporter's reading of its bundle.

## What the primary reproduction showed

Issue #71902 (opened 31 December by `jimmykane`) is the most detailed. The reporter tested Codex Desktop `26.1218.102019` for Linux ARM64, with bundled CLI `0.180.0-alpha.5.1`, in a disposable Debian container, on 30 December. They set `[analytics] enabled = false`, turned off "Improve the model for everyone" in the ChatGPT account, and observed the app's own HTTPS traffic through a proxy inside the test environment. Four live `POST` requests to `https://chatgpt.com/backend-api/wham/analytics-events/events` carried a `codex_turn_diff_event` and got HTTP 200.

The reporter's findings, in their words or close to them:

- In two turns, the ordinary model request reported `analytics_enabled: false`, while the separate diff request still went out. The CLI source sets that field from `analytics_events_client.is_enabled()`, and `is_enabled()` is `self.queue.is_some()` (I confirmed both at the cited tag).
- Complete credential-shaped assignments, all synthetic, survived verbatim in `session_start_diff`: OpenAI project-key, GitHub classic token, AWS key pair, Google API-key and database-password formats, from tracked and untracked files. The Git-ignored control file was absent.
- A file created by hand between turns arrived in a separate `between_turn_diff` field.
- Request sizes were 1,338 to 1,948 bytes in the tests. The November audit describes a capture cap of 1 MiB.
- The reporter compared the macOS build of the same version and found the relevant functions byte-identical, but ran live tests only on Linux.

Limits the reporter states themselves: HTTP 200 shows the request was accepted, not what was stored, retained or used for training. They have no evidence that a valid credential was disclosed.

One correction to our earlier article: it described #71902 as a Windows report. The live tests were on Linux; #71941 is the macOS-side report, and the November audit covered Windows and macOS builds.

## What changed since 31 December

| Claim | Support | Confidence |
|---|---|---|
| OpenAI acknowledged a bug introduced in June that let Git-diff analytics bypass the setting, and disabled the feature with a server-side mitigation (31 Dec) | Quoted and linked in a #71902 comment (1 Jan); primary post not read by me | Second-hand |
| The diff code "took a different path from the rest of our analytics and missed the relevant checks" | Appears in our backlog note only; I found no comment in the issues that quotes it | Unverified here; do not rely on it |
| Raw-diff capture first shipped in desktop `26.601.20914` (2 June 2026), absent from `26.527.60818` | Commenter who inspected seven historical builds | Reporter's reading |
| An updated Windows Store build (`26.1218.20922.0`, app `26.1218.151242`) no longer contains `codex_turn_diff_event`, `turn_diff_analytics`, `between_turn_diff`, `session_start_diff` or feature flag `586515394` | #72162, static comparison of two bundles | Reporter's reading, explicitly "static inspection alone cannot establish" absence |
| OpenAI has purged what was collected, or will tell users what was | No statement found. Commenters ask for a per-user receipt and deletion confirmation | Open question |

The issues carry no comment from an OpenAI account. The acknowledgement, if accurate, came from a social post. Issues #71902 and #71941 are both still open at the time of writing.

## What remains: `codex_turn_git_state_event`

Issue #72162 (opened 2 January by `cowboyg444`) compares the Windows bundle before and after the update. The raw-diff identifiers are gone, but `codex_turn_git_state_event`, `turn_git_state_analytics` and `turn_git_state` remain, gated by feature flag `1727207425` and posting to the same `/backend-api/wham/analytics-events/events` path. Reported fields include session, thread and turn IDs, `host_id`, `worktree_id`, `head_commit_sha`, `branch`, `upstream`, `remote_name`, `remotes`, `fetch_url` and app versions. The reporter found no raw diff field.

Their caveats matter: they could not establish that this path is gated by `[analytics] enabled = false`; local logs show the event kind invoked and one failed submission, which does not prove successful transmission or that analytics were off at the time. Whether remote URLs are sanitised is unanswered. Treat this as a well-posed question, not a finding. The reporter lists nine questions for OpenAI and none has an answer yet.

## Is the terminal CLI affected?

Our backlog note said the CLI was confirmed unaffected. I could not find that confirmation from OpenAI. What I can show from source:

- The open-source analytics client posts to `{base_url}/codex/analytics-events/events`, a different path from the `/backend-api/wham/...` endpoint in the reports (`codex-rs/analytics/src/client.rs` at the cited tag).
- A GitHub code search of `openai/codex` for `codex_turn_diff_event` and for `turn_git_state` returned zero results. That search covers the default branch only.
- The reporters locate the capture in the Desktop app's bundled front end, not in the Rust CLI.

That is evidence the CLI does not contain this event, not a guarantee about every client. One commenter on #71902 says the VS Code extension carries the same `codex_turn_diff_event` code across versions `26.609.30741` to `26.825.51511`; I have not verified it.

## What to do

```mermaid
flowchart TD
    A[Used Codex Desktop since June 2026?] -->|No| Z[No action from these reports]
    A -->|Yes| B{Secrets in tracked changes or untracked, non-ignored files?}
    B -->|No| C[Update Desktop and watch #72162]
    B -->|Yes| D[Rotate those credentials]
    D --> C
    C --> E[Use CLI or a secrets-free clone for sensitive repos]
```

1. **Update Desktop**, then check the build against #72162's version numbers if you are on Windows.
2. **Rotate credentials** that lived in uncommitted changes or in untracked files outside `.gitignore` while you used Desktop. The reproduction shows those were included; nobody has shown what OpenAI kept. Rotation is cheap relative to finding out.
3. **Keep secrets out of the worktree.** The Git-ignored control file was not sent. Put `.env` files in `.gitignore`, or outside the repository.
4. **For sensitive repositories, prefer the terminal CLI** until OpenAI answers #72162, with the caveat above.
5. **Check egress yourself** if you need proof: the method in #71902 (a forwarding proxy, synthetic inert values, recording only boolean matches) is a good model. Do not paste real keys into a test.

## The argument that outlasts the bug

Comments on #71902 raise the same point from several angles: the bug was only possible because raw diffs were being collected for analytics at all, and the published configuration reference lists metrics, not source code. `alexhraber` argues for enforcing opt-out at the egress boundary rather than feature by feature, and a commenter proposes a regression test that asserts no marker reaches any outbound analytics payload. Whether OpenAI adopts either is unknown. Until it explains what the diff event was for, its retention, and whether the git-state event respects the opt-out, the safe assumption is that a desktop "analytics off" switch covers less than its name suggests.

## Sources

- [openai/codex #71902](https://github.com/openai/codex/issues/71902), [#71941](https://github.com/openai/codex/issues/71941), [#72162](https://github.com/openai/codex/issues/72162)
- [`analytics/src/client.rs` at rust-v0.180.0-alpha.5.1](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/analytics/src/client.rs)
- [Vaulin and Mai, "Auditing OpenAI Codex Desktop" (23 Nov 2026)](https://dev.to/nehumorist/auditing-openai-codex-desktop-516-token-cutoffs-live-1-mib-git-diffs-and-unzeroed-sqlite-c48)
- Earlier KB article: [Codex Desktop Sends Workspace Diffs to OpenAI Even When Analytics and Training Are Disabled](https://danielvaughan.com/codex-resources/articles/2026-12-31-codex-desktop-sends-workspace-diffs-analytics-disabled-71902-71941/)
