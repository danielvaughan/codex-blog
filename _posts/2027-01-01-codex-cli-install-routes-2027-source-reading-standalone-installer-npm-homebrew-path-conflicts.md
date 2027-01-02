---
title: "Installing Codex CLI in 2027: A Source Reading of the Install Routes, the Standalone Installer and the PATH Conflict Prompt"
date: 2027-01-01T09:00:00+00:00
last_modified_at: 2027-01-02T07:07:03Z
tags:
  - codex-cli
  - installation
  - installer
  - npm
  - homebrew
  - path
  - source-reading
  - jules-migration
copy_edited: true
rating: 3.8
depth: 4
originality: 3
accuracy: 5
substack: 3
---
# Installing Codex CLI in 2027: A Source Reading of the Install Routes, the Standalone Installer and the PATH Conflict Prompt

Jules went read-only on 11 November and shut down on 31 December, so this week some people are installing a terminal agent for the first time. The backlog entry that prompted this piece said Codex CLI "requires Node.js 22+". The repository does not say that. Here is what the install routes actually are, as of the current `main`.

## What I read, and what I did not

I read `README.md`, `docs/install.md`, `codex-cli/package.json` and `scripts/install/install.sh` in `openai/codex` at commit `cfbdbdcc` (the head of `main` on 1 January 2027), plus the notes for release `rust-v0.180.0` and the body of pull request #34910.[^1][^2][^3][^4][^5][^6] I did not run any installer, and I did not test on any machine. `developers.openai.com`, where the README sends you for authentication, configuration and approval modes, was not reachable from where I worked, so this piece says nothing about first-run settings, `config.toml` keys or approval defaults. The in-repo `docs/` pages for those topics are one-line pointers to that site.[^7]

## The correction: Node.js is optional

The README's quickstart lists four ways to install, and only one involves Node:[^1]

| Route | Command (from the README) | Needs Node? |
|---|---|---|
| Standalone, Mac/Linux | `curl -fsSL https://chatgpt.com/codex/install.sh \| sh` | No: a shell script |
| Standalone, Windows | `powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 \| iex"` | No |
| npm | `npm install -g @openai/codex` | Yes |
| Homebrew | `brew install --cask codex` | Not stated |
| Release archive | download from the latest GitHub Release | No |

The npm package declares `"engines": { "node": ">=16" }`, not 22, and its only shipped file is `bin/codex.js`.[^3] I could not tell from the package file alone what that launcher does at run time. The Node 22 figure in older KB articles describes the earlier TypeScript implementation, and I did not check the history to confirm it.

If you have no reason to use npm, the standalone installer is the first route the README gives.

## System requirements

`docs/install.md` lists them:[^2]

- macOS 12 or later, Ubuntu 20.04 or later, Debian 10 or later, or Windows 11 **via WSL2**.
- Git 2.23 or later is optional but recommended, for the built-in pull request helpers.
- 4 GB of RAM minimum, 8 GB recommended.

The README also gives a Windows PowerShell installer, so WSL2 is the documented requirement in `install.md` but not the only route the README shows.[^1][^2] I did not test which one works better.

## What the standalone installer does

The shell installer is 1,514 lines, so this is a reading of the parts that decide where things end up.[^4]

```mermaid
flowchart TD
    A[Run install.sh] --> B[Detect OS and CPU]
    B --> C{releases.openai.com reachable and valid?}
    C -- yes --> D[Download archive and checksums]
    C -- no --> E[Fall back to GitHub Releases]
    E --> D
    D --> F{SHA-256 matches?}
    F -- no --> G[Stop with an error]
    F -- yes --> H[Unpack under CODEX_HOME/packages/standalone]
    H --> I[Link codex into BIN_DIR]
    I --> J[Add BIN_DIR to PATH in a shell profile]
    J --> K{npm, bun or Homebrew codex found?}
    K -- yes --> L[Ask whether to uninstall it]
    K -- no --> M[Done]
    L --> M
```

Details I could confirm in the script:

- **Where it installs.** The command goes to `~/.local/bin/codex` unless you set `CODEX_INSTALL_DIR`. The unpacked releases live under `$CODEX_HOME/packages/standalone/releases`, and `CODEX_HOME` defaults to `~/.codex`.[^4]
- **Which version.** `latest` by default. `--release VERSION` or `CODEX_RELEASE` pins one.[^4]
- **Which source.** `releases.openai.com/codex` first, with bounded request timeouts, then GitHub Releases if the metadata is unusable, an asset is missing, or a checksum or manifest check fails. Setting `CODEX_INSTALLER_USE_RELEASES_OPENAI_COM` to `false`, `0` or `no` goes straight to GitHub. This came in with pull request #34910.[^1][^4][^5]
- **Verification.** The script compares a SHA-256 digest of the archive, using `sha256sum`, `shasum` or `openssl`, and stops if none of them exists.[^4]
- **Platforms.** It picks macOS Apple Silicon or Intel, or Linux x64 or ARM64 (musl builds). On an Intel-built shell running under Rosetta it switches to the Apple Silicon build.[^4]
- **PATH.** If the install directory is not on `PATH`, it appends one `export PATH=...` line to a shell profile, between `# >>> Codex installer >>>` and `# <<< Codex installer <<<` markers. The profile is `~/.zprofile` or `~/.bash_profile` on macOS, and `~/.zshrc`, `~/.bashrc` or `~/.profile` elsewhere, depending on your shell.[^4]

One design point follows from that: the marker block means a second run rewrites its own lines instead of stacking duplicates. The script checks for the markers before it appends.[^4]

## The conflict prompt, and why non-interactive runs leave it alone

If `codex` on your `PATH` already comes from Homebrew, npm or bun, the installer says so, warns that "PATH order decides which one runs", and asks whether to uninstall the old one with `brew uninstall --cask codex`, `bun remove -g @openai/codex` or `npm uninstall -g @openai/codex`.[^4]

The prompt defaults to no. Setting `CODEX_NON_INTERACTIVE` to `1`, `true` or `yes` makes the prompt answer no without asking.[^4] So a scripted install on a machine with an old npm copy installs a second copy and leaves the old one alone. Which one you then get depends on `PATH` order. After any install, run `command -v codex` and `codex --version`, and check you are running the one you meant.

## Sign-in, briefly

The README says to run `codex` and choose **Sign in with ChatGPT** to use it as part of a Plus, Pro, Business, Edu or Enterprise plan, and that an API key is also possible but "requires additional setup" described on the OpenAI docs site.[^1] That is all the repository itself says. I cannot add plan or allowance details from a primary source I could read.

## Which release you get

The latest stable release when I read was `rust-v0.180.0`, published 23 December 2026. Its notes list new `--effort`, `--verbosity` and `--reasoning-summary` options for `codex exec` and `codex review`, and list rotating TUI diagnostic logs as on by default.[^6] The `0.181.0` builds were still alphas (up to `alpha.34` on 28 December). The installer's `latest` means the latest stable, not an alpha: I read its release-resolution code only in part, so check the version it reports.

Diagnostic logs, if something fails: each TUI launch writes plaintext logs under `$CODEX_HOME/log/tui/`, keeping two files per run up to 1 MiB each.[^2]

## A checklist from the sources

1. Pick the standalone installer unless you want npm for a reason of your own; it needs no Node.
2. On Windows, note that `install.md` names WSL2 as the requirement while the README also shows PowerShell. Choose one and say which.
3. Run the installer interactively the first time, so the conflict prompt can ask you about an old copy.
4. Afterwards, open a new shell, run `command -v codex` and `codex --version`.
5. If `releases.openai.com` is blocked by your network, set `CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false`. It falls back on its own, but this skips the wait.
6. In a locked-down environment, pin with `--release VERSION` and check the release's checksum yourself.

## Open questions

- What `bin/codex.js` does at run time, and whether Homebrew's cask needs Node. I did not read either.
- Whether the PowerShell installer behaves the same as the shell script. I did not read it.
- Configuration, approvals and sign-in options: the primary documents are on a site I could not reach.
- The Jules-specific claims in the backlog entry (a "Jules-equivalent" AGENTS.md section, first-day errors) have no source in the repository, so I did not write them.

## Sources

[^1]: `README.md`, `openai/codex`, commit `cfbdbdcc`, read 1 January 2027: https://github.com/openai/codex/blob/main/README.md
[^2]: `docs/install.md`, same commit: https://github.com/openai/codex/blob/main/docs/install.md
[^3]: `codex-cli/package.json`, same commit: https://github.com/openai/codex/blob/main/codex-cli/package.json
[^4]: `scripts/install/install.sh`, same commit: https://github.com/openai/codex/blob/main/scripts/install/install.sh
[^5]: Pull request "Prefer releases.openai.com in standalone installers", `openai/codex` #34910: https://github.com/openai/codex/pull/34910
[^6]: Release notes, `rust-v0.180.0`, published 23 December 2026: https://github.com/openai/codex/releases/tag/rust-v0.180.0
[^7]: `docs/getting-started.md`, `docs/config.md`, `docs/authentication.md`, `docs/sandbox.md`, same commit (each points to `developers.openai.com`).
