---
title: "Codex ReadOnly Sandbox: Four Isolation Bypass Paths Filed in Five Minutes (#71518–#71521)"
date: 2026-12-29T10:00:00+00:00
last_modified_at: 2026-12-31T11:05:32Z
tags:
  - codex-cli
  - sandbox
  - security
  - readOnly
  - permissions
  - subagents
  - bug-cluster
  - audit
  - v0.181.0
copy_edited: true
rating: 3.5
depth: 3
originality: 4
accuracy: 3
substack: 4
---
# Codex ReadOnly Sandbox: Four Isolation Bypass Paths Filed in Five Minutes (#71518–#71521)

Between 07:14 and 07:19 UTC on 29 December 2026, four security issues were filed against `openai/codex` by the same user. All four share the labels `bug`, `sandbox`, and `app`. All four describe conditions under which a Codex session operating in ReadOnly mode can retain or acquire write or execution permissions it should not have. The five-minute window and consistent framing suggest a systematic audit rather than four independent reports.

**Scope.** This article is based on the issue titles, labels, and brief descriptions captured in the hourly KB sweep of 29 December 2026 (~09:30 UTC). I did not read the full issue bodies, reproduction steps, or any responses. All descriptions below reflect what was captured from titles and labels. No official cause has been confirmed by OpenAI.

## The four issues

### #71518 — Stale `ApprovalStore` and session permission grants bypass ReadOnly sandbox isolation

The most foundational of the four. The `ApprovalStore` and per-session permission grants are not cleared or re-evaluated when a session transitions to ReadOnly mode. Grants made earlier in a session — or carried over from a prior one — remain active and can allow operations that ReadOnly should prevent. Labels: `bug`, `sandbox`, `app`, `config`.

This is the root-cause pattern the other three issues instantiate in specific subsystems.

### #71519 — Live and evicted subagents retain stale permissive sandbox and approval grants

When a subagent is spawned, it inherits sandbox settings and approval grants from its parent context. Issue #71519 reports that these inherited grants persist even after the subagent is evicted — that is, after the system has decided it should no longer be running. A live subagent that was granted broader permissions before the parent's sandbox tightened, or an evicted subagent whose state was not fully torn down, can still exercise those permissions. Labels: `bug`, `sandbox`, `app`, `subagent`.

### #71520 — Nested `.codex/` and `.agents/` subdirectories are writable in ReadOnly mode

ReadOnly mode is intended to prevent the agent from modifying the filesystem. Issue #71520 reports that directories named `.codex/` and `.agents/`, when nested inside a project tree, remain writable under ReadOnly. The deny list that governs write access does not appear to cover nested instances of these paths — only top-level ones, or none at all. Labels: `bug`, `sandbox`, `app`, `hooks`, `config`.

This is a path-matching failure. If the deny list is anchored to the repository root rather than applied recursively, subdirectories with the same names escape the restriction entirely.

### #71521 — `.codex-plugin`, `.claude-plugin`, and `.cursor-plugin` entries missing from sandbox deny list

The sandbox deny list specifies paths the agent is not permitted to write to. Issue #71521 reports that the plugin-configuration directories for Codex (`.codex-plugin`), Claude (`.claude-plugin`), and Cursor (`.cursor-plugin`) are absent from that list. An agent can write to them freely, even under ReadOnly mode. Labels: `bug`, `sandbox`, `app`, `skills`.

The significance is broader than file access: plugin directories can contain skills and instruction files that influence agent behaviour. Writing to them is a route to persistent modification of how the agent (or a co-resident agent) operates.

## What the cluster means together

Taken individually, each issue is a sandbox gap. Taken together, they sketch a threat model: an agent in ReadOnly mode is not reliably constrained.

The `ApprovalStore` bypass (#71518) means that grants acquired at higher privilege can outlive the privilege boundary they were issued under. The subagent persistence bug (#71519) means that multi-agent workflows can carry those stale grants into spawned processes. The nested-directory bug (#71520) means that path-based restrictions have a matching gap that a tool call can land in without triggering a deny. The plugin-directory gap (#71521) means that even skills infrastructure is writeable — a path to instructional persistence across sessions.

None of this requires an adversarial prompt. Each issue can be triggered by ordinary use of a session that has gone through approval or privilege transitions, which agentic workflows do routinely.

## Context

The alpha.27 through alpha.34 builds of v0.181.0 were described in earlier changelog sweeps as a security-hardening batch. The sandbox regression cluster from December 20–28 included at least twenty issues. The four issues filed this morning suggest that the hardening work, while active, left real gaps — specifically in permission lifecycle management and path-matching correctness.

The stable release remains v0.180.0 (23 December 2026). v0.181.0-alpha.34 (28 December, 17:39 UTC) is the pre-release head. No alpha has shipped since yesterday evening, and there is no patch response visible in the feed as of the 09:30 UTC sweep. The holiday engineering freeze is in its thirteenth day. Jules is due to shut down in two days (31 December 2026).

## What to watch

A rapid alpha response is plausible given the systematic nature of the report. Watch for alpha.35 or later addressing `ApprovalStore` teardown, subagent eviction cleanup, recursive path matching in the deny list, and plugin-directory coverage.

[^1]: Issues #71518, #71519, #71520, #71521 — filed 07:14–07:19 UTC, 29 December 2026, `openai/codex`. Captured from titles and labels; full bodies not read.
