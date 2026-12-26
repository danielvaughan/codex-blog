---
title: "The /usage Dashboard: A Complete Guide (Codex CLI v0.156.0)"
date: 2026-12-25T09:00:00+00:00
last_modified_at: 2026-12-26T13:05:00Z
copy_edited: true
tags:
  - codex-cli
  - v0.156.0
  - usage
  - token-budget
  - cost
  - sprint-delta
  - codex-queue
  - tui
  - cost-governance
---

# The /usage Dashboard: A Complete Guide (Codex CLI v0.156.0)

Before v0.156.0, there was no built-in way to see what Codex CLI was spending. You could read session JSONL logs, check the OpenAI web console, or run third-party tools such as ccusage — but nothing was available from inside the terminal during a session. The `/usage` command, shipped in v0.156.0 on 22 September 2026, changed that.[^1] This article covers what `/usage` shows, how to use it effectively, what it deliberately omits, and how it fits alongside `codex queue` for teams managing cost at scale.

---

## What `/usage` Shows

Typing `/usage` at the Codex CLI prompt opens a full-screen TUI panel scoped to the current **account**. The panel has three sections:

**Token totals.** A cumulative breakdown of prompt and completion tokens consumed under the authenticated account, grouped by model. If you are running multiple model profiles — Sol for planning passes, Luna for fast edits, Astra for long-horizon tasks — the totals are reported separately for each. There is no session boundary in this view: the numbers are lifetime-to-date for the account, refreshed on each `/usage` invocation.

**Plugin and skill activity.** For each installed plugin or skill that has been active during recent sessions, the dashboard shows invocation count and estimated token overhead. This matters because plugins vary enormously in token cost — an MCP plugin that returns large structured payloads on every tool call adds to prompt-token counts in ways that raw model selection does not reveal. Before v0.156.0 this cost was invisible at the TUI layer.[^2]

**Usage trend lines.** A sparkline visualisation of token consumption over the preceding seven days, again at account scope. The trend line makes rate changes visible — a configuration change that doubled multi-agent concurrency, a plugin migration, or a switch to a heavier model profile all leave a visible signature in the trend.

The dashboard is read-only. It does not expose rate-limit configuration, billing settings, or current session details. Those remain in the OpenAI web console and in `config.yaml` respectively.

---

## The Sprint-Delta Methodology

The most practically useful pattern for `/usage` is to run it twice per work session: once at the start, once at the end. The difference between the two readings gives you the **sprint delta** — what a single focused coding session actually cost.

```text
# Session start — note the token totals
/usage

# ... do the actual work ...

# Session end — note the new totals and compute the delta
/usage
```

This habit addresses a common failure mode in agentic development: engineers know that running multiple parallel agents is more expensive than single-agent sessions, but they rarely measure *how much* more. The sprint delta gives that measurement without leaving the tool.

Sprint delta data is the input you need to tune two key configuration parameters:

- **`rollout_budget.limit_tokens`** in `config.yaml` — the per-rollout token ceiling. If sprint deltas consistently cluster around 80–90% of your budget, raise the limit or refactor the agent workflow. If they cluster near 20–30%, you may be over-spending on safety headroom.[^3]
- **Multi-agent concurrency** — if a single-agent sprint delta is N tokens, a five-agent parallel session is roughly 4–5N (not 5N, because shared context partially amortises). Sprint delta data lets you forecast cost before committing to a large multi-agent run.

The sprint delta methodology works for individuals and for teams. Teams that run Codex as part of a CI pipeline can automate the start/end invocations using `codex exec -- /usage` calls captured to JSONL, then aggregate daily.

---

## What `/usage` Does Not Do: Session-Level Attribution

The dashboard is account-scoped, not session-scoped. It has no concept of which session, task, or worktree generated which tokens. This is a deliberate scope boundary, not an omission — session-level attribution is handled elsewhere.

For session-level cost attribution, **`codex queue` status output** is the right primitive.[^4] Running `codex queue --status` returns a per-task summary that includes model used, turn count, and token totals for that task's lifetime. This is what you need when you want to compare the cost of two different agent strategies on the same problem, or when you are debugging why one task in a parallel batch consumed far more tokens than the others.

The two tools are complementary, not competing:

| Question | Use |
|---|---|
| What did my account spend this week? | `/usage` → trend lines |
| What did this sprint cost? | `/usage` start/end delta |
| Which model is consuming most tokens across sessions? | `/usage` → model breakdown |
| What did this specific task cost? | `codex queue --status` |
| Why did task A cost 3× more than task B? | `codex queue --status` + session JSONL |
| Which plugin is adding the most overhead? | `/usage` → plugin activity |

Teams that try to use `/usage` for session-level accountability will find it frustrating, because the account-level numbers include all sessions from all terminals. The session-level workflow requires `codex queue`.

---

## Plugin Cost Visibility

The plugin and skill activity section of `/usage` is the part most likely to surface unexpected costs. A well-designed plugin makes one MCP tool call per request and returns a compact response. A poorly scoped plugin may make three to five calls, each returning a large payload that enters the context window as prompt tokens.

Before v0.156.0, the only way to see plugin overhead was to diff session JSONL logs manually or use an external logging proxy. The `/usage` dashboard makes the gross invocation-and-overhead figure visible without that work.

The dashboard shows invocation count and estimated token overhead, not raw API payloads. If you see a plugin consuming a disproportionate share of token overhead relative to its invocation count, the diagnostic steps are:

1. Run a minimal session that invokes only that plugin.
2. Check the session JSONL (`~/.codex/logs/`) for `tool_call` and `tool_result` entries.
3. Measure the payload size in the `tool_result` content field.

Large payloads that re-enter context on every turn are the most common cause of plugin-driven cost spikes. The fix is usually an `output_token_limit` entry for the offending plugin in `config.yaml`, available since v0.152.0.[^5]

---

## Interaction with Rollout Budgets

The sprint delta methodology is most valuable when combined with the `rollout_budget` feature introduced in the same period. `rollout_budget` enforces a per-rollout token ceiling at the runtime level — it stops the agent before it exceeds the limit rather than simply logging the overrun.

`/usage` and `rollout_budget` address different parts of the cost governance problem:

- `rollout_budget` is **preventative** — it caps individual rollout cost at runtime.
- `/usage` is **observational** — it shows actual account-level consumption after the fact.

A team running both tools has a closed loop: `/usage` sprint deltas reveal whether `rollout_budget` limits are set appropriately; `rollout_budget` prevents any single session from distorting the account totals that `/usage` reports.

---

## Summary

The `/usage` dashboard added in Codex CLI v0.156.0 gives engineers account-level spend visibility from inside the TUI, without opening a browser. The three sections — token totals by model, plugin and skill activity, and seven-day trend lines — answer questions about what has been spent, which model and plugin combinations are expensive, and whether spending is accelerating or stable.

The sprint-delta pattern (run `/usage` at session start and end) gives per-session cost measurement as an input for tuning `rollout_budget` limits and multi-agent concurrency settings.

For session-level attribution — which task cost what — `codex queue --status` remains the right tool. The two are complementary: account-level observability from `/usage`, task-level attribution from `codex queue`.

---

[^1]: OpenAI, "Codex CLI v0.156.0 release notes," 22 September 2026. Voice on by default; optional fullscreen UI (`/tui`); `/usage` analytics dashboard; worktree support enabled by default; task filtering; six new terminal themes; Mermaid diagrams and display equations. https://developers.openai.com/codex/changelog

[^2]: OpenAI, "Codex CLI plugin marketplace," v0.153.0 release notes, September 2026. Plugin invocation lifecycle and tool call routing. https://developers.openai.com/codex/changelog

[^3]: OpenAI, "Codex CLI v0.153.0 release notes," September 2026. `rollout_budget` configuration block: `enabled`, `limit_tokens`, `reminder_at_remaining_tokens`, `sampling_token_weight`, `prefill_token_weight`; shared ledger soft-boundary abort via `CodexErr::TurnAborted`. https://developers.openai.com/codex/changelog

[^4]: OpenAI, "codex queue documentation," Codex CLI reference, 2026. Session-level status output: model, turn count, per-task token totals. https://developers.openai.com/codex/cli

[^5]: OpenAI, "Codex CLI v0.152.0 release notes," September 2026. `output_token_limit` per-tool configuration; MCP app server timeout controls; compaction fixes. https://developers.openai.com/codex/changelog
