---
title: "Agent Command Center vs T3 Code: A Terminal Task List and a Multi-Agent Control Plane Solve Different Problems"
date: 2026-12-09T09:00:00+00:00
last_modified_at: 2026-12-26T11:35:11Z
tags:
  - codex-cli
  - agent-command-center
  - t3-code
  - multi-agent
  - git-worktrees
  - tui
  - third-party-tools
  - comparison
copy_edited: true
---
# Agent Command Center vs T3 Code: A Terminal Task List and a Multi-Agent Control Plane Solve Different Problems

Two tools now answer the question "how do I keep an eye on several coding agents at once?" Codex CLI has a first-party **Agent Command Center** inside the terminal UI. **T3 Code** is an open-source, MIT-licensed control plane that sits above several agents, Codex among them. They are easy to put in the same box. The primary sources show that they are not the same kind of thing, and the choice between them is mostly a choice about scope.

This article compares what each project says about itself. It does not benchmark either one. An earlier backlog note mentioned a "3× performance overhead" for T3 Code; I could find no primary source for that figure, so it is not used here.

## What the Agent Command Center is

The Command Center is a task list inside the Codex TUI. It has shipped in stages, and each stage is visible in the release notes.

| Release | What the notes say | Source |
|---|---|---|
| v0.167.0 (6 Nov 2026) | "Open the agent command center with `codex agents --no-daemon`." The command center and session picker mark unread results. | [Release notes](https://github.com/openai/codex/releases/tag/rust-v0.167.0) |
| v0.174.0 (4 Dec 2026) | Browse "local and connected Cloud tasks together". With `features.tui_workspace` enabled, the task list can be docked and resized beside a full-screen conversation on wide terminals. | [Release notes](https://github.com/openai/codex/releases/tag/rust-v0.174.0) |

Two merged pull requests show the shape of the design:

- **Cloud tasks in the list.** PR [#64930](https://github.com/openai/codex/pull/64930) fixed the overview missing cloud tasks "even when the cloud backend was already connected". It now refreshes tasks from connected backends on open, and **Show more** pages through each backend separately.
- **Worktree grouping.** PR [#64259](https://github.com/openai/codex/pull/64259) groups sessions by their saved working directory straight away. When worktree support is enabled, it resolves local paths with up to four background workers and regroups related worktrees under their project. The stated reason was that "Git lookups for saved session directories can stall the Command Center when a filesystem mount is slow or unresponsive."

So the Command Center knows about worktrees, but as a way to **group sessions that already exist**. The pull request describes display and lookup behaviour. It does not describe the Command Center creating worktrees for you.

For the release-by-release story, see the existing write-ups of [v0.167.0](2026-11-06-codex-v0167-stable-agent-command-center-multi-backend-image-attachments-gcp-vertex.md) and [v0.174.0](2026-12-04-codex-cli-v0174-stable-cloud-chat-agent-command-centre-reasoning-config.md).

## What T3 Code is

The [T3 Code README](https://github.com/pingdotgg/t3code) describes it as "the open-source control plane for coding agents" that "runs the coding agents on your machine and gives them one fast interface". Its main claims:

- **Many agents.** It "works with Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, and any ACP agent". Each agent must already be installed and signed in on your machine.
- **Worktrees per thread.** "Each thread can work in its own worktree."
- **Review and ship.** "Review the diff, then commit, push, and open a pull request with one button."
- **Remote access.** "Run agents on any machine. Connect over your local network, Tailscale, or T3 Connect." And: "One server, and every client shows the same threads", with iOS and Android apps listed.
- **Licence.** The source is MIT-licensed. The licence does not cover the T3 Tools, Inc. name or logos.
- **Install.** A desktop app for macOS, Windows and Linux, or the `t3` command, which starts a server and opens the web app. `npx t3@latest` tries it once.

T3 Code does not replace the agents. It drives the agents you already have, so Codex in T3 Code is still Codex with its own login.

## Where the two differ

```mermaid
flowchart LR
    subgraph First["Agent Command Center (first party)"]
        A[Codex TUI] --> B[Task list: local + cloud]
        B --> C[Docked beside the chat]
    end
    subgraph Third["T3 Code (third party)"]
        D[t3 server on your machine] --> E[Claude Code / Codex / ACP agents]
        E --> F[One worktree per thread]
        D --> G[Web, desktop, phone clients]
    end
```

| Question | Agent Command Center | T3 Code |
|---|---|---|
| Which agents? | Codex tasks, local and cloud | Codex plus Claude Code, OpenCode, Kiro and any ACP agent |
| Where does it live? | Inside the Codex TUI | A separate server with web, desktop and phone clients |
| Worktrees | Groups existing sessions by worktree (#64259) | README: each thread can work in its own worktree |
| Cloud tasks | Listed beside local ones since v0.174.0 | The README does not mention Codex Cloud tasks |
| Extra install | None; ships with Codex | Yes: an app or the `t3` server |
| Licence | Codex CLI is Apache-2.0 | Source is MIT-licensed |

The T3 Code README says nothing about Codex Cloud, so I make no claim either way. The README also carries no stability or beta notice, which is a fact about the page and not a statement about the software's maturity.

## How to choose

- **You use Codex only, in the terminal, and want visibility.** The Command Center needs nothing new, and it is the only one of the two that the sources show listing Codex Cloud tasks next to local ones.
- **You run Codex and at least one other agent, and want one place for threads and diffs.** This is the case T3 Code's README is written for.
- **You want to leave a machine running and check from a phone.** T3 Code documents this, with one server and several clients. The Command Center sources describe nothing like it.
- **You want worktree isolation but keep the Codex-only setup.** Create the worktree yourself with `git worktree add` and start Codex inside it. The Command Center will then group that session under its project. This is an inference from #64259, not a documented workflow, so test it before relying on it.

## Limits of this comparison

I read release notes, two pull requests and one README. I did not install T3 Code or measure either tool. Anything about speed, reliability or overhead is outside what these sources support. A third-party tool's README is also the vendor's own description, and it can change between releases. Re-read it before you decide.

## Sources

- [openai/codex release rust-v0.167.0](https://github.com/openai/codex/releases/tag/rust-v0.167.0)
- [openai/codex release rust-v0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0)
- [openai/codex PR #64930, Discover local and cloud tasks together in the agents overview](https://github.com/openai/codex/pull/64930)
- [openai/codex PR #64259, Resolve Command Center worktree groups in the background](https://github.com/openai/codex/pull/64259)
- [pingdotgg/t3code README](https://github.com/pingdotgg/t3code)
