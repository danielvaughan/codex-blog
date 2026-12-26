---
title: "The Chat/Work Merger Broke Plus Quota: Unexpected Instant Charges and No Manual Reset"
date: 2026-12-22T17:00:00+00:00
last_modified_at: 2026-12-26T13:05:00Z
tags:
  - codex-cli
  - quota
  - billing
  - plus
  - plan-merger
  - instant
  - community-report
  - v0.179.0
copy_edited: true
---
# The Chat/Work Merger Broke Plus Quota: Unexpected Instant Charges and No Manual Reset

The merger of OpenAI's Chat and Work plans, which was intended to simplify the subscription tier structure, has introduced a quota regression that is hitting Plus subscribers hard. Issue #70128 documents the clearest statement yet of what has changed: unexpected Instant charges are appearing in accounts that were not using the Instant tier before, and the manual reset option — which allowed users to clear their usage counter between sessions — has been silently removed.

**Scope.** This article is based on GitHub issue #70128 and the surrounding forum discussion as summarised in the internal changelog sweep on 22 December 2026. The issue was not read directly. All figures and observations are as reported by the community. No OpenAI response has been confirmed in any tracked thread as of the time of writing.

## What changed when Chat and Work merged

Until recently, Codex CLI Plus users operated under a shared quota that covered both ChatGPT conversations and Codex/Work sessions. The merger consolidated these into a single combined plan. The stated goal was simplicity — one subscription, one limit, one place to monitor usage.

In practice, the consolidation has introduced at least two regressions for Plus users.

**Unexpected Instant charges.** The Instant tier is a pay-as-you-go overlay on top of the included allowance — it activates when the base quota is exhausted and bills per message rather than per period. Under the pre-merger structure, users had a reasonably clear sense of when they were approaching that threshold. After the merger, some Plus users are reporting Instant charges appearing without any apparent exhaustion of the base allowance. The quota meter appears to show remaining capacity, yet billing at the Instant rate is occurring.

The likely mechanism is that the merged accounting is treating some categories of usage — possibly Codex/Work turns that were previously counted separately — as already outside the base allowance. The result is that users encounter Instant billing earlier than expected, without the warning they relied on to adjust behaviour.

**Manual reset removed.** A less visible but equally consequential change is the removal of the manual reset option. Under the pre-merger plan, Plus subscribers could trigger a manual reset of their usage counter, which was useful when the counter had drifted from actual consumption — a known problem documented across dozens of issues. The reset gave users a practical escape valve when the quota accounting went wrong.

After the merger, that escape valve is gone. Users who encounter a miscounted quota now have no self-service remedy. Combined with the ongoing reports of bidirectional quota movement (#70044) and cold-start consumption (#69340), the removal of manual reset leaves users with fewer tools to manage a system that is demonstrably unreliable.

## The forum backdrop

The merger regression is arriving into an already-fraught conversation. The Rate Limit Discussion Thread on the OpenAI developer community forum has reached 1,085 posts as of 22 December — the longest sustained community protest thread in the Codex CLI era. A separate thread titled "6.3 Astra Pro Unusable" has accumulated 25 posts. No OpenAI team member has responded in either thread.

The community's read of the situation is consistent: the quota system has been in a degraded state for six weeks, the merger made it worse, and the December 23 auto-switch from GPT-5.6 Sol/Terra to GPT-6.2/6.1 is about to change the burn rate again without user consent.

## What this means in practice

For Plus subscribers, the immediate practical impact of issue #70128 is threefold:

1. **Monitor billing, not just the quota meter.** If Instant charges are appearing while the meter still shows positive balance, the meter is not a reliable indicator of when paid billing will begin. Check the billing section of your account settings directly, separately from the quota display.

2. **The manual reset is gone.** If your quota counter appears incorrect, there is no longer a self-service way to correct it. The options are to file a support ticket or wait for the counter to reset on its natural cycle.

3. **The Dec 23 switch adds another variable.** Sol 6.2 has been reported to burn allowance faster than Astra 6.3 (#70024). If Instant charges are already appearing unexpectedly, switching to a faster-burning model on Wednesday will compound the problem.

The merger regression is a structural issue rather than a one-off bug. Until OpenAI clarifies how the merged accounting works — specifically, which usage categories are charged against the base allowance and which immediately trigger Instant billing — Plus users are operating without a reliable model of their own costs.

---

[^1]: Issue #70128 — Plus users report severe usage-limit regression, unexpected Instant charges and removal of manual resets after the Chat and Work merger (22 December 2026), as summarised in the internal changelog community signals sweep, 22 December 2026.
[^2]: "6.3 Astra Pro Unusable" — OpenAI Developer Community forum thread (25 posts as of 22 December 2026), as referenced in the internal changelog community signals sweep.
[^3]: Rate Limit Discussion Thread — OpenAI Developer Community forum (1,085 posts as of 22 December 2026), as referenced in the internal changelog community signals sweep.
[^4]: See: ["Your Codex Quota Can Now Jump Up as Well as Down — And Nobody Knows Why"](https://danielvaughan.com/codex-resources/articles/2026-12-22-quota-bidirectional-chaos-allowance-jumping-up-and-down-70044-70024/) (22 December 2026).
