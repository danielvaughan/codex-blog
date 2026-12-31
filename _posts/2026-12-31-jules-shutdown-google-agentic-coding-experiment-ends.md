---
title: "Jules Winds Down: Google's Agentic Coding Experiment Ends on 31 December 2026"
date: 2026-12-31T00:00:00+00:00
last_modified_at: 2026-12-31T07:08:05Z
tags:
  - jules
  - google
  - competitive-landscape
  - agentic-coding
  - codex-cli
copy_edited: false
rating: 4.3
depth: 4
originality: 4
accuracy: 4
substack: 5
---
# Jules Winds Down: Google's Agentic Coding Experiment Ends on 31 December 2026

Today, 31 December 2026, is the final day of Jules. Google is winding down the agentic coding tool it launched in 2025 as an experiment in asynchronous, background software development. Users who had not already exported their data had until November 11, 2026 to finish active sessions; the service has been in read-only mode since then.

**Scope.** This article draws on the official wind-down announcement, the Hacker News thread ([HN #50294605](https://news.ycombinator.com/item?id=50294605)), third-party migration guides, and earlier coverage in this knowledge base.

## What Jules was

Jules was Google's attempt at an async "fire-and-forget" coding agent: given a task, it would work independently in the background, then surface a pull request. It targeted the backlog-clearance use case — fixing small bugs, updating tests, applying straightforward refactors — without requiring the developer to remain at the keyboard. Access was bundled into Google One subscriptions and offered via Google AI Studio.

Coverage in this knowledge base: [Google Jules vs Codex CLI: Async Fire-and-Forget vs Interactive Terminal Agent](../2026-05-19-google-jules-vs-codex-cli-async-fire-and-forget-interactive-terminal-agent-comparison/) and [Post–Google I/O Coding Agent Landscape: Codex, Antigravity, Jules, Claude, Grok](../2026-05-20-post-google-io-coding-agent-landscape-codex-antigravity-jules-claude-grok/).

## Why it shut down

Google described the shutdown as a step toward unifying its agentic coding efforts. The community reading was less generous. HN commenters noted the tool had consistently "anti-interaction ideology" that left it buggy relative to competitors, that output quality was low ("best suited for routine maintenance"), and that the product was "economically unfeasible." One commenter offered a pointed paraphrase of the closure announcement: *"Thank you for donating your `.env`, trade secrets and your source code to us to improve Google Antigravity."*

The November 11 read-only transition gave users approximately six weeks' notice — more than typical for a Google sunset, though the announcement itself was low-key enough that some users encountered the read-only state without expecting it.

## What it means for Codex CLI

Jules was the closest structural analogue to Codex: both handled long-running tasks, both made GitHub pull requests, both targeted developer backlogs. Its shutdown leaves Codex CLI — alongside GitHub Copilot Workspace and Anthropic's Claude Code — as one of the principal tools in the async-agentic-coding space.

For users who built workflows on Jules, the technical migration path is to Codex CLI's `codex queue` command or Codex Cloud for headless task execution. The core async-agent pattern Jules demonstrated is now a stable part of Codex Cloud's production offering.

## Current state: no OpenAI comment

OpenAI has not publicly commented on Jules's shutdown. The holiday engineering freeze (now Day 15) continues; v0.181.0 remains at alpha.34 as of 28 December, with no new alpha or stable release confirmed at the time of writing.

---

*Stable: v0.180.0. Latest alpha: v0.181.0-alpha.34 (28 December 2026, ~17:39 UTC). No OpenAI response expected during holiday freeze.*
