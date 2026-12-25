---
title: "Azure Repos in Codex: What Issue #10665 Asks For, What 38 Comments Show, and Where the Gap Actually Sits"
date: 2026-12-07T09:00:00+00:00
last_modified_at: 2026-12-25T10:08:06Z
tags:
  - codex-cli
  - codex-web
  - azure-devops
  - azure-repos
  - enterprise
  - github-integration
  - feature-request
  - source-reading
copy_edited: true
---
# Azure Repos in Codex: What Issue #10665 Asks For, What 38 Comments Show, and Where the Gap Actually Sits

The Azure request with the most reactions in the Codex tracker is not about the CLI. Issue #10665, "Native Azure DevOps (Azure Repos) Integration for Codex", names its variant as "Web", carries the labels `enhancement`, `codex-web` and `azure`, and has 94 "+1" reactions and 38 comments as of 7 December 2026.[^1] That matters for anyone planning around it: the integration being asked for is a hosted-product feature, and the open-source repository can tell you only what is absent from it. This article sets out what the issue requests, what its comments add, and what I could and could not establish. I did not run Codex, and I did not read OpenAI's documentation.[^2]

## What the issue asks for

Opened on 4 February 2026, the request says Codex has "native, seamless integration with GitHub repositories" and asks for parity for Azure DevOps Git repositories. The listed capabilities are:[^1]

- Authentication through Microsoft Entra ID (Azure AD) and/or an Azure DevOps personal access token.
- Read and write access to Azure Repos.
- Branch creation and management.
- Pull request creation, updates and reviews.
- Access to PR comments, discussions and diffs.
- Repository-scoped permissions aligned with Azure DevOps security.
- Compatibility with Azure DevOps projects, organizations and multi-repo setups.

The stated problem is that teams must fall back on local clones, scripts or mirrors to GitHub, which the author says breaks enterprise security and compliance models. The author marks it "High" priority and calls it a key adoption blocker.[^1] Those are the author's claims about enterprise teams, not measurements.

## What the thread contains

I read all 38 comments. Most are "+1" or a few words. The substantive ones, with dates:[^3]

| Date | Commenter's point |
|---|---|
| 25 Feb 2026 | A team incorporating AI into its software lifecycle says the lack of Azure DevOps integration limits Codex's impact in the organisation. |
| 7 Mar 2026 | A commenter argues many private enterprises use Azure DevOps and that PR-review automation for it is an open opportunity. This is opinion, not data. |
| 17 Jun 2026 | A commenter calls native Azure Repos integration "dearly needed". |
| 20 Nov 2026 | A commenter pings a named OpenAI contributor to ask for the work to be done. |
| 6 Dec 2026 | A commenter reports a concrete behaviour (see below). |

I found no comment from a maintainer, and the issue has no assignee.[^1][^3] Nothing in the thread says the work is planned, declined or in progress. The labels were applied by someone, but a label is not a roadmap statement.

## The one concrete finding

The newest comment, on 6 December 2026, is the only one with a reproducible detail. On Codex for Windows 26.1201.5006.0, the commenter says `create_attachment` with `attachment_type: pull_request` rejects an Azure Repos pull request URL of the form `https://dev.azure.com/<org>/<project>/_git/<repo>/pullrequest/<id>` with the message `Expected a supported pull request URL.` The commenter says Azure DevOps confirms the PR exists and asks that Azure Repos be supported "or identify Azure DevOps explicitly as an unsupported provider so callers can fall back to the link."[^3]

I cannot confirm it. I did not run that version, and a GitHub code search of `openai/codex` for the exact error string returned no results, so the validation does not appear to live in the open-source repository, or at least not on the default branch under that text.[^4] That is consistent with a hosted or desktop component, but absence from a search index is not proof. Treat the report as one user's observation.

## What the open-source repository shows

Searching `openai/codex` for `dev.azure.com` returned no results.[^4] Code search can lag behind the default branch and is not a grep of every file, so read this as "I found no Azure Repos URL handling", not "none exists".

There is a wrinkle that makes the `azure` label misleading as a measure of this request. A search for open and closed issues carrying that label returned 166 results, and the first page I read was almost entirely about Azure as a model provider: Foundry endpoint failures, a Windows sign-in screen blocked by an Azure provider setting, voice mode with Azure OpenAI.[^5] Azure OpenAI as a model host is a separate matter from Azure Repos as a code host, and the two are easy to conflate. If you are triaging Azure problems, filter by title, not by label.

## It is not only Azure

The same gap exists for other hosts, and the tracker shows it. Issue #61457, opened on 14 November 2026, asks for first-class self-hosted GitLab integration and "a clear roadmap". It carries the `codex-web` label, shows no reactions and no comments as of 7 December, and the issue itself says the request does not imply that cloning a GitLab repository locally is unavailable.[^6] The author lists related issues on configurable Git providers and on self-hosted GitLab merge-request links.[^6] A search for GitLab in issue titles and bodies returned 57 results, of which I read only the first few titles; at least some concern webhooks and cloud environment setup rather than repository connection.[^7] I did not establish how many are duplicates of each other.

The pattern from what I read: the hosted Codex product connects to GitHub natively, and requests for other code hosts sit open under `codex-web`. The comparison between 94 reactions on #10665 and 0 on #61457 says Azure Repos has more visible demand in this tracker. It does not say how that compares with demand outside GitHub.

## What the CLI can do today

The issue's own framing is that local clones are a poor workaround. For the CLI, though, a local clone is how it works: the agent reads and edits the working tree, and what it does with the remote is up to the shell commands and tools it is allowed to run. What the CLI lacks, according to the request, is a first-class pull request flow for Azure Repos.

This knowledge base already covers the usual route around that: an Azure DevOps MCP server so that Codex can read work items, pipelines and repositories through tools you configure, rather than through native hosted support.[^8] I did not re-verify that earlier article's server details or tool counts for this piece, and I did not test whether those tools cover pull request creation. If you adopt that route, read the earlier article's configuration and check the server's own documentation, because it is a different mechanism from what the issue requests: it runs on your machine under your credentials and does not give the hosted product Azure Repos support.

## What to do with this

- **If you are choosing a tool for an Azure DevOps shop:** the evidence here is that Azure Repos is not natively supported in Codex's hosted workflows, per the issue author and a commenter, and that OpenAI has not responded on the issue. Check the current documentation before relying on that, since I did not.[^2]
- **If you use the CLI:** you are not blocked by the missing integration in the way the issue describes; the gap is the pull request and review flow, which you can partly cover with an MCP server and your own scripts.[^8]
- **If you want it to move:** the issue's reaction count is the visible signal. A reproducible report such as the 6 December comment is more useful to maintainers than another "+1".
- **If your callers handle attachments:** the commenter's suggested fallback, treating an unsupported pull request URL as a plain link, is sensible whatever the product decides.

## Limits of this article

I read one issue, its 38 comments, one related GitLab issue, and search result counts and titles on 7 December 2026. I did not consult OpenAI's documentation or the Codex web product, did not run any version of Codex, did not reproduce the Windows attachment error, and did not read the pull request or GitHub integration code. Search counts change daily, and code search is not exhaustive. The enterprise claims in the issue and thread are the commenters' own.

---

[^1]: [openai/codex issue #10665, "Feature Request: Native Azure DevOps (Azure Repos) Integration for Codex"](https://github.com/openai/codex/issues/10665), opened 4 February 2026; read 7 December 2026 via the GitHub API: open, 38 comments, 94 "+1" reactions and 7 "rocket" reactions, labels `enhancement`, `codex-web`, `azure`, no assignees, last updated 6 December 2026. The variant, requested capabilities and priority are the author's.
[^2]: The OpenAI documentation at developers.openai.com/codex was not consulted for this article.
[^3]: Comments on [#10665](https://github.com/openai/codex/issues/10665) dated 25 February, 7 March, 17 June, 20 November and 6 December 2026. The 6 December comment is the Windows `create_attachment` report. No comment was from a user labelled by GitHub as a member or owner.
[^4]: GitHub code search on `repo:openai/codex` for `"dev.azure.com"` and for `"Expected a supported pull request URL"`, 7 December 2026; both returned zero results.
[^5]: GitHub issue search on `repo:openai/codex is:issue label:azure`, 7 December 2026: 166 results; the first page includes [#62753](https://github.com/openai/codex/issues/62753), [#61059](https://github.com/openai/codex/issues/61059), [#56611](https://github.com/openai/codex/issues/56611) and [#44131](https://github.com/openai/codex/issues/44131), all about Azure as a model provider.
[^6]: [openai/codex issue #61457, "Add first-class self-hosted GitLab repository integration and clarify the roadmap"](https://github.com/openai/codex/issues/61457), opened 14 November 2026; open, no comments, no reactions, labels `enhancement`, `code-review`, `codex-web`, `auth`.
[^7]: GitHub issue search on `repo:openai/codex is:issue gitlab in:title,body`, 7 December 2026: 57 results; first titles read include [#63437](https://github.com/openai/codex/issues/63437), [#26963](https://github.com/openai/codex/issues/26963) and [#65773](https://github.com/openai/codex/issues/65773).
[^8]: [Codex CLI for Azure DevOps: MCP Server, Work Item Triage, Pipeline Debugging, and Agent Workflows](2026-05-27-codex-cli-azure-devops-mcp-server-work-items-pipelines-repos-agent-workflows.md), 27 May 2026, in this knowledge base.
