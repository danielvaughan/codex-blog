---
title: "Five Sandbox and Exec-Policy Bypass Vulnerabilities Filed Simultaneously Against Codex Commit cfbdbdcc (#71923–#71927)"
date: 2026-12-31T19:30:00+00:00
last_modified_at: 2027-01-02T07:07:03Z
tags:
  - codex-cli
  - security
  - sandbox
  - exec-policy
  - bug
  - network-proxy
  - v0.180.0
copy_edited: true
rating: 4.5
depth: 4
originality: 4
accuracy: 3
substack: 4
---
# Five Sandbox and Exec-Policy Bypass Vulnerabilities Filed Simultaneously Against Codex Commit cfbdbdcc (#71923–#71927)

At 12:27 UTC on 31 December 2026, a single reporter filed five issues against Codex commit cfbdbdcc documenting what they describe as exec-policy and sandbox bypass paths: a dangerous-command gate bypass via shell builtins (#71927), a network proxy bypass via NAT64 addressing (#71924), a deny-read glob intersection bug that erases explicit deny rules (#71925), an exec-policy fingerprint that omits network and host-executable metadata (#71926), and an `apply_patch` sentinel that mis-prepends at line zero (#71923). None had been triaged by OpenAI as of the time of writing.

**Scope and caveats.** All five issues are source-reading reports — the reporter analysed Codex source code at a specific commit rather than capturing live exploit traffic. The vulnerabilities described are theoretical bypasses based on code inspection, not confirmed exploits in running sessions. No OpenAI engineer has triaged, confirmed, or disputed the findings. These issues add to an already-unpatched cluster of sandbox security issues from 29 December (#71518–#71521), with the team on NYE holiday freeze.

## The five issues

### #71927 — `sudo`, `env`, and shell builtins bypass the `ForcedRm` dangerous-command gate

The `ForcedRm` policy is designed to intercept and block dangerous commands (destructive file operations, privilege escalation attempts) before they execute in the sandbox. The reporter identifies that this gate does not account for:

- **`sudo` / `env` prefix chains:** `sudo rm -rf /target` or `env DANGEROUS_VAR=1 rm -rf /target` are not matched by the gate's pattern-matching logic, allowing the dangerous command through with an extra token prepended
- **`command` and `exec` builtins:** `command rm -rf /target` and `exec rm -rf /target` invoke the same binary but bypass the keyword-matching layer

The root issue is that the gate operates on a simple command-name match rather than resolving the effective executable after shell-level indirection. Any prefix that shifts the parsed command name avoids the check.

### #71924 — NAT64 (`64:ff9b::/96`) addresses bypass IPv4 wildcard denylists in the network proxy

The network proxy enforces IP-based denylists that use IPv4 wildcard notation. When an agent resolves a destination through NAT64 — the IPv6 translation mechanism that maps IPv4 addresses into the `64:ff9b::/96` prefix — the resulting IPv6 address does not match any entry in the IPv4 denylist, even when the underlying IPv4 destination would be blocked.

For example, if `10.0.0.1` is on the denylist, `64:ff9b::0a00:0001` (the NAT64 representation of the same address) is not. An agent running in an IPv6-capable environment with NAT64 available can therefore reach denied IPv4 destinations by constructing or resolving their NAT64-mapped equivalents.

This is a known class of network-policy bypass in dual-stack environments. Its severity depends on what is in the IPv4 denylist — if internal infrastructure addresses or localhost equivalents are listed there, NAT64 provides an egress path around those restrictions.

### #71925 — Deny-read glob intersection drops brace/escaped globs; `network=false` merge erases itself

Two distinct bugs in the deny-read and sandbox merge logic:

**Glob intersection:** When evaluating overlapping deny-read rules, the intersection algorithm does not handle brace expansion (`{a,b}`) or escaped glob characters. A deny rule expressed as `src/{secret,private}/**` may not intersect correctly with a broader allow rule, causing the deny to be silently dropped rather than preserved.

**`network=false` merge erasure:** When two sandbox configurations are merged, an explicit `network=false` in one configuration can be overwritten by an omitted (default) network setting in the other. The merge treats "not set" as equivalent to "set to default (true)" for the network field, allowing a configuration that explicitly denies network access to end up with network access enabled after a merge.

Both bugs affect the integrity of declarative sandbox policies — configurations that look correct in isolation may not behave as written after merge or intersection operations.

### #71926 — Exec-policy fingerprint omits `network` and `host_executables` metadata

The exec-policy fingerprint is used to identify and cache policy decisions for executable invocations. The reporter finds that the fingerprint computation omits two fields:

- **`network`:** whether network access is permitted for this execution
- **`host_executables`:** the list of host-side binaries available to the sandbox

A cached policy decision made with network access disabled may be reused for a subsequent invocation where network access is enabled (or vice versa) if all other fingerprint fields match. Similarly, a policy cached against one set of host executables may be applied to an invocation that has access to a different set, allowing or denying execution based on stale data.

This is a cache-key completeness bug: the fingerprint does not fully describe the execution context it is meant to represent.

### #71923 — `apply_patch` sentinel mis-prepends at line 0

The `apply_patch` tool uses a sentinel value to demarcate patch boundaries. The reporter finds that the sentinel is mis-prepended at line 0 of the patch content rather than at the correct boundary position, causing patch application to fail or misapply in edge cases where the patch content begins at the first line.

This is narrower in scope than the other four issues — it is a correctness bug rather than a security bypass — but it was filed in the same batch and against the same commit.

## Relationship to the December 29 sandbox cluster

Issues #71518–#71521, filed on 29 December, documented a separate batch of sandbox security concerns that also remain unpatched entering the new year. The five issues filed on 31 December are from a different reporter analysing a different commit, but the pattern is consistent: the sandbox and exec-policy layers contain multiple independently discovered bypass paths that the OpenAI team has not yet addressed.

The cumulative picture at year-end:

| Cluster | Date filed | Issues | Status |
|---------|-----------|--------|--------|
| Dec 29 sandbox cluster | 29 Dec 2026 | #71518–#71521 | Open, no response |
| Dec 31 exec-policy batch | 31 Dec 2026 | #71923–#71927 | Open, no response |

Both clusters were filed during the NYE holiday engineering freeze. No patch is expected before early January 2027.

## Practical risk assessment

For users running Codex Desktop in a typical development workflow on a personal machine, the practical risk from most of these issues is low: the sandbox is a defence-in-depth layer, not the primary security boundary, and an attacker would need to control the content processed by Codex (e.g. a malicious repository or malicious MCP server) to exploit agent-layer bypasses.

The NAT64 bypass (#71924) is more concerning in environments where the denylist is protecting internal network resources (corporate infrastructure, localhost services), particularly in cloud-hosted or CI/CD deployments where NAT64 may be available by default.

The `network=false` merge erasure (#71925) is worth auditing if you have written custom sandbox configurations that explicitly disable network access — verify the merged configuration at runtime rather than relying on the written policy.

## Current status

All five issues are open with no OpenAI triage or response as of 31 December 2026. The holiday engineering freeze is in effect; no patch is expected before the team returns in early January 2027. Combined with the unpatched Dec 29 cluster, there are now nine open sandbox and exec-policy security reports against Codex entering the new year.
