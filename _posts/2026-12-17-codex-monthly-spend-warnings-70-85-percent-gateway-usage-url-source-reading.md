---
title: "Codex's 70% and 85% Spend Warnings: They Belong to Gateway Providers, Not Persistent Mode"
date: 2026-12-17T09:00:00+00:00
last_modified_at: 2026-12-26T17:05:16Z
tags:
  - codex-cli
  - spend-limits
  - gateway
  - status
  - usage-notice
  - tui
  - source-reading
copy_edited: true
---
# Codex's 70% and 85% Spend Warnings: They Belong to Gateway Providers, Not Persistent Mode

The backlog idea was an activation guide for Persistent Mode, with one point about `/status` spending alerts at 70% and 85% that you should check before a long run. I could not source the Persistent Mode parts (the `/persistent` toggle, the subscription tiers, the drift claims), because the videos behind them are not primary sources and I found no `/persistent` command in the code. The spending alerts are real, though, and the source says something narrower than the idea assumed: they are for **providers that report a monthly USD limit** (managed gateways), not for a ChatGPT plan or for Persistent Mode. I read `openai/codex` at `d28136c` (17 December 2026) in a local checkout, plus PR #66772 through the GitHub API. I did not run Codex, I did not read the documentation site, and I did not watch the videos.

## Where the 70% and 85% come from

PR #66772, "Warn about approaching monthly provider spend limits in the TUI", merged on 10 December 2026. Its description says provider usage can report a monthly spend limit in `/status`, and that the change surfaces approaching limits in the chat so users need not check `/status` by hand.[^1] The thresholds are a constant in the TUI: `SPEND_LIMIT_WARNING_THRESHOLDS: [i32; 2] = [70, 85]`.[^2]

## When a warning can fire

`update_provider_spend_warning` bails out, clearing any warning and notice, unless the snapshot has an `individual_limit` that meets four conditions.[^3]

- The unit is `Usd`. A `Credit` unit does not qualify.
- The limit is not the string `"unlimited"`.
- The limit string contains a digit from 1 to 9, so a zero cap does not qualify.
- Its reset time is still in the future.

It also runs only for the `ProviderUsage` snapshot source, the read of a provider's usage endpoint.[^4] That endpoint is configured with `model_providers.<id>.usage_url`. The app-server README says that managed `[gateway]` configurations derive `<base_url>/v1/usage/me`, that built-in OpenAI, GCP and Bedrock providers do not support `usage_url`, and that a first-party thread reads ChatGPT account limits instead.[^5] So on a plain ChatGPT login I would not expect this transcript warning at all. A ChatGPT account has its own rolling-window warnings, covered below.

## What the transcript line looks like

The used percentage is `100 - remaining_percent`, with `remaining_percent` clamped to 0-100. The code picks the highest threshold at or below it, using `rfind` over the two thresholds.[^3] A test in `status_and_layout.rs` walks a \$100 limit through usage values and snapshots the transcript. Only two lines appear:[^6]

```text
⚠ Monthly spend is at 70% ($70.00 of $100.00 used). Run /status for details.
⚠ Monthly spend is at 85% ($85.00 of $100.00 used). Run /status for details.
```

The rules the test pins down:

- **Once per threshold.** 69% is silent, 70% warns, 80% is silent, 85% warns, and a second reading at 85% or one at 90% does not repeat. A warning fires again only when the threshold is higher than the last announced one.[^3][^6]
- **No repeats after a dip.** The test drops to 69% and returns to 90%. The notice disappears and returns without a new warning for the same period.[^6]
- **Jumps show the higher one.** The PR says a refresh that crosses both thresholds shows only the higher warning.[^1] The test checks a new period that starts at 100% used and gets a single `>99%` warning, with `<$0.01 left of $100.00` as the detail.[^6]
- **A new period resets the history.** The remembered warning is dropped if the provider, the reset time or the limit string changes.[^3]
- **Hard stops are excluded.** If `spend_control_reached` is true, no threshold applies, and `usage_notice` returns nothing while the flag is set. In the test the final step sets it and expects no notice.[^3][^6]

## The composer notice

Separately from the transcript line, a one-line notice appears above the composer from 70% used. The test snapshot reads `⚠ monthly spend limit: 10% left · /status` at 88 columns, and `⚠ monthly spend <1% left` at 42.[^6] The line gets bold at 90% used, and from 95% it says "only".[^7] If a rolling window (for example a 5-hour limit) is more heavily used than the monthly spend, the rolling one is shown, and the monthly one returns when it clears.[^6][^7] The code comment notes that 100% alone does not prove a hard stop, since percentages are rounded, which is why the notice reads `<1%` rather than 0%.[^7]

## Thread switches

The warning history follows focus between chats on the same provider, so opening a second thread does not repeat a warning you have already seen.[^8] A test also checks that a new thread shows no monthly notice until fresh provider usage arrives, and that returning to a retained view restores that view's own balance.[^9]

## The rolling windows have different numbers

If you came for a general "check your budget" rule, note that ChatGPT-style rolling windows use `warning_threshold`: 50% for Plus or Team on a window of about five hours (within 5% of 300 minutes), and 75% otherwise.[^7][^10] Those are separate from the 70/85 pair and are shown by the same notice line.

## What this means for a long run

- If you run through a gateway with a USD cap, expect at most two transcript warnings per billing period, and glance at `/status` when they appear. A long unattended run will not stop at the warning, since this is only a notice. I found no code that pauses a session on it.
- If you run on a ChatGPT login, this feature does not apply, so do not tell yourself the 85% alert will catch an overnight run.
- I could not verify any link between these alerts and Persistent Mode or `/goal`. The source reading of `/goal` is in my [15 December article](https://danielvaughan.com/codex-resources/articles/2026-12-15-codex-goal-and-persistent-mode-source-reading-what-a-goal-continues-and-when-it-stops/).

## What I did not check

- Which release first shipped the alerts. The PR merged on 10 December, and the changelog-watch note ties it to the same days as #66752 and #66783, but I did not read release tags.
- What a real gateway returns, or how often the TUI polls `usage_url`. I read tests, not a live endpoint.
- Whether the `/status` card matches the transcript wording outside the snapshots I read.
- The Persistent Mode claims, which remain unsourced.

## Sources

[^1]: PR #66772, "Warn about approaching monthly provider spend limits in the TUI", merged 2026-12-10 (https://github.com/openai/codex/pull/66772).
[^2]: `codex-rs/tui/src/chatwidget/usage_notice.rs`, `SPEND_LIMIT_WARNING_THRESHOLDS`, line 19 (`openai/codex` at `d28136c`).
[^3]: `usage_notice.rs`, `update_provider_spend_warning` and `SpendWarning`, lines 205-262, and `usage_notice`, lines 267-276.
[^4]: `codex-rs/tui/src/chatwidget/rate_limits.rs`, `cache_rate_limit_snapshot`, lines 550-553, and `on_provider_usage_read`.
[^5]: `codex-rs/app-server/README.md`, "Provider spend in account usage reads", from line 1151.
[^6]: `codex-rs/tui/src/chatwidget/tests/status_and_layout.rs`, test `provider_monthly_spend_warns_once_per_threshold_and_refreshes_the_notice`, line 1587.
[^7]: `usage_notice.rs`, `UsageNoticeState::line` (lines 47-125) and `warning_threshold`, line 187.
[^8]: `usage_notice.rs`, `inherit_provider_spend_warning`.
[^9]: `codex-rs/tui/src/app/tests/rate_limits.rs`, test `monthly_provider_notice_waits_for_fresh_spend_after_a_thread_switch`, line 162.
[^10]: `codex-rs/tui/src/chatwidget/usage_notice_tests.rs`, the `warning_threshold` cases around line 139, and `is_approximate_window` in `rate_limits.rs`, line 144.
