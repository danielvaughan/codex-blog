---
title: "Codex /goal and Persistent Mode: What the Source Says a Goal Does, and the Four Ways It Stops"
date: 2026-12-15T09:00:00+00:00
last_modified_at: 2026-12-26T07:10:04Z
tags:
  - codex-cli
  - goals
  - persistent-mode
  - long-running-tasks
  - agents-md
  - source-reading
copy_edited: true
---
# Codex /goal and Persistent Mode: What the Source Says a Goal Does, and the Four Ways It Stops

The backlog idea for this article was a review of one creator's overnight Persistent Mode test, with a `max_steps` ceiling and a `done_signal` marker in `AGENTS.md` as the proposed fix. I could not source the video's findings (the 61-minute server errors, the 3x billing multiple, the 29.3% figure from the system card), and I found neither `max_steps` nor `done_signal` anywhere in the `openai/codex` source. I dropped those parts. What the source does show is how `/goal`, the feature that makes long unattended runs possible, works: what it persists, what it feeds the model on each automatic continuation, and the conditions that stop it. I read `openai/codex` at `6b5312b` (15 December 2026) in a local checkout. I did not run Codex, I did not read the documentation site, and I did not watch the video.

## Two features that overlap

Persistent Mode and goals are separate pieces of code.

**Persistent** is a reasoning effort. `ReasoningEffort` has a `Persistent` variant serialised as `"persistent"`, and `/persistent` is a slash command described as "enable persistent mode".[^1][^2] The TUI treats it as available only when the model catalog lists a model that supports it, and not while the model picker is restricted to Reserve.[^3] If the current model does not support it, `/persistent` opens a picker of models that do.[^3]

**Goals** are persisted per-thread state plus an automatic continuation loop. The `goals` feature is `Stage::Stable` and enabled by default, as is `defer_goal_tools`, which loads the goal tools on demand when tool search is available.[^4] `/goal` is described as "set or view the goal for a long-running task", with the usage string `/goal [<objective>|clear|edit|pause|resume]`.[^2][^5]

They meet in one place. When Persistent is available and you are not in the middle of a queued command, `/goal` goes through the same handler as `/persistent`. A comment there says "/goal can enable persistent mode, but only /persistent can turn it off."[^3][^6] So `/goal` switches the effort to Persistent if it is not already, and `/persistent` is the only way back to your previous effort.

## What Persistent Mode adds to the prompt

The Persistent-specific text does not live in the CLI. The model catalog entry carries an optional `persistent_turn_budget` with `instructions`, a `deadline_template` in which `{{ deadline }}` expands to a UTC timestamp, a `budget_seconds`, and an optional `refresh_interval_seconds`. If that interval is set and positive, the deadline is renewed on the first model request at least that many seconds after the turn started or last renewed; if it is missing, null or zero, the deadline stays fixed.[^7] The CLI renders the instructions and deadline into the model's context as a "persistent_turn_budget" world-state section, and sends a replacement or removal notice when they change.[^8]

This matters for any duration you have read about. The source contains a type for a per-turn time budget, supplied by the catalog, with an optional rolling renewal. It does not contain a number. I found no 61-minute constant in the CLI, so whether the reported cut-off is a catalog value, a server limit or something else is not something this source answers.[^7]

## What a goal stores

A goal is a row with a thread id, an objective, a status, an optional token budget, tokens used, time used in seconds and two timestamps.[^9] There are six statuses: `Active`, `Paused`, `Blocked`, `UsageLimited`, `BudgetLimited` and `Complete`. The TUI shows the last four as "stalled", "usage limited", "limited by budget" and "complete".[^9][^10] A goal's one-line display reads like `Objective: … Time: 2m. Tokens: 63.9K/50K.`, which the unit test uses as an example of a goal that overshot its budget.[^10]

A config key, `[goals] max_goal_token_budget`, caps the budget a goal may have and doubles as the default for new goals. The loader rejects a value too large for a signed 64-bit integer.[^11]

## What each continuation tells the model

When a thread goes idle and the goal is `Active`, the extension starts a new turn with a steering prompt, tagged as a goal turn.[^12] The objective itself travels as separate additional context marked untrusted.[^13] The prompt, from `templates/goals/continuation.md`, is long and specific. Its main instructions:

- **Keep the whole objective.** "Do not redefine success around a smaller or easier task." Partial progress leaves the goal active.[^14]
- **Work from evidence.** Treat the current worktree and external state as authoritative, not the conversation.[^14]
- **Classify the last turn.** Progress, a "verified wait" on a process or job confirmed live now, or no progress. Status restatements and unexecuted plans count as no progress.[^14]
- **Audit before completing.** Derive requirements from the objective, find authoritative evidence for each, and treat "uncertain or indirect evidence as not achieved". Only then call `update_goal` with `complete`.[^14]

The prompt also fills in tokens used, the budget (or "none") and tokens remaining (or "unbounded").[^13] If `update_plan` is disabled, the plan paragraph is stripped from the template.[^13]

Three tools are visible to the model: `get_goal`, `create_goal` and `update_goal`. `create_goal` is for explicit requests only ("do not infer goals from ordinary tasks") and fails if an unfinished goal exists. `update_goal` accepts only `complete`, `blocked` and `paused`.[^15]

## The four ways a goal stops

This is the part worth reading before an unattended run.

1. **The model declares it finished.** `update_goal` with `complete`, after the audit above. If the goal had a token budget, the tool text asks the model to report final usage.[^15]

2. **The model declares it blocked, and only after three turns.** The tool text says `blocked` is allowed "only after the same blocking condition has recurred for at least three consecutive goal turns", counting the original turn and automatic continuations. It adds that hard, slow or uncertain work does not qualify. A goal resumed from `blocked` starts a fresh three-turn audit.[^15] The same rule appears in the continuation prompt.[^14]

3. **The budget runs out.** The state layer sets `BudgetLimited` once the budget is spent, and a separate steering prompt tells the model: "do not start new substantive work for this goal. Wrap up this turn soon: summarize useful progress, identify remaining work or blockers". It adds that `budget_limited` takes precedence over pausing, and `update_goal` cannot resume, budget-limit or usage-limit a goal; "those status changes are controlled by the user or system."[^16][^15]

4. **The harness stops it.** Two harness paths set a stop status without the model deciding anything:
   - After a turn error, the goal becomes `Blocked` if the error was non-retryable or retries were exhausted. A code comment gives the reason: "to prevent automatic continuation from looping and consuming tokens, as can happen with compaction errors." A usage-limit error sets `UsageLimited` instead.[^17][^18]
   - After three consecutive automatic continuation turns that produce no activity (an empty final answer or an interruption with no items), the goal becomes `Blocked`.[^19][^20]

Plan-mode turns are exempt: when a turn starts in Plan mode, the extension clears the turn's goal accounting and returns.[^21]

## What this means for unattended runs

I can state these from the code; I have not measured any of them.

- **A server error ends the loop.** If a turn ends with an error the retries could not clear, the goal is `Blocked` and the automatic continuation stops. That fits the symptom the video reports, a run that stops with a server error, but I cannot say what triggered those errors. To carry on, you resume the goal (`/goal resume`), which starts a fresh blocked audit.[^5][^17]
- **A token budget is the spend cap that exists in the source.** `[goals] max_goal_token_budget` caps it, and the budget-limit prompt tells the model to wrap up.[^11][^16] There is no `max_steps` setting.
- **Completion is the model's claim.** Nothing in the harness checks it. The audit lives in the prompt, so the checks that matter are the ones you write into the objective: name the test command, the files and the gate.[^14]
- **There is no done marker.** The state is a database row and a `thread/goal/updated` notification, which the app-server emits to clients; a script that wants to know when a goal ended should read that status rather than scan the output for a phrase.[^22]

## What I could not source

- The 61-minute termination, the 3x billing multiple and the claim that Persistent Mode does not beat max effort on normal tasks.
- The system-card figures (29.3% versus 17.4%). I did not read the card.
- Which subscriptions get Persistent Mode. The TUI checks the model catalog, and I found no plan check in the code I read.
- Which release first includes this behaviour. I did not check tags.
- The `/goal` or `/persistent` documentation on the site.

## Sources

[^1]: `protocol/src/openai_models.rs`, `ReasoningEffort::Persistent` and its `"persistent"` string form, in `openai/codex` at `6b5312b`: https://github.com/openai/codex
[^2]: `tui/src/slash_command.rs`, descriptions for `SlashCommand::Persistent` and `SlashCommand::Goal`.
[^3]: `tui/src/chatwidget/model_command.rs`, `persistent_mode_available`, `persistent_models` and `handle_persistent_command`.
[^4]: `features/src/lib.rs`, `FeatureSpec` entries for `goals` and `defer_goal_tools` (both `Stage::Stable`, `default_enabled: true`).
[^5]: `tui/src/goal_display.rs`, `GOAL_USAGE`; `tui/src/chatwidget/slash_dispatch.rs`, the `/goal` control words `clear`, `edit`, `pause` and `resume`.
[^6]: `tui/src/chatwidget/slash_dispatch.rs`, the `SlashCommand::Goal` arm that calls `handle_persistent_command` when Persistent is available.
[^7]: `protocol/src/openai_models.rs`, `PersistentTurnBudget` and `effective_refresh_interval_seconds`.
[^8]: `core/src/context/world_state/persistent_mode.rs`, `PersistentTurnBudgetState`; `core/src/session/time_reminder.rs`, `persistent_budget_start`.
[^9]: `app-server-protocol/src/protocol/v2/thread.rs`, `ThreadGoalStatus` and `ThreadGoal`.
[^10]: `tui/src/goal_display.rs`, status labels and the formatting test.
[^11]: `core/src/config/mod.rs`, `max_goal_token_budget`; `core/src/config/runtime_settings_tests.rs`, the `[goals]` tests.
[^12]: `ext/goal/src/runtime.rs`, `continue_if_idle`, which starts the turn with `turn_trigger: Some("goal")`.
[^13]: `ext/goal/src/steering.rs`, `continuation_request` and `continuation_prompt`.
[^14]: `ext/goal/templates/goals/continuation.md`.
[^15]: `tools/src/goal_spec.rs`, the descriptions of `get_goal`, `create_goal` and `update_goal`.
[^16]: `ext/goal/templates/goals/budget_limit.md`; `state/src/runtime/goals.rs`, where `BudgetLimited` is written.
[^17]: `ext/goal/src/extension.rs`, `on_turn_error`.
[^18]: `ext/goal/src/runtime.rs`, `stop_active_goal_for_turn`, mapping `TurnError` to `Blocked` and `UsageLimit` to `UsageLimited`.
[^19]: `ext/goal/src/accounting.rs`, `empty_response_goal`, which returns a goal after `consecutive_empty_turns >= 3`.
[^20]: `ext/goal/src/extension.rs`, `on_thread_idle`, which applies `EmptyResponse` to an interrupted turn.
[^21]: `ext/goal/src/extension.rs`, the `ModeKind::Plan` branch at turn start.
[^22]: `app-server/src/request_processors/thread_goal_processor.rs`; `app-server/tests/suite/v2/thread_resume.rs`, which reads the `thread/goal/updated` notification.
