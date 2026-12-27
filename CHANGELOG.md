# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- **Settings** (`fallbackModel`): `["claude-sonnet-5-6", "claude-sonnet-5-5", "claude-haiku-5-5"]`, adding Sonnet 5.6, the default Sonnet since Claude Code v2.1.354. Sonnet 5.5 stays second because Enterprise organizations get 5.6 only once an admin turns it on
- **Agents** (`code-reviewer`, `security-reviewer`): ported ECC's security fixes (`6a2f061`–`caab9a2`). A found secret is reported by file and line, never reproduced, and `security-reviewer` checks the OWASP Top 10 2025 categories, adapted to Python (`pip-audit`, `uv.lock`, `secrets`, `defusedxml`). `security-reviewer` also no longer runs `safety check`, deprecated in favour of a `safety scan` that needs a Safety account, which `django-verification` dropped in 1.5.0 for the same reason
- **Commands** (`/commit`, `/commit-push-pr`): `allowed-tools` now lists the read-only git commands their context lines run (`git diff`, `git branch`, and `git log` for `/commit`). Since v2.1.349, `git status`, `git diff` and `git log` ask first outside auto mode, and these were missing from the list
- **README**: `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` now defaults to 64 (32 with 4 GB of memory or less, v2.1.349), and `.env.example` no longer sets it to the old `20`, which now lowered the limit; how to allow read-only git in a trusted repository; `guard-secrets` does not scan prompt attachments (v2.1.348); the Linux sandbox's `bwrapPath`/`socatPath` (v2.1.346); upstream sync points

- **Skills**: re-synced `docx`, `pptx`, `xlsx` and `pdf` with anthropics/skills `c82f95b`. Upstream moved them to the Apache 2.0 license and fixed the shared Office scripts (zip unpacking, `zip -y`, `validate.py`, `soffice.py`); `pptx` gains `apply_theme.js` and `slide_text.py`, and `pdf` renames `forms.md`/`reference.md` to `FORMS.md`/`REFERENCE.md`. The other anthropics/skills skills had no upstream changes. There were no local edits to keep
- **database-migrations skill**: re-synced with ECC `4032747`. Adding a column is no longer called lock-free (it takes an `ACCESS EXCLUSIVE` lock even without a rewrite), a NOT NULL column without a default on a populated table now fails instead of rewriting, and the rename recipe adds dual writes, draining of old writers, batched backfills and a parity check before the read cutover. Two self-checking SQL examples come with it. The Kysely section stays out, as before. No other ECC skill, agent or command changed upstream
- **README**: the `PreSkillShellCommand` (v2.1.332) and `Interrupt` (v2.1.335) hook events; why `defaultMode: "default"` now matters (sessions with no mode start in auto mode since v2.1.326); `permissions.denyInsteadOfPrompting` (v2.1.319) for unattended runs; how built-in skill names win over project skills, and `Skill(<name>)` allow rules for `/loop` and scheduled tasks (v2.1.325); the status line's context % measured against the auto-compact window since v2.1.336; `CLAUDE_CODE_WEBFETCH_SILENCE_MS` (v2.1.336), also in `.env.example`

### Removed

- **claude-api skill**: Claude Code now ships `claude-api` as a built-in skill and refuses to load a project skill of the same name, warning at startup (`Not loaded: a custom /claude-api`). The vendored copy was therefore never used, and it had already fallen behind upstream (no Claude Fable 5.2, no API version `2026-10-21`). The built-in skill updates with Claude Code, so nothing replaces it here. `test_permission_rules.py` checks a `docs/token-counting.md` in place of the skill's file

## [1.6.0] - 2026-11-01

### Added

- **fastapi-patterns skill**: the template's stack is FastAPI, but the only framework skills were Django's. Adapted from ECC `c5378bf` and largely rewritten to follow `.claude/rules/`: `src/` layout with routes → services → repositories, settings injected through `Depends()` instead of a module-level global, domain exceptions mapped to HTTP in one handler with a `{"detail", "code"}` body, `status.HTTP_*` constants, an app factory that takes its settings and engine so tests patch nothing, and Alembic instead of `create_all()` at startup. Authentication uses PyJWT and `pwdlib` (Argon2) in place of the unmaintained `python-jose` and `passlib`, and verifies a dummy hash for unknown emails so a miss takes as long as a wrong password. The code ships as a runnable `example/` whose eight API tests pass on Python 3.10 and 3.12 with warnings as errors; the snippets in `SKILL.md` are rendered from those files. CI runs the example on Python 3.10 so it doesn't rot as its dependencies move
- **protect-main hook**: PowerShell's recursive delete, `Remove-Item -Recurse` and its aliases (`rm`, `ri`, `del`, `rd`, …), is denied on a root, home or working directory, with abbreviated parameters (`-rec`), comma-separated paths and `-Path:`/`-LiteralPath:` values understood; `-WhatIf` runs are let through. Wired with a single `PowerShell(Remove-Item *)` condition, which Claude Code also matches against the cmdlet's aliases
- **CI**: a `test-macos` job runs the hook tests on `macos-latest` and prints the bash version that ran them, since the hooks are meant to work under macOS's bash 3.2
- **CI**: a `test-windows` job runs the hook tests on `windows-latest`, since the Ubuntu-only job could not catch Windows-specific failures like the one above

### Changed

- **README**: a minimum Claude Code version (v2.1.295, for `onFailure`); `permissions.blockWritesOutsideWorkingDirectories` and `blockReadsOutsideWorkingDirectories` documented as opt-in hardening, with why they are off here (they cover Claude's file tools, not shell commands, and refuse edits outside the project you may want); four more environment variables (`CLAUDE_CODE_AUTO_COMPACT_WINDOW`, `CLAUDE_CODE_SUBAGENT_EFFORT`, `CLAUDE_CODE_DISABLE_FILE_MENTIONS`, `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` with `idleCompaction`); the agents' `effort` and `autoCompactWindow` frontmatter; and a "Recommended Plugins" section for `pyright-lsp` and `security-guidance`, with what each costs
- **CONTRIBUTING.md**: how to run shellcheck without a system install and the `fastapi-patterns` example; rules for changing the hooks (fail closed, paths from `$CLAUDE_PROJECT_DIR`, both shells, a failing test first, bash 3.2); how to re-sync vendored components without losing local adaptations
- **CLAUDE.md**: the guards fail closed, and they read the command text rather than its quoting, so text that names a tool belongs in a script file or heredoc
- **Skills**: re-synced `claude-api` and `mcp-builder` with anthropics/skills `ca45fc4`. `claude-api` gains Claude Haiku 5.5 as the current Haiku, dynamic workflows and four more Managed Agents quickstarts (`bug-hunter`, `explainer-video-maker`, `performance-tuner`, `watchlist-scanner`), plus the Managed Agents and preserved-thinking fixes; `mcp-builder` teaches v2 of the MCP TypeScript SDK (`reference/node_mcp_server_v2.md`). The local fix to `mcp-builder`'s evaluation script and guide, which upstream still ships with retired model ids, is kept. The other eight anthropics/skills skills had no upstream changes
- **django-security skill**: taken from ECC `95e6e4e`. `SECURE_BROWSER_XSS_FILTER`, a no-op since Django 4.0, is dropped, and `CSRF_COOKIE_HTTPONLY` is `False` so the skill's own AJAX example can read the CSRF token from `document.cookie`; `SESSION_COOKIE_HTTPONLY` stays `True`
- **README credits**: the agents and commands from claude-plugins-official were checked against upstream `a7ba5b9`. Eight match it; `comment-analyzer`, `silent-failure-hunter` and `/revise-claude-md` differ only by local adaptations (Python `logging` and `AppError` in place of upstream's Sentry/`errorIds.ts` references, prose trigger descriptions, `CLAUDE.local.md` and rules discovery), which are kept. `silent-failure-hunter` is now marked "(adapted)"

### Fixed

- **Read deny rules blocked source code**: `**/*token*`, `**/secret*` and `**/credentials*` matched a word in the file name, and a Read deny rule also refuses writes, so Claude could neither read nor edit `auth/tokens.py`, `tokenizer.py`, `secrets.py`, `secret_manager.py` or `credentials.py` — nor this template's own `claude-api/shared/token-counting.md`. They are replaced by credential-file shapes: `secrets.{json,yaml,yml,toml}`, `*.secret`, `credentials.json`, `credentials`, `*.token`, `token.json`. Credential files that were not covered before are added: `.pypirc` (PyPI upload tokens) and `.netrc` in the project and the home directory, and `~/.aws/credentials`. `tests/unit/test_permission_rules.py` checks both sides

- **Regressions and gaps found in a second review** of the hook work:
  - `protect-main` (PowerShell): turning parentheses into spaces let a `git` call in a condition hide a script block's commands, so `if ((git branch …) -eq "x") { Remove-Item -Recurse -Force ~ }` passed. Braces now end a subcommand
  - `enforce-uv`: the pass-through for the `py` launcher's own options (`py --list`) let a chained command through (`py --list && pip install requests`); it now applies to a simple command only
  - `enforce-uv`: a rewrite approved commands embedded in `$(…)`, backticks or `<(…)` (`python $(pip install requests)` ran without a prompt). Those now make a command non-simple, so it is denied instead
  - `enforce-uv`: separators inside quoted strings and file-descriptor redirects no longer make a command non-simple, so `pytest -x 2>&1` and `python -c "import sys; print(sys.prefix)"` are rewritten again instead of denied
  - `protect-main`: `--attr-source` and `--super-prefix` are skipped with their values, so `git --attr-source HEAD push --force …` is checked
- **fastapi-patterns example**: an explicit `null` in `PATCH /users/{id}` reached a NOT NULL column and came back as a 409 "already exists"; it is now a 422. Tokens must carry `exp`, `iss` and `sub`, and the issuer is verified, as `rules/security.md` requires (PyJWT checks `exp` only when present). Argon2 hashing and verification run in a worker thread through `anyio` instead of blocking the event loop. `example/uv.lock` is committed, CI runs the example with `--locked` so a new upstream warning can't fail `main` under `-W error`, and Dependabot keeps the lock current
- **.env.example**: the four environment variables added to the README were missing

- **auto-lint hook reformatted files outside the project**: it ran `ruff check --fix` and `ruff format` on any edited `.py` file, so a scratch file or a file in another repository was rewritten under this project's rules (ruff formats a path passed explicitly even when the project's `include` leaves it out). It now acts only on files under `$CLAUDE_PROJECT_DIR`, comparing the Windows spellings of a path (`C:\…`, `C:/…`, `/c/…`) as equal, and runs ruff from the project root so the project's configuration applies after a `cd`
- **enforce-uv skipped any command that mentioned uv**: one `uv run`, `uv sync` or `uvx` anywhere exited the hook early, so `uv sync && pip install requests` or `uv run pytest; ruff check` went through unchecked. The early exit is gone; the rules already match a tool only at the start of a command or after a separator, so uv's own arguments (`uv add --dev pytest`, `uv run --with ruff ruff check .`) still pass

- **Hooks stopped guarding after a `cd`**: Claude Code runs a hook in Claude's current directory, which follows every `cd`, and the commands in `settings.json` named their scripts relative to the project root (`bash .claude/hooks/protect-main.sh`). After `cd tests`, the script was not found, and a hook that can't start is a non-blocking error, so a `git push --force` went ahead (reproduced in a live session). Every hook command now uses `"$CLAUDE_PROJECT_DIR/.claude/hooks/…"`, and `session-start.sh` and `verify.sh` change to the project root first: from a subdirectory they found no `pyproject.toml` and skipped their checks without a word
- **Guards failed open**: a guard that couldn't start, timed out or crashed (for example with `jq` missing) let the command through. `enforce-uv` and `protect-main` now set `"onFailure": "block"` (Claude Code v2.1.295+)
- **enforce-uv rewrites dropped the rest of the tool input**: `updatedInput` replaces the whole input, and the hook sent only `command`, so a rewritten `pytest` lost its `timeout` (back to the 2-minute default), `run_in_background` and `description`. The rewrite now carries the original input over and changes only `command`

- **enforce-uv hook, rewrites approving chained commands**: a rewrite answers `allow`, which also skips the permission prompt, and it was offered whenever the command *started* with the tool, so `py x.py && pip install requests` (and the same with `python`) was approved whole, past the pip guard. A multi-line command was also mangled (`cd sub` + `py x.py` became `uv run pythoncd sub…`). Rewrites are now offered only for a one-line command with no `;`, `&` or `|`; everything else goes to the deny rules. The `py` launcher's own `--list`/`-0` options and the Python install manager's `install`/`list` commands now pass through instead of being rewritten into options python rejects
- **protect-main hook, bypasses found in review**: git global options with a separate value (`--git-dir .git`, `--work-tree`, `--namespace`) were read as the subcommand; `/usr/bin/git` and `git.exe` were not recognised; `--force-if-includes` counted as a lease though git ignores it without `--force-with-lease`, and `--no-force-with-lease` did not cancel one; `rm -rf /**` was not broad; `-WhatIf:$false` counted as a dry run; a PowerShell target inside parentheses (`(Join-Path $HOME "*")`, `$($HOME)`) was cut off from its `Remove-Item`; and `sudo -u git rm -rf /` took the user name for git. `sudo` is now wired for PowerShell too, since Windows 11 24H2 ships one
- **Here-string stripping**: a line ending in a string that ends with `@` (`$to = "dev@"`) was taken for a here-string opener, hiding every following line from both guards. An opener must now start a token and sit outside any open string

- **Status line on Windows**: `settings.json` launched it with `python3`, which python.org's Windows installer does not provide, so the name resolved to the Microsoft Store stub, which prints an install hint and exits non-zero, leaving the status line blank. It now runs with `uv run --no-project python`, which uv provides on every platform; `--no-project` skips the project sync, and the launch measured faster than `python3` on Windows (≈96 ms against ≈225 ms)
- **enforce-uv hook**: Windows' `py` launcher was not intercepted on either shell, so `py script.py` ran outside the uv environment and `py -m pip install` went through. A simple `py` call is now rewritten to `uv run python`; `py -m pip` is denied like `python -m pip`; a version selector (`py -3.12`, `py -V:3.12`) is denied with the `uv run --python <version>` equivalent, since its suffixes have no reliable translation. Wired with `Bash(py *)` and `PowerShell(py *)`
- **protect-main hook**: one regex per rule let common dangerous forms through — `git push origin HEAD:main`, `feature:main`, `:main`, `--all`, `-u origin main`, `git -C . push origin main`, a bare `git push` while main is checked out, force pushes spelled `-fu` or `+feature`, `git reset HEAD~1 --hard`, and `rm -r -f /`, `rm -R /`, `rm --recursive ~`, `rm -rf /*`, `rm -rf "$HOME"`, `rm -rf build /`. It also denied `git push origin main-fix` and `main:feature`, which write to other branches. The hook now splits the command into subcommands and reads each token: a push is judged by the branch each refspec writes to (the checked-out branch when none is named, read from the payload's `cwd` or `git -C`), and a recursive delete by whether any target is a root, home or working directory. `sudo rm` is wired through a new `Bash(sudo *)` condition
- **enforce-uv and protect-main hooks on Windows**: both were wired to the Bash tool only, so a `pip install`, `git push --force` or `git reset --hard` run through the PowerShell tool — the primary shell of a Windows session — skipped them, while `CLAUDE.md` and the README described those commands as blocked. `settings.json` now wires every guarded program for PowerShell as well (`rm` excepted: `rm -rf` is not valid PowerShell), and `hooks/lib/command-text.sh` strips PowerShell here-string bodies (`@'…'@`, `@"…"@`) the way it strips heredocs, so a commit message quoting a blocked command is not denied

- **Hook tests on Windows**: the `bash_executable` fixture resolved `bash` with a plain PATH lookup, which on Windows finds `C:\Windows\System32\bash.exe`, the WSL launcher, instead of Git Bash. Every hook run then failed with exit code 1 (66 of 79 tests locally) without WSL ever being asked for. The fixture now looks for Git for Windows' bash, the shell Claude Code runs hooks with: `CLAUDE_CODE_GIT_BASH_PATH` first, then the `bin/bash.exe` next to `git`, then any bash on PATH except the launcher

## [1.5.0] - 2026-10-15

### Added

- **README.md**: a "Credits" section and a Source column in the agent, skill and command tables, crediting [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) (Apache-2.0) and [ECC](https://github.com/affaan-m/ECC) (MIT) alongside anthropics/skills. Most of `.claude/` was vendored from these projects, but only anthropics/skills was cited, and both licenses require keeping the attribution

### Changed

- **Skills**: re-synced the ECC skills (upstream `b92f181`) and the claude-plugins-official skills (upstream `8f814f4`), which had not been updated since the initial import. Taken: the "Use when…" trigger clauses in every ECC description, `origin` moved under `metadata` (the Agent Skills spec has no top-level `origin` field), magic-byte upload validation in `django-security` in place of the extension-only check that accepted a renamed executable, a placeholder in place of a realistic-looking API key in `api-design`, and the Convex MCP entries in `claude-automation-recommender`. Left out: the Kysely section in `database-migrations` (TypeScript only), the installer-harness section in `docker-patterns` (specific to ECC's own repository), and the `postgres-patterns` links to skills not vendored here. The local uv/ruff adaptations in `deployment-patterns` and `django-verification` and the `CLAUDE.local.md` fix in `claude-md-improver` are kept

### Fixed

- **mcp-builder skill** (`scripts/evaluation.py`, `reference/evaluation.md`): the default model was `claude-3-7-sonnet-20250219`, retired on 2026-02-19, so running the evaluation script without `--model` used a retired id. Default is now `claude-sonnet-5-5`, and the examples point to `claude-opus-5-5` instead of the also-retired `claude-3-5-sonnet-20241022`. Upstream `anthropics/skills` still ships the old ids, so a future re-sync would bring them back (#22)
- **django-verification skill**: phases 5 to 11 still called `python`, `pip-audit` and `bandit` directly, which the `enforce-uv` hook denies, so Claude was told to run commands it would be refused. Also fixed, inherited from upstream: an unused `import environ` that crashed the environment check without django-environ, DEBUG and cache checks run outside Django's settings, a MySQL-only index query on a PostgreSQL template, a `tail -f` that never returns, and steps that changed the project during a verification (creating a superuser, `npm audit fix`). `safety check`, deprecated in favour of a `safety scan` that needs a Safety account, is dropped for `pip-audit`, and the example CI actions match `ci.yml`
- **deployment-patterns skill**: the uv Dockerfile now sets `UV_PYTHON_DOWNLOADS=0` — without it, a `requires-python` the base image does not satisfy makes uv download its own Python into the builder, and the `.venv` copied to the runner points at nothing. The uv image is pinned instead of `:latest`, which the skill's own best practices forbid; the code stays root-owned in the runner; `.venv` joins the `.dockerignore` advice; and the example CI test job uses uv instead of npm
- **claude-md-improver skill**: discovery matched only `CLAUDE.md` and `CLAUDE.local.md`, so an audit of this template missed `.claude/rules/`, where most of its instructions live. It now finds rules, `.claude/CLAUDE.md`, `AGENTS.md` and `@path` imports, and flags contradictions between them. The `#` shortcut tip, no longer in the Claude Code memory docs, is replaced by `/memory` and `/context`

## [1.4.0] - 2026-10-15

### Added

- **Dependabot** (`.github/dependabot.yml`): weekly grouped updates for GitHub Actions and the `uv` dependencies. `setup-uv` no longer publishes floating major tags, so the CI pin had no other way to stay current
- **Ruff**: `B` (flake8-bugbear) and `SIM` (flake8-simplify) added to the selected rules, after they found real defects in a project built from this template. The template's own code already passes both
- **.env.example** / **README.md**: `CLAUDE_CODE_DISABLE_WEB_FETCH` (Claude Code v2.1.285+), which turns off the WebFetch tool. Left commented out in `.env.example` rather than set to an explicit default: the changelog does not say whether `"0"` counts as unset, and a variable read as "set means on" would disable WebFetch for everyone who copies the file
- **README.md**: documented `attribution` alongside `disableAutoMode` and `language` as available but intentionally unset — hiding attribution is a behavior change, not a default. Recorded that `"attribution": false` makes older Claude Code versions skip the whole settings file, hooks and permissions included, so a shared file should use the object form `{"commit": false, "pr": false}`
- **Status line** (`.claude/statusline.py`): the session row now ends with the prompt-cache hit ratio, read from the `prompt_cache` object Claude Code has passed to status line scripts since v2.1.251 — green while the cache is warm, yellow once it has gone cold, since a cold cache means the next request re-processes the whole prompt at full price. Hidden until the first API response. Covered by `tests/unit/test_statusline.py`
- **README.md**: `/doctor prompt-audit` (v2.1.283+), to audit `CLAUDE.md`, skills, agents and commands for prompting patterns written for older models after customizing the template or upgrading a model; `/skill-doctor`, to find the bundled skills a project never uses and what they cost in context; the `AGENTS.md` fallback when no `CLAUDE.md` exists; the `PreModelSwitch` / `PostModelSwitch` hook events; and the `http`, `mcp_tool`, `prompt` and `agent` hook handler types
- **README.md**: recorded which upstream skills are deliberately not vendored (`academy-guide`, `discernment-nudge` and the design/communication skills) and why — each installed skill's description costs context in every session. `discernment-nudge`, added upstream in August, skips itself whenever the user is writing code, so it would almost never fire here
- **Tests** (`tests/`): 75 tests covering the six hook scripts. Each runs the real script in a subprocess against a crafted payload and asserts on the decision it emits — nothing is mocked, since "the hook silently stopped firing" is the regression worth catching and a mock cannot fail that way. Validated by mutation: reintroducing the pre-v1.3.0 `\b` boundary in `protect-main.sh` turns 8 tests red in both directions. `verify.sh`'s ruff/pytest body and `auto-lint.sh`'s formatting body are left uncovered on purpose
- **CI** (`.github/workflows/ci.yml`): GitHub Actions workflow on pull requests and pushes to `main`, running ruff (lint + format), `shellcheck --severity=warning` over the hook scripts, and `pytest`. Nothing verified this repository before — every earlier pull request merged without a single automated check
- **README.md**: a "Bash Sandbox" section, with a paste-ready `sandbox` block for a uv-based project. Deliberately not enabled in `.claude/settings.json`: the sandbox does not run on native Windows, and enabling it in checked-in project settings would warn at startup for every Windows contributor
- **README.md**: `bubblewrap` and `socat` added to the optional dependencies table, needed by the sandbox on Linux and WSL2
- **.env.example** / **README.md**: six Claude Code tuning variables — `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_OUTPUT_LENGTH`, `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` and `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`. The first two are the ones a pytest-based project hits in practice — a suite over two minutes gets killed mid-run, and verbose output truncates before the failure summary; the rest are recorded at their defaults

### Changed

- **CLAUDE.md**: new "Hooks" section listing what the hooks enforce — bare `python`/`pip`/`pytest`/`ruff` blocked in favour of `uv run`, formatting on every edit, verification on stop, destructive git and `rm` commands blocked. Claude only learned these by being denied. "Verification" now says the Stop hook already runs lint and tests, so they are not run twice per turn
- **CLAUDE.md** / **README.md**: placeholder renamed from `<YOUR_OPERATIVE_SYSTEM>` to `<YOUR_OPERATING_SYSTEM>`
- **CI** (`.github/workflows/ci.yml`): `astral-sh/setup-uv` bumped from v10.0.0 to v10.3.0
- **pyproject.toml** / **CI** (`.github/workflows/ci.yml`): removed explanatory comments; only the link to uv's dependency-groups docs remains. Dropped `extend-select = ["I"]`, already covered by `select`
- **Skills** (`django-verification`, `deployment-patterns`): aligned with the template's toolchain, which they contradicted since the initial commit. `django-verification` formatted with black and sorted imports with isort, and its CI example installed from `requirements.txt` with `pip`; it now uses `ruff format` (import sorting is already covered by ruff's `I` rules), `uv run` for every tool, and `astral-sh/setup-uv` with `uv sync --locked --group agents` in CI. The `deployment-patterns` Dockerfile built from a `requirements.txt` the template never ships; it now installs from `pyproject.toml` and `uv.lock` with `uv sync --locked --no-dev`, in a dependencies-first layer, and runs from the project's `.venv`
- **Agents** (`.claude/agents/`): prompt audit against Claude Opus 5.5 (`/doctor prompt-audit`). Removed pressure language that makes current models over-apply a rule — "Be thorough, be paranoid", "zero tolerance… no matter how minor", "Edge Cases You MUST Test for every function" — from `security-reviewer`, `silent-failure-hunter`, `comment-analyzer` and `tdd-guide`, and `security-reviewer`'s "When to Run" section, which the agent only reads once it is already running. `code-reviewer`'s description no longer says "MUST BE USED for all code changes", which routed trivial edits to a subagent
- **Agents** (`.claude/agents/`): the worked examples in the `description` of `comment-analyzer`, `silent-failure-hunter`, `pr-test-analyzer` and `type-design-analyzer` moved into a "When to invoke" section of the body — descriptions ride in every request. Three of the four now match the current upstream `pr-review-toolkit` plugin
- **Agents** (`planner`, `architect`): both descriptions claimed "planning new features"; each now names its own boundary (step-by-step plan versus structural decision and ADR). `planner` lost its only worked example, a TypeScript/Next.js/Supabase plan with `.ts` paths that a Python template's plans would imitate
- **Agents** (`comment-analyzer`): its read-only role is enforced with a `tools` allowlist instead of an `IMPORTANT` line, since it inherited every tool, `Edit` included
- **Agents** (`database-reviewer`): the RLS pattern is no longer the Supabase-only `(SELECT auth.uid())`; Supabase stays as an example
- **Commands** (`review-pr`): the subagent tool is called `Agent`, not `Task`
- **Settings** (`.claude/settings.json`): `fallbackModel` moved from `claude-sonnet-5`/`claude-haiku-4-5-20251001` to `claude-sonnet-5-5`/`claude-haiku-5-5`, the current default Sonnet (v2.1.284) and Haiku (v2.1.293) on the Anthropic API — both 1M context, and cheaper than the models they replace
- **Skills** (`.claude/skills/`): re-synced `claude-api` and `frontend-design` from upstream `f17010c` to `683bc88` (2026-10-05); the other eight vendored skills were already identical. `claude-api` again carried the consequential change: it defaulted to `claude-opus-5` and its model table lacked Opus 5.5, Sonnet 5.5, Fable 5.1 and Mythos 5.1. Upstream also added `shared/cost-optimization.md`, the `shared/evals/` guides (build-eval, eval and cost hill-climbing), `python/claude-api/sdk-upgrade.md` for the `anthropic` 0.x → 1.x migration, `shared/admin-api.md`, `shared/prompt-audit.md` and the Managed Agents quickstarts. `frontend-design` was tightened to avoid generic design defaults
- **README.md**: the hooks section no longer states an exact event count, which had drifted from 32 as new events shipped
- **Skills** (`.claude/skills/`): re-synced the ten skills vendored from [anthropics/skills](https://github.com/anthropics/skills) — `claude-api`, `doc-coauthoring`, `docx`, `frontend-design`, `mcp-builder`, `pdf`, `pptx`, `skill-creator`, `webapp-testing`, `xlsx` — against upstream `f17010c`. They had been copied on 2026-03-20 and never refreshed, accumulating five months of upstream change:
  - **`claude-api`** was the consequential one: it still told Claude to default to `claude-opus-4-6`, and its `shared/models.md` predated Opus 5, Sonnet 5 and Fable 5 — a reference skill steering code toward superseded model IDs. Upstream also split the per-language docs into directories, replaced the `*/agent-sdk/` pages with `shared/agent-design.md`, and added the Managed Agents doc set
  - **`docx`, `pptx`, `xlsx`** picked up upstream's 2026-07-17 consolidation of the shared `scripts/office/` helpers, which carries security fixes, plus `.dotx`/`.potx`/`.xltx` template support
  - **`frontend-design`** was rewritten upstream from "production-grade interfaces" into visual-design direction
  - The remaining skills changed only in `LICENSE.txt`, or not at all
- **pyproject.toml**: ruff's `include` was `["pyproject.toml", "src/**/*.py"]`, which matched nothing this repository actually ships, since there is no `src/`. Extended to `tests/**/*.py` and `.claude/statusline.py`, with `tests` added to `known-first-party`. Vendored `.claude/skills/` scripts stay out of scope
- **README.md**: recorded which ten skills are vendored copies from upstream, that they do not self-update, and the sync point (`f17010c`, 2026-08-13) so the next refresh has a baseline. Refreshed the `claude-api`, `docx`, `pptx`, `skill-creator` and `frontend-design` rows to match their new upstream descriptions
- **README.md**: rewrote the passages that narrated change instead of describing the current state — the fullscreen-rendering and background-subagent defaults, the permission-mode label, and the rationale for the hook tests. Change history belongs in this file, not in the README
- **CONTRIBUTING.md**: the contributor verification command ran ruff alone while CI also runs the hook tests, so a contributor could be green locally and red in CI. Aligned both commands, noted that `shellcheck` runs in CI, and recorded that the hook tests need `bash` and `jq` on PATH (they skip without them)
- **README.md**: replaced the "many more events" aside in the hooks section with the current count (32) and the events most useful for extending this setup
- **README.md**: documented that `permissions.defaultMode: "default"` is labeled "Manual" in the interface, with `"manual"` accepted as an alias
- **Settings** (`.claude/settings.json`): added `permissions.defaultMode: "default"` explicitly — same behavior as the implicit default, but now visible and easy to customize
- **Settings** (`.claude/settings.json`): `fallbackModel` refreshed from the stale `claude-sonnet-4-6`/`claude-haiku-4-5` IDs to the current `claude-sonnet-5`/`claude-haiku-4-5-20251001`
- **Hooks** (`enforce-uv.sh`, `protect-main.sh`): added `if` conditions to their `PreToolUse` entries so they only spawn on matching Bash commands (Python/pip tooling, git/rm) instead of every Bash call
- **.env.example**: added `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS="0"` (explicit default; set to `1` to hide Claude Code's own bundled skills and workflows, project `.claude/skills/` is unaffected)
- **.env.example**: `CLAUDE_CODE_NO_FLICKER` default flipped to `1` to match the current Claude Code default
- **README.md**: documented `permissions.disableAutoMode` and `language` as available but intentionally unset — neither has a neutral value that preserves default behavior
- **README.md**: synced the `fallbackModel` example, documented the hook `if` conditional field, updated the `CLAUDE_CODE_NO_FLICKER` and `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` rows, and bumped the RTK reference to v0.43.0 with `rtk gain`

### Removed

- **Commands** (`.claude/commands/code-review.md`): deleted, because `/code-review` is now a built-in Claude Code command and a project command of the same name shadows it — the built-in was absent from the session's skill list until this file was removed. The built-in supersedes the copy. The `code-reviewer` agent and `/review-pr` are unaffected

### Fixed

- **Agents** (`silent-failure-hunter`): it told the reviewer that "CLAUDE.md" defines `logError`, `logForDebugging`, Sentry error IDs from `constants/errorIds.ts` and Statsig — leftovers from the TypeScript codebase the agent was copied from. Reviews asked for functions that do not exist here. It now checks against the `logging` module and the `AppError` hierarchy the rules prescribe
- **Agents** (`refactor-cleaner`, `security-reviewer`): `vulture`, `autoflake`, `pip-audit` and `safety` live only in the uv `agents` group and `enforce-uv` does not rewrite them, so the bare commands failed as not found; `pip list` was denied outright by the hook. All now run through `uv run` / `uv pip`, with a note to `uv sync --group agents`
- **Agents** (`refactor-cleaner`): "Commit after each batch" contradicted `git-workflow.md`, which forbids autonomous commits; it now proposes each commit
- **Agents** (`architect`): pointed at a "Default Infrastructure Stack" section that `CLAUDE.md` does not have; it is "Tech Stack"
- **Commands** (`/notebook-review`): referenced a "Notebook review skill" that does not exist, reviewed "the files listed in the prompt above" and posted to `$PR_NUMBER` — neither is ever supplied to a slash command, a leftover from a CI prompt. It now reviews the files passed as arguments and no longer posts to GitHub on its own
- **Commands** (`/revise-claude-md`) and **Skills** (`claude-md-improver`): looked for `.claude.local.md` and `.claude.md`, which Claude Code never loads; the personal file is `CLAUDE.local.md`. `/revise-claude-md` also ran `find` through Bash, outside its `allowed-tools`, and now uses Glob and considers `.claude/rules/`
- **Skills** (`django-verification`): `pip list --outdated` is denied by `enforce-uv`; it is `uv pip list --outdated`
- **Hooks** (`enforce-uv.sh`, `protect-main.sh`): both matched their patterns against the raw command string, so text carried in a heredoc body was read as code. A `gh pr create --body "$(cat <<'EOF' … EOF)"` whose description quoted `ruff format` after an `&&`, or `pip install`, or `rm -rf /` at the start of a line, was denied — the hook blocking a command that never intended to run any of it. Found when `enforce-uv` refused the `gh pr create` for the documentation coherence pass. Both now match against the command with heredoc bodies stripped, via a shared `hooks/lib/command-text.sh`; rewrites still emit the original command. Code before or after a heredoc is unaffected. The deliberate trade is that a heredoc fed to an interpreter (`bash <<EOF`) is no longer inspected — these hooks guard against slips, and a false deny costs real work every time it fires. Covered by `tests/unit/test_heredoc_false_positives.py`
- **.gitignore**: the packaging block's `lib/` and `lib64/` rules were unanchored, so they ignored *any* directory named `lib` anywhere in the tree — silently swallowing `.claude/hooks/lib/` here, and a nested `src/<pkg>/lib/` in any project built from this template. Anchored both to the repository root, where distutils actually writes them
- **Hooks** (`session-start.sh`): `input=$(cat)` assigned the payload to a variable the script never read (shellcheck `SC2034`), caught by the new CI on its first run. Not a bug — the hook inspects the filesystem, not the payload — but the dead assignment implied otherwise. Replaced with `cat >/dev/null` and a comment noting stdin is drained so Claude Code's write to the pipe completes
- **Hooks** (`protect-main.sh`): the broad `rm -rf` guard used `\b` to close each dangerous target (`/`, `.`, `..`, `~`), which does not behave as a token boundary — it matches on any adjacent word character and never matches at end-of-string. The guard let through the most common forms (`rm -rf .`, `rm -rf ..`, `rm -rf /`, `rm -rf ~`) while incorrectly blocking legitimate targets like `rm -rf .git` and `rm -rf ~/tmp-dir`. Replaced with `($|\s)` so it matches the whole token
- **Settings** (`.claude/settings.json`): the `enforce-uv.sh`/`protect-main.sh` `PreToolUse` entries combined multiple patterns in one `if` string; the field holds exactly one permission rule with no `||` or list syntax, so the condition never matched and both hooks silently stopped firing — taking `protect-main.sh`'s force-push, push-to-main, `git reset --hard` and `rm -rf` guards with them. Split each pattern into its own handler entry (8 for `enforce-uv.sh`, 2 for `protect-main.sh`)
- **README.md**: the subagents section claimed nesting goes "up to 5 levels deep"; the default is 3 layers below the main conversation. Documented `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` as the way to change it
- **README.md**: the `/orchestrate` row named stages (`planner → tdd → code-review → security`) matching no agent names. Corrected to the agents the command drives: `planner → tdd-guide → code-reviewer → security-reviewer`
- **README.md**: the optional-dependency table credited `jq` to three hooks; all six parse their payload with it, so a partial install would break the other three
- **README.md**: the project tree and the CI section did not list the workflow's shellcheck and pytest steps, and the ruff scope line omitted `tests/`

## [1.3.0] - 2026-06-14

### Added

- **pyproject.toml**: `[dependency-groups]` (PEP 735) — `dev` group (`ruff`, `pytest`, `pytest-cov`) installed by default with `uv sync`, plus an opt-in `agents` group (`mypy`, `bandit`, `pip-audit`, `safety`, `vulture`, `autoflake`) for tooling invoked only by on-demand agents (`uv sync --group agents`)
- **Settings** (`.claude/settings.json`): `fallbackModel` chain (`claude-sonnet-4-6`, `claude-haiku-4-5`) so sessions continue on a backup model when the primary is overloaded or unavailable
- **Hooks** (`verify.sh`): `Stop` hook that runs `ruff check` + `pytest` when Claude finishes a turn and, on failure, blocks the stop and feeds the errors back so Claude keeps fixing until the project is green (loop-guarded via `stop_hook_active`)
- **Hooks** (`guard-secrets.sh`): `UserPromptSubmit` hook that blocks prompts containing a hardcoded secret (AWS/GitHub/Google/Slack/Anthropic/OpenAI keys, PEM private keys), complementing the file-level `deny` read rules
- **Hooks** (`session-start.sh`): `SessionStart` hook that checks the uv environment (`.venv` presence, `uv.lock` freshness) and injects the status into the session context
- **.gitattributes**: force `*.sh` to LF so the shell hooks stay runnable on Windows checkouts (`core.autocrlf`)

### Changed

- **Hooks** (`enforce-uv.sh`, `protect-main.sh`): migrate `PreToolUse` output from the deprecated top-level `decision`/`reason` fields to the current `hookSpecificOutput.permissionDecision`/`permissionDecisionReason` format
- **Hooks** (`enforce-uv.sh`): auto-rewrite a simple bare `python`/`pytest`/`ruff`/`mypy`/`bandit` invocation to `uv run ...` via `updatedInput` (PreToolUse `allow`) instead of blocking it; `pip` and compound commands still deny with guidance
- **Agents** (`pr-test-analyzer`, `silent-failure-hunter`, `type-design-analyzer`): replace hardcoded "Daisy" persona in `description` examples with a generic user reference
- **README.md**: document the PEP 735 dependency groups as a setup step; sync with recent Claude Code releases (subagent nesting up to 5 levels deep, the full `permissionDecision` set with `updatedInput`, additional hook events, the new `fallbackModel` setting); add `.gitattributes` to the project structure tree
- **CLAUDE.md**: clarify the dependency commands — `uv sync` installs the default `dev` group only; add `uv sync --group agents` for the opt-in agent tooling

### Fixed

- **protect-main.sh**: `git push --force-with-lease` was blocked instead of allowed because `grep` parsed the `--force-with-lease` pattern as an option; pass `--` to end option parsing so the exclusion works as intended

## [1.2.0] - 2026-04-24

### Added

- **Git workflow rules** (`.claude/rules/git-workflow.md`): branching strategy (GitHub Flow) and proactive proposals — agent proposes `git init`, branch creation, commits, push, and PRs instead of acting autonomously; handles existing branch scope detection

### Changed

- **README.md**: simplified RTK install instructions

## [1.1.0] - 2026-04-04

### Added

- **Status line** (`.claude/statusline.py`): Python cross-platform status bar showing model/directory/git info, context usage bar with cost/duration, and rate limit usage bars for 5h/7d windows
- **Permissions** (`.claude/settings.json`): pre-configured `allow` rules for common uv commands and `deny` rules blocking access to sensitive files (.env, secrets, credentials, private keys, SSH keys, certificates, tokens)
- **JSON schema** (`$schema`): added to settings.json for editor autocompletion and validation
- **CONTRIBUTING.md**: guide for contributors — development setup, coding standards, PR workflow
- **CODE_OF_CONDUCT.md**: Contributor Covenant 2.1
- **SECURITY.md**: vulnerability reporting policy

### Changed

- **pyproject.toml**: added `license`, `authors`, `keywords`, `classifiers` (PEP 621 metadata) and `[project.urls]` section (Homepage, Repository, Issues, Changelog)
- **README.md**: status line documented as pre-configured component (was a tip); added Permissions section; added MCP server recommendations with usage guidance; added RTK as recommended optional dependency; added `CLAUDE_CODE_NO_FLICKER` to environment variables table; updated project structure tree with new community files
- **.env.example**: added `CLAUDE_CODE_NO_FLICKER` variable
- **Deny rules**: use explicit environment-specific patterns (`.env.local`, `.env.production`, etc.) instead of broad `.env.*` glob, so `.env.example` remains readable

## [1.0.0] - 2026-03-20

### Added

- **CLAUDE.md**: project instructions file with naming conventions, modern Python syntax, tech stack, common commands, and verification section
- **Rules** (`.claude/rules/`): 10 modular coding standards — api-patterns, architecture, compaction, documentation, exception-handling, git-workflow, project-structure, python-idioms, security, testing
- **Agents** (`.claude/agents/`): 13 specialized subagents — architect, code-architect, code-explorer, code-reviewer, comment-analyzer, database-reviewer, planner, pr-test-analyzer, refactor-cleaner, security-reviewer, silent-failure-hunter, tdd-guide, type-design-analyzer
- **Commands** (`.claude/commands/`): 11 slash commands — build-fix, clean-gone, code-review, commit, commit-push-pr, feature-dev, notebook-review, orchestrate, review-pr, revise-claude-md, test-coverage
- **Skills** (`.claude/skills/`): 22 skills covering API design, Claude API, Claude automation, CLAUDE.md improvement, Django, Docker, databases, document generation, interactive playgrounds, and more
- **Hooks** (`.claude/hooks/`): 3 deterministic guardrails — enforce-uv (blocks bare pip/python/pytest/ruff/mypy/bandit, suggests uv equivalents), auto-lint (runs ruff check + format after Python file edits), protect-main (blocks force push, direct push to main/master, git reset --hard, broad rm -rf)
- **Settings** (`.claude/settings.json`): project-level hook configuration with PreToolUse and PostToolUse event bindings
- **MCP server templates** (`mcp_config/`): pre-configured context7, playwright, postgres, and docker servers for Windows and Linux/Mac
- **Project scaffolding**: pyproject.toml with ruff and pytest config, .python-version, .env.example, .gitignore
