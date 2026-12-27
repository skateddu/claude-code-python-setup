# Claude Code Python Setup

[![CI](https://github.com/skateddu/claude-code-python-setup/actions/workflows/ci.yml/badge.svg)](https://github.com/skateddu/claude-code-python-setup/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/skateddu/claude-code-python-setup)](LICENSE)
[![Python >= 3.10](https://img.shields.io/badge/python-%3E%3D3.10-blue)](https://www.python.org/)
[![GitHub stars](https://img.shields.io/github/stars/skateddu/claude-code-python-setup)](https://github.com/skateddu/claude-code-python-setup/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/skateddu/claude-code-python-setup)](https://github.com/skateddu/claude-code-python-setup/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/skateddu/claude-code-python-setup)](https://github.com/skateddu/claude-code-python-setup/commits/main)

A ready-to-use `.claude` configuration for Python development projects with Claude Code. Includes curated agents, commands, skills, and MCP server templates.

## Prerequisites

### Claude Code

Claude Code requires a **Pro, Max, Teams, Enterprise, or Console** account (the free Claude.ai plan does not include Claude Code access).

**System requirements:**

- macOS 13.0+ / Windows 10 1809+ / Ubuntu 20.04+ / Debian 10+
- 4 GB+ RAM
- Internet connection
- On Windows: [Git for Windows](https://git-scm.com/downloads/win) is required

**Installation:**

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex
```

```powershell
# Windows (alternative: WinGet)
winget install Anthropic.ClaudeCode
```

After installation, navigate to your project directory and run `claude` to start. On first run, follow the browser prompts to authenticate.

Verify with:

```bash
claude --version
claude doctor     # detailed check
```

**Minimum version: v2.1.295.** The guard hooks set `"onFailure": "block"`, introduced in that release, so that a guard which can't run blocks the command instead of letting it through (see [Hooks](#hooks-claudehooks)). Features noted with a later version elsewhere in this README are optional.

> Full documentation: [code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)

### Optional Dependencies

Some components require additional tools. Install only what you need:

| Dependency | Required by | Install |
|-----------|-------------|---------|
| **Node.js 18+** | context7, playwright MCP servers | [nodejs.org](https://nodejs.org/) |
| **Python >= 3.10 + uv** | postgres, docker MCP servers | [docs.astral.sh/uv](https://docs.astral.sh/uv/getting-started/installation/) |
| **Docker** | docker MCP server | [docker.com](https://www.docker.com/get-started/) |
| **PostgreSQL** | postgres MCP server | Running instance (local or remote) |
| **jq** | all six hooks — each one parses its payload and builds its response with it | [jqlang.github.io/jq](https://jqlang.github.io/jq/download/) |
| **bubblewrap + socat** | [Bash sandbox](#bash-sandbox-opt-in-not-enabled-here) on Linux/WSL2 only (macOS needs nothing; native Windows unsupported) | your package manager |
| **[RTK](https://github.com/rtk-ai/rtk)** | token optimization (recommended) | [install guide](https://github.com/rtk-ai/rtk#installation) |

> `npx` comes with Node.js. `uvx` comes with uv. No additional installs needed beyond the base tools.

> **Token savings tip**: [RTK (Rust Token Killer)](https://github.com/rtk-ai/rtk) (v0.43.0+) is a CLI proxy that reduces token consumption by 60-90% on common dev commands (git, tests, build, lint). Run `rtk init -g` to install a hook that automatically optimizes all shell commands in Claude Code sessions, then `rtk gain` to see per-command and session token savings.

## Project Structure

```
claude-code-python-setup/
├── .claude/
│   ├── agents/              # Specialized subagents
│   │   ├── architect.md
│   │   ├── code-architect.md
│   │   ├── code-explorer.md
│   │   ├── code-reviewer.md
│   │   ├── comment-analyzer.md
│   │   ├── database-reviewer.md
│   │   ├── planner.md
│   │   ├── pr-test-analyzer.md
│   │   ├── refactor-cleaner.md
│   │   ├── security-reviewer.md
│   │   ├── silent-failure-hunter.md
│   │   ├── tdd-guide.md
│   │   └── type-design-analyzer.md
│   ├── commands/            # Slash commands (/command-name)
│   │   ├── build-fix.md
│   │   ├── clean-gone.md
│   │   ├── commit.md
│   │   ├── commit-push-pr.md
│   │   ├── feature-dev.md
│   │   ├── notebook-review.md
│   │   ├── orchestrate.md
│   │   ├── review-pr.md
│   │   ├── revise-claude-md.md
│   │   └── test-coverage.md
│   ├── hooks/                # Deterministic guardrails
│   │   ├── lib/
│   │   │   └── command-text.sh  # Strips heredoc / here-string bodies before matching
│   │   ├── session-start.sh  # Check uv env (.venv, lockfile) at session start
│   │   ├── guard-secrets.sh  # Block prompts containing hardcoded secrets
│   │   ├── enforce-uv.sh     # Rewrite bare python/py/pytest to uv run, block pip
│   │   ├── protect-main.sh   # Block force push, push to main, broad rm -rf / Remove-Item
│   │   ├── auto-lint.sh      # Auto-format Python files with ruff after edits
│   │   └── verify.sh         # Run ruff + pytest on Stop; block until green
│   ├── rules/                # Modular coding standards
│   │   ├── api-patterns.md   # FastAPI/Pydantic (path-scoped)
│   │   ├── architecture.md
│   │   ├── compaction.md
│   │   ├── documentation.md
│   │   ├── exception-handling.md
│   │   ├── git-workflow.md
│   │   ├── project-structure.md
│   │   ├── python-idioms.md
│   │   ├── security.md
│   │   └── testing.md
│   ├── settings.json          # Project-level hooks, permissions, status line
│   ├── statusline.py          # Status line script (Python, cross-platform)
│   └── skills/                # Reference docs and scripts
│       ├── api-design/
│       ├── claude-automation-recommender/
│       ├── claude-md-improver/
│       ├── database-migrations/
│       ├── deployment-patterns/
│       ├── django-patterns/
│       ├── django-security/
│       ├── django-tdd/
│       ├── django-verification/
│       ├── doc-coauthoring/
│       ├── docker-patterns/
│       ├── docx/
│       ├── fastapi-patterns/
│       ├── frontend-design/
│       ├── mcp-builder/
│       ├── pdf/
│       ├── playground/
│       ├── postgres-patterns/
│       ├── pptx/
│       ├── skill-creator/
│       ├── webapp-testing/
│       └── xlsx/
├── .github/
│   ├── ISSUE_TEMPLATE/      # Bug report and feature request forms
│   ├── dependabot.yml       # Weekly grouped bumps for Actions and uv deps
│   ├── pull_request_template.md
│   └── workflows/
│       └── ci.yml           # Lint, shellcheck, hook tests on every PR
├── mcp_config/
│   ├── linux_mac.mcp.json   # MCP server config (Linux/Mac)
│   └── windows.mcp.json     # MCP server config (Windows)
├── tests/
│   ├── conftest.py          # Fixtures that run a hook against a payload
│   ├── hook_harness.py      # HookResult and payload builders
│   └── unit/                # One file per hook, asserting its decisions
├── .env.example             # Environment variables template
├── .gitattributes           # Force *.sh to LF so hooks run on Windows
├── .gitignore
├── .python-version          # Python version pin for uv
├── CHANGELOG.md             # Version history (Keep a Changelog format)
├── CLAUDE.md                # Project instructions (< 200 lines, imports rules)
├── CODE_OF_CONDUCT.md       # Contributor Covenant 2.1
├── CONTRIBUTING.md          # How to contribute, setup, PR workflow
├── LICENSE                  # MIT License
├── pyproject.toml           # Project metadata, ruff and pytest config
├── README.md
└── SECURITY.md              # Vulnerability reporting policy
```

## Setup

### 1. Copy the `.claude` folder

Copy the `.claude/` directory and `CLAUDE.md` into the root of your project.

Then open `CLAUDE.md` and replace the `<YOUR_OPERATING_SYSTEM>` placeholder with your actual OS (e.g., `Windows 11`, `macOS 15`, `Ubuntu 24.04`).

### 2. Configure MCP servers

Copy the appropriate MCP template to `.mcp.json` in your project root:

```bash
# Windows
cp mcp_config/windows.mcp.json .mcp.json

# Linux / Mac
cp mcp_config/linux_mac.mcp.json .mcp.json
```

> `.mcp.json` is gitignored so each developer can use the template matching their OS.

### 3. Set environment variables (optional)

Some components use environment variables for configuration. These must be **system environment variables** (Claude Code does not read `.env` files). See `.env.example` for all available variables and defaults.

```bash
# Linux / Mac — add to ~/.bashrc or ~/.zshrc
export POSTGRES_USER=myuser
export POSTGRES_PASSWORD=mypassword
export POSTGRES_HOST=localhost
export POSTGRES_PORT=5432
export POSTGRES_DB=mydb
export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=85
```

```powershell
# Windows — via setx or System Properties > Environment Variables
setx POSTGRES_USER myuser
setx POSTGRES_PASSWORD mypassword
setx POSTGRES_HOST localhost
setx POSTGRES_PORT 5432
setx POSTGRES_DB mydb
setx CLAUDE_AUTOCOMPACT_PCT_OVERRIDE 85
```

| Variable | Used by | Default | Description |
|----------|---------|---------|-------------|
| `POSTGRES_*` | postgres MCP server | see `.env.example` | Database connection parameters |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | Claude Code | `95` | Context % threshold that triggers auto-compaction (lower = compacts earlier, reduces response time) |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | Claude Code | `0` (disabled) | Set to `1` to enable Agent Teams: spawning a teammate via the Agent tool's `name` parameter implicitly forms a team for the session (no `TeamCreate`/`TeamDelete` setup needed) ([docs](https://code.claude.com/docs/en/agent-teams)) |
| `CLAUDE_CODE_NO_FLICKER` | Claude Code | `1` (enabled) | Fullscreen rendering (flicker-free display, flat memory usage, mouse support) is the default; set to `0` for the classic renderer, or use `"tui": "fullscreen"` in `settings.json` ([docs](https://code.claude.com/docs/en/fullscreen)) |
| `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS` | Claude Code | `0` (enabled) | Set to `1` to hide the skills and workflows bundled with Claude Code itself (e.g. `/init`, `/security-review`); plugin skills and this project's own `.claude/skills/` are unaffected. Equivalent to `"disableBundledSkills": true` in `settings.json` ([docs](https://code.claude.com/docs/en/settings)) |
| `BASH_DEFAULT_TIMEOUT_MS` | Claude Code | `120000` (2 min) | Default timeout for Bash commands. Raise it if your test suite regularly runs longer than two minutes, otherwise `uv run pytest` gets killed mid-run |
| `BASH_MAX_OUTPUT_LENGTH` | Claude Code | `30000` (max `150000`) | Characters of command output Claude reads back. Raise it when verbose `pytest -v` output gets truncated before the failure summary |
| `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | Claude Code | `3` | How many layers of subagents can nest below the main conversation. Set `1` to turn nesting off ([docs](https://code.claude.com/docs/en/sub-agents)) |
| `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | Claude Code | `64` (`32` with 4 GB of memory or less) | How many subagents may run at once before `Agent` spawns start failing. The default was `20` before v2.1.349, so a value copied from an older `.env.example` now lowers the limit. Requires Claude Code v2.1.217+ ([docs](https://code.claude.com/docs/en/sub-agents)) |
| `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` | Claude Code | `200` | WebSearch calls allowed per session, counted across the main conversation **and every subagent**, so parallel research fan-outs draw on the same budget. Accepts a positive whole number — the cap can be raised but not turned off; `/clear` resets the count. Requires v2.1.212+ ([docs](https://code.claude.com/docs/en/tools-reference)) |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | Claude Code | `120000` (2 min) | How long a main-conversation MCP tool call may run before it moves to a background task instead of blocking the session. Set `0` to disable auto-backgrounding. Calls from subagents are never backgrounded. Requires v2.1.212+ ([docs](https://code.claude.com/docs/en/mcp)) |
| `CLAUDE_CODE_DISABLE_WEB_FETCH` | Claude Code | unset (enabled) | Set to `1` to turn off the WebFetch tool, for example where Claude must not reach arbitrary URLs. Requires v2.1.285+ |
| `CLAUDE_CODE_WEBFETCH_SILENCE_MS` | Claude Code | `30000` | How long WebFetch waits on a page that sends nothing before giving up; `0` turns the limit off. Raise it for slow documentation sites. Requires v2.1.336+ |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Claude Code | unset | How full the context gets before auto-compaction, from `100000` to `1000000` tokens. Suffixed values such as `200k` need v2.1.304+ (earlier, `200k` silently set a 100K window). A subagent's `autoCompactWindow` can lower it for that agent ([docs](https://code.claude.com/docs/en/model-config#set-the-auto-compact-window)) |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | Claude Code | unset | Effort level for subagents when nothing else sets one: an agent's `effort` frontmatter or an Agent call's `effort` take precedence, and `CLAUDE_CODE_EFFORT_LEVEL` overrides everything. Lower it to make delegated work cheaper. Requires v2.1.316+ |
| `CLAUDE_CODE_DISABLE_FILE_MENTIONS` | Claude Code | unset | Set to `1` to stop expanding `@` mentions of files and directories: Claude gets the paths with a note to read them with its file tools. Ignored in project and local settings. Requires v2.1.299+ ([docs](https://code.claude.com/docs/en/env-vars)) |
| `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` | Claude Code | `200000` | Context size at which idle compaction applies to a conversation left idle for about 54 minutes; values below `100000` are raised to it. Idle compaction is on by default; turn it off with `"idleCompaction": false` in `settings.json`. Requires v2.1.290+ ([docs](https://code.claude.com/docs/en/env-vars)) |

### 4. Verify MCP servers

Run `/mcp` inside Claude Code to check that all servers are connected.

### 5. Install development tooling (optional)

The `pyproject.toml` declares [PEP 735 dependency groups](https://docs.astral.sh/uv/concepts/dependencies/#dependency-groups) for the tools this setup relies on:

```bash
# Core tooling (ruff, pytest, pytest-cov) — used by the auto-lint hook,
# the enforce-uv hook, and the verification flow. Installed by default:
uv sync

# Agent tooling (mypy, bandit, pip-audit, safety, vulture, autoflake) —
# only needed by on-demand agents (security-reviewer, refactor-cleaner,
# code-reviewer). Opt in when required:
uv sync --group agents
```

## Components

### CLAUDE.md (project root)

`CLAUDE.md` is the **project instructions file** that Claude Code reads automatically at the start of every conversation. It defines the coding standards, conventions, and constraints that Claude must follow when working on your project.

Think of it as a persistent system prompt scoped to your codebase. It's always loaded — no manual invocation needed.

Key characteristics:

- **Auto-loaded**: Claude reads it at startup, before any user message
- **Imports via `@path`**: use `@.claude/rules/testing.md` to pull in modular rules without bloating the main file
- **Keep under 200 lines**: long files waste context; extract details into rules
- **Project-scoped**: place in the project root for repo-wide instructions; nest in subdirectories for folder-specific overrides

This setup's `CLAUDE.md` contains project specs (OS, language, tools), naming conventions, file organization, common commands, and `@import` references to all rules.

In a project with no `CLAUDE.md`, Claude Code reads `AGENTS.md` instead (configurable under "Project instructions" in `/config`). This template ships `CLAUDE.md`, so `AGENTS.md` is ignored unless you remove it.

Run `/doctor prompt-audit` (also `/checkup prompt-audit`) after customizing the template, and again after a model upgrade: it audits your `CLAUDE.md` files, skills, agents and commands for prompting patterns written for older models. Requires Claude Code v2.1.283+.

> Full documentation: [code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory)

### Rules (`.claude/rules/`)

Rules are **modular coding standards** that extend `CLAUDE.md` without inflating it. Each rule is a standalone Markdown file focused on a single topic (testing, security, API patterns, etc.), imported into `CLAUDE.md` via `@.claude/rules/<file>.md`.

Rules are loaded into Claude's context at session start alongside `CLAUDE.md`, so they act as persistent instructions — not invoked on demand like skills or agents.

Key characteristics:

- **Always in context**: rules are loaded at startup and apply to every interaction
- **Path-scoped** (optional): add `paths` in YAML frontmatter to activate a rule only for matching file patterns (e.g., `api-patterns.md` only for `src/api/**/*.py`)
- **One topic per file**: keeps each rule focused and easy to update independently
- **Referenced by agents**: agents point to rules instead of duplicating standards (e.g., "see `.claude/rules/security.md`")

> Full documentation: [code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory)

| Rule | Scope | Description |
|------|-------|-------------|
| **api-patterns** | `src/api/**/*.py` | FastAPI routers, Pydantic models, dependency injection |
| **architecture** | global | Layered architecture, modularity, dependency flow |
| **compaction** | global | What to preserve during context compaction |
| **documentation** | global | README, docstrings, type annotations, changelog |
| **exception-handling** | global | Custom exception hierarchy, catch-at-boundary pattern |
| **git-workflow** | global | Conventional Commits, branch naming, PR conventions |
| **project-structure** | global | src layout, module conventions, pydantic-settings config |
| **python-idioms** | global | Data structure selection, generators, match/case, explicit kwargs, unpacking |
| **security** | global | Secrets management, input validation, injection prevention |
| **testing** | global | pytest structure, coverage targets, fixtures, markers |

### Hooks (`.claude/hooks/`)

Hooks are **deterministic guardrails** that run automatically before or after Claude uses a tool. Unlike rules (which are advisory — Claude _should_ follow them), hooks are enforced by the system — Claude _cannot_ bypass them.

Each hook is a shell script triggered by a specific event. `PreToolUse` hooks can block an action before it happens; `PostToolUse` hooks run after a tool completes (e.g., to auto-format code). Hook configuration lives in `.claude/settings.json`.

Key characteristics:

- **Deterministic**: hooks always execute — they don't depend on Claude's interpretation
- **Blocking**: `PreToolUse` hooks return a `hookSpecificOutput` object whose `permissionDecision` is one of `deny` (block), `allow` (auto-approve), `ask` (escalate to the user), or `defer` (fall back to the normal permission flow); they can also rewrite the tool call via `updatedInput`. Example: `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`
- **Composable**: multiple hooks can run on the same event (e.g., enforce-uv + protect-main both run on Bash and PowerShell)
- **Conditional**: an `if` field (permission-rule syntax, e.g. `Bash(git *)` or `PowerShell(git *)`) scopes a hook to matching commands so it doesn't spawn a process on every tool call — `enforce-uv` and `protect-main` use this to skip non-Python/non-git commands. A rule matches a single tool, so each guarded program is listed once per shell
- **Both shells**: on Windows, Claude Code runs commands through the PowerShell tool as well as Bash, so the two `PreToolUse` guards are wired to both. The hook scripts themselves are bash in either case — Claude Code runs them with Git Bash on Windows
- **Dependency**: requires `jq` for JSON parsing of hook input
- **Located from the project root**: Claude Code runs a hook in Claude's current directory, which follows every `cd`, so each command names its script as `"$CLAUDE_PROJECT_DIR/.claude/hooks/…"`. A relative path stops resolving after `cd tests`, and a hook that can't start is a non-blocking error: the action it should have checked goes ahead
- **Fail closed**: the two `PreToolUse` guards set `"onFailure": "block"` (Claude Code v2.1.295+), so a guard that can't start, times out, exits unexpectedly or prints invalid JSON blocks the command instead of letting it through. With `jq` missing, every guarded `git`/`python`/`pip` command is blocked with the error until it is installed. The other hooks keep the default: a failed `guard-secrets` would otherwise block every prompt, and `onFailure` has no effect on `Stop`
- **Rewrites keep the call intact**: `updatedInput` replaces the whole tool input, so `enforce-uv` carries the original `timeout`, `run_in_background` and `description` over and changes only `command`
- **Code vs. text**: a hook receives the whole command string, which mixes code with data. The two `PreToolUse` hooks strip heredoc bodies (Bash) and here-string bodies (`@'…'@`, PowerShell) via `hooks/lib/command-text.sh` before matching, so a `gh pr create` whose description quotes `pip install` or `rm -rf /` isn't mistaken for running them
- **Guardrails, not a boundary**: the guards read the command text and do not parse shell quoting, so they catch the commands Claude writes by mistake, not a command built to slip past them (`eval`, a script file, an alias). They err on the side of denying: a quoted `git push --force` in a one-line `-m` message is denied too, and a rewrite to `uv run` is only offered for a one-line command with no `;`, `&` or `|` outside quoted strings and redirects like `2>&1`, and no `$(…)`, backticks or `<(…)` anywhere, since its `allow` also skips the permission prompt for everything chained after or embedded in it. For enforcement that doesn't depend on the command text, see the [Bash sandbox](#bash-sandbox-opt-in-not-enabled-here)

This setup hooks into `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, and `Stop`, all with `command` handlers. Claude Code exposes more than thirty events, and four other handler types: `http` (POST to an endpoint), `mcp_tool` (call a tool on a configured MCP server), `prompt` (a single-turn model evaluation) and `agent` (a subagent that can use tools, experimental). Among the events most useful to extend this setup:

- `PostToolBatch` — after a whole batch of parallel tool calls resolves (run linting once per batch instead of once per file)
- `PostToolUseFailure` — after a tool call fails, for reacting to errors rather than successes
- `SubagentStart` / `SubagentStop` — around each subagent's lifecycle
- `InstructionsLoaded` — when a `CLAUDE.md` or `.claude/rules/*.md` file is loaded into context
- `PermissionRequest` / `PermissionDenied` — when a call needs a permission decision, or auto mode denies it
- `PreModelSwitch` / `PostModelSwitch` — block, confirm or annotate a model switch, for example to warn before moving a long session to a model whose cache is cold
- `PreSkillShellCommand` (v2.1.332+) — refuse a skill's or command's inline shell commands as it loads; the `PreToolUse` guards here don't see those, since they don't go through the Bash or PowerShell tool
- `Interrupt` (v2.1.335+) — when a turn is interrupted, saying whether a person, another session or the system stopped it
- `SessionEnd`, `PreCompact` / `PostCompact`, `Notification`, `ConfigChange`, `FileChanged`

See the docs for the full list.

> Full documentation: [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks)

| Hook | Event | Description |
|------|-------|-------------|
| **session-start** | `SessionStart` | Checks the uv environment (`.venv`, `uv.lock` freshness) and injects the status into the session context |
| **guard-secrets** | `UserPromptSubmit` | Blocks a prompt that looks like it contains a hardcoded secret (API keys, tokens, private keys). It checks the prompt text only: images and documents attached to the prompt (passed to hooks as `attachments` since v2.1.348) are not scanned |
| **enforce-uv** | `PreToolUse` (Bash, PowerShell) | Auto-rewrites simple bare `python`/`pytest`/`ruff`/`mypy`/`bandit` calls to `uv run`, and Windows' `py` launcher to `uv run python`; blocks `pip`, `py -m pip`, `py -3.12`-style version selectors (pointing at `uv run --python`) and ambiguous cases with `uv add`/`uv sync` guidance |
| **protect-main** | `PreToolUse` (Bash, PowerShell) | Blocks force pushes (`--force`, `-f`, `+refspec`), any push that writes to main/master (`origin main`, `HEAD:main`, `:main`, `--all`, or a bare `git push` while main is checked out), `git reset --hard`, and recursive deletes of a root, home or working directory (`rm -r -f /`, `rm -rf ~/*`, `Remove-Item -Recurse -Force C:\`) |
| **auto-lint** | `PostToolUse` (Edit\|Write) | Runs `ruff check --fix` and `ruff format` on Python files inside the project after every edit, from the project root; files elsewhere (scratch files, other repositories) are left alone |
| **verify** | `Stop` | Runs `ruff check` + `pytest` when Claude finishes; on failure, blocks the stop and feeds the errors back so Claude keeps fixing |

### Permissions (`.claude/settings.json`)

Pre-configured permission rules in `.claude/settings.json` control what Claude can and cannot access.

**Allowed commands** — auto-approved without prompting:

| Pattern | Description |
|---------|-------------|
| `uv sync *`, `uv add *`, `uv remove *` | Dependency management |
| `uv run pytest *`, `uv run ruff *`, `uv run python *` | Test, lint, and run |

Since v2.1.349, Claude's own `git status`, `git diff` and `git log` ask first outside auto mode. They are not pre-allowed here, since a repository's git config can make even read-only git run programs. If the prompts get in the way in a repository you trust, allow them in `.claude/settings.local.json`: `"Bash(git status *)"`, `"Bash(git diff *)"`, `"Bash(git log *)"`. `/commit` and `/commit-push-pr` list the read-only git commands they run in their `allowed-tools`, so they work without those rules.

**Denied reads** — Claude is blocked from reading sensitive files:

| Pattern | Files protected |
|---------|-----------------|
| `.env`, `.env.{local,development,staging,production,test}`, `.envrc` | Environment variables (`.env.example` is allowed) |
| `secrets/**` | Secrets directory |
| `**/secrets.{json,yaml,yml,toml}`, `**/*.secret` | Secret config files (`secrets.example.toml` is allowed) |
| `**/credentials.json`, `**/credentials` | Service-account and AWS-style credential files |
| `**/*.token`, `**/token.json` | Token files, including OAuth's `token.json` |
| `**/.pypirc`, `**/.netrc`, `~/.pypirc`, `~/.netrc`, `~/.aws/credentials` | PyPI upload tokens, machine logins, AWS keys |
| `**/*.pem`, `**/*.key`, `**/*.p12`, `**/*.pfx`, `**/*.jks` | Certificates and private keys |
| `~/.ssh/**`, `**/id_rsa*`, `**/id_ed25519*`, `**/id_ecdsa*`, `**/id_dsa*` | SSH keys |

These rules are enforced at the system level — Claude cannot bypass them regardless of the prompt. A Read deny rule also refuses writes to the same path, so the rules name credential files by their shape rather than by a word in the name: a rule like `**/*token*` would also lock Claude out of `auth/tokens.py` or `tokenizer.py`. `tests/unit/test_permission_rules.py` checks both sides. Customize by editing the `permissions` object in `.claude/settings.json`.

> Full documentation: [code.claude.com/docs/en/settings#excluding-sensitive-files](https://code.claude.com/docs/en/settings#excluding-sensitive-files)

**Fallback model** — `.claude/settings.json` also sets `fallbackModel`, a chain of up to three models (here `["claude-sonnet-5-6", "claude-sonnet-5-5", "claude-haiku-5-5"]`) that Claude Code switches to when the primary model is overloaded or unavailable, keeping the session going. Sonnet 5.6 is the current default Sonnet (v2.1.354); Sonnet 5.5 stays in the chain because Enterprise organizations get 5.6 only once an admin turns it on. Edit or remove the array to match your plan's model access.

**Default permission mode** — `permissions.defaultMode` is set explicitly to `"default"` (prompt on first use of each tool). Since v2.1.326, terminal and VS Code sessions that set no mode start in `auto`, so this line is what keeps the template in Manual mode; remove it, or set `"auto"`, to get auto mode. Other values: `"plan"` (read-only, no modifications), `"acceptEdits"` (auto-accepts file edits), `"bypassPermissions"` (skips all prompts — isolated environments only), `"dontAsk"` (auto-denies unless pre-approved), `"auto"` (auto-approves with background safety checks).

> The label and the value differ: in the `Shift+Tab` cycle this mode appears as **"Manual"**, not "default" — in the CLI, the VS Code and JetBrains extensions, and the desktop app. `"default"` is the canonical value in `settings.json`; `"manual"` is accepted as an alias on Claude Code v2.1.200+.

Three related settings are intentionally **not** set here, since they have no neutral value that preserves default behavior while being explicit — adding them would itself be a behavior change:

- `permissions.disableAutoMode: "disable"` — permanently removes `auto` from the `Shift+Tab` mode cycle; there's no value that means "keep auto mode available" other than omitting the key.
- `language: "italian"` (or any language name) — pins Claude's response language, voice dictation, and terminal tab title generation to that language; omitting it lets Claude follow the conversation's language.
- `attribution` — hides or changes the `Co-authored-by` trailer Claude Code adds to commits and the attribution line in pull request descriptions. `"attribution": false` hides both, but Claude Code versions older than the one that introduced it skip a settings file containing it entirely — hooks and permissions included. In a file shared across a team, use the object form instead: `"attribution": {"commit": false, "pr": false}`. Omitting the key keeps the standard attribution. Replaces the deprecated `includeCoAuthoredBy`.

**Opt-in hardening, not enabled here** — two booleans under `permissions` confine Claude's file tools to the working directories (the project plus any `--add-dir` / `additionalDirectories`):

```json
{
  "permissions": {
    "blockWritesOutsideWorkingDirectories": true,
    "blockReadsOutsideWorkingDirectories": true
  }
}
```

- `blockWritesOutsideWorkingDirectories` (v2.1.314+) makes Write, Edit and NotebookEdit refuse a path outside the working directories in **every** permission mode. In the default mode that turns today's permission prompt into a refusal; the real gain is in `auto` and `bypassPermissions`, where such an edit can otherwise go through unasked.
- `blockReadsOutsideWorkingDirectories` does the same for reads. In `auto` mode, Claude Code offers to turn it on the first time Claude reads outside the working directories ([docs](https://code.claude.com/docs/en/permissions)).

They are left off because they cover Claude's file tools only — a `cp`, `mv` or `echo … >` run through Bash or PowerShell still writes anywhere, which only the [Bash sandbox](#bash-sandbox-opt-in-not-enabled-here) constrains — and because they refuse edits you may want when asked: your user settings in `~/.claude/`, a sibling repository, files Claude Code itself keeps outside the project. Turn them on per machine (`~/.claude/settings.json`) or per checkout (`.claude/settings.local.json`) if you run in `auto` or `bypassPermissions` mode, and add the directories you do want reachable to `additionalDirectories`.

For unattended runs, `permissions.denyInsteadOfPrompting: true` (v2.1.319+) denies a tool call that would otherwise wait on a permission prompt, and the turn goes on without it. It is off here because the template is meant for interactive sessions, where the prompt is the point.

> Full documentation: [code.claude.com/docs/en/settings](https://code.claude.com/docs/en/settings)

### Bash Sandbox (opt-in, not enabled here)

The permission rules above govern **Claude's tools**. The Bash sandbox is a different layer: it constrains what a shell command can touch *once it runs*, enforced by the operating system for the command and every child process it spawns. A `deny` rule stops the `Read` tool from opening `~/.ssh/id_rsa`; the sandbox stops a shell command from reading it.

In exchange for defining the boundary up front, Claude stops asking permission for each command — in auto-allow mode, anything that fits inside the sandbox just runs.

**This template does not enable it**, deliberately. The sandbox runs on macOS, Linux, and WSL2, but **not on native Windows**, and this setup is meant to work unchanged on all three. Enabling it in a checked-in `.claude/settings.json` would degrade to a startup warning for every Windows contributor. Turn it on per-machine instead: run `/sandbox` to see the panel, install status, and mode.

On macOS nothing needs installing (it uses Seatbelt). On Linux and WSL2 it needs `bubblewrap` (filesystem isolation) and `socat` (network relay). Since v2.1.346 the sandbox runs the system's `bwrap` and `socat` even when others come first on `PATH`; point `sandbox.bwrapPath` and `sandbox.socatPath` at a different build if you need one.

A starting point for a uv-based Python project — add to your **user** settings (`~/.claude/settings.json`) so it follows you across projects without affecting Windows contributors:

```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "allowedDomains": [
        "pypi.org",
        "files.pythonhosted.org",
        "github.com",
        "*.githubusercontent.com"
      ]
    },
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "deny" },
        { "path": "~/.ssh", "mode": "deny" }
      ],
      "envVars": [
        { "name": "POSTGRES_PASSWORD", "mode": "deny" }
      ]
    }
  }
}
```

The `allowedDomains` list covers `uv sync`, `uv add`, and `git` against GitHub. Any other host prompts once on first use, so the list only needs the traffic you don't want to be asked about. Sandboxed commands can write to the working directory and the session temp directory; widen that with `sandbox.filesystem.allowWrite` if a tool needs more.

Two things worth knowing before relying on it:

- **There is no built-in credential deny list.** Only the paths and variables you list under `credentials` are protected — the default read policy still allows `~/.aws` and `~/.ssh`. The block above is a starting point, not a complete one.
- **Sandbox failures can be retried outside the sandbox.** When a command fails on a sandbox restriction, Claude may retry it with `dangerouslyDisableSandbox`, which then goes through the normal permission flow. Set `"allowUnsandboxedCommands": false` to remove that escape hatch entirely.

> Full documentation: [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)

### Agents (`.claude/agents/`)

Agents are **specialized AI subagents** that run in their own context window with a custom system prompt, specific tool access, and independent permissions. When Claude encounters a task that matches an agent's description, it **automatically delegates** to that agent, which works independently and returns results.

Each agent is a Markdown file with YAML frontmatter (configuration) and a body (system prompt). Agents help preserve the main conversation context by isolating heavy tasks, and can enforce constraints like read-only access or specific tool sets.

Key characteristics:

- **Automatic delegation**: Claude uses the agent's `description` to decide when to delegate
- **Isolated context**: each agent runs in its own context window, keeping verbose output out of the main conversation
- **Configurable tools and model**: agents can restrict tool access and use a different model (e.g., Haiku for speed)
- **Nesting**: subagents can spawn their own subagents, up to 3 layers below the main conversation by default; at the limit Claude Code withholds the `Agent` tool so the subagent does the work itself. Change the limit with `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`
- **Background by default**: subagents run in the background while you keep working, and notify on completion or when they need input
- **Cost and context knobs**: an agent's frontmatter can set `effort` (`low` to `max`, depending on the model) and, since v2.1.296, `autoCompactWindow` (`100000`–`1000000` tokens, to compact that agent's context earlier); an Agent call's `effort` overrides the frontmatter (v2.1.292+), and `CLAUDE_CODE_SUBAGENT_EFFORT` is the default when neither is set. The agents here set neither, so they run at the session's defaults

> Full documentation: [code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents)

| Agent | Description | Source |
|-------|-------------|--------|
| **architect** | System design, ADRs, trade-off analysis, scalability planning | [ECC][src-ecc] (adapted) |
| **code-architect** | Implementation blueprints: file plans, data flow, build sequence | [claude-plugins-official][src-official] |
| **code-explorer** | Codebase tracing: execution paths, architecture mapping, dependency analysis | [claude-plugins-official][src-official] |
| **code-reviewer** | Code quality, Python patterns, concurrency, FastAPI/Django/Flask checks | [ECC][src-ecc] (adapted) |
| **comment-analyzer** | Code comment accuracy, completeness, and comment rot detection | [claude-plugins-official][src-official] |
| **database-reviewer** | PostgreSQL schema, query optimization, and migration review | [ECC][src-ecc] |
| **planner** | Task decomposition and implementation planning | [ECC][src-ecc] |
| **pr-test-analyzer** | Test coverage quality: behavioral gaps, critical paths, edge cases | [claude-plugins-official][src-official] |
| **refactor-cleaner** | Dead code detection, refactoring (vulture, ruff) | [ECC][src-ecc] (adapted) |
| **security-reviewer** | Security audit (bandit, pip-audit, ruff's `S` rules, OWASP Top 10 2025) | [ECC][src-ecc] (adapted) |
| **silent-failure-hunter** | Error handling audit: silent failures, catch blocks, fallback behavior | [claude-plugins-official][src-official] (adapted) |
| **tdd-guide** | Test-driven development with pytest | [ECC][src-ecc] (adapted) |
| **type-design-analyzer** | Type design quality: encapsulation, invariants, enforcement ratings | [claude-plugins-official][src-official] |

### Skills (`.claude/skills/`)

Skills **extend what Claude can do**. Each skill is a directory containing a `SKILL.md` file (with optional supporting files like templates, examples, or scripts). Claude loads skills automatically when relevant to the conversation, or you can invoke them directly with `/skill-name`.

Skills serve two purposes:

- **Reference content**: conventions, patterns, domain knowledge that Claude applies to your work (loaded inline)
- **Task content**: step-by-step workflows for specific actions like deployments or code generation

Key characteristics:

- **Auto-discovery**: Claude reads skill descriptions and loads them when relevant
- **Invocation control**: `disable-model-invocation: true` makes a skill user-only; `user-invocable: false` makes it Claude-only
- **Arguments**: skills accept `$ARGUMENTS` from the user (e.g., `/fix-issue 123`)
- **Subagent execution**: skills with `context: fork` run in an isolated subagent
- **Supporting files**: a skill directory can include templates, examples, and scripts alongside `SKILL.md`
- **Built-in names win**: a project skill named like a skill bundled with Claude Code (`/claude-api`, for example) is not loaded, and a startup notice asks you to rename it
- **Unattended runs**: `/loop` and scheduled tasks ask before running a skill that declares `allowed-tools` or hooks (v2.1.325+); add `Skill(<name>)` to `permissions.allow` to let it run without a prompt

> Full documentation: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills)

None of the skills below were written for this template: each one is **vendored** from [anthropics/skills](https://github.com/anthropics/skills), [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) or [ECC](https://github.com/affaan-m/ECC), as the Source column shows — see [Credits](#credits). They are copies, so they don't update themselves — re-sync them from upstream periodically.

`claude-api` is not vendored: Claude Code ships it as a built-in skill (`/claude-api`) that updates with Claude Code, and it does not load a project skill of the same name.

Upstream's other skills (`academy-guide`, `discernment-nudge`, `algorithmic-art`, `canvas-design`, `brand-guidelines`, `internal-comms`, `slack-gif-creator`, `theme-factory`, `web-artifacts-builder`) are deliberately not vendored: they fall outside Python development, and every installed skill's description costs context in every session.

Every skill here is loaded whether a project uses it or not. Run `/skill-doctor` after a few sessions to see which skills go unused and what each costs in context, then delete the directories your project doesn't need — the Django and Office-document skills are the usual candidates in a FastAPI project.

| Skill | Description | Source |
|-------|-------------|--------|
| **api-design** | REST API design: resource naming, status codes, pagination, versioning | [ECC][src-ecc] |
| **claude-automation-recommender** | Analyze codebases and recommend Claude Code automations (hooks, skills, MCP servers) | [claude-plugins-official][src-official] |
| **claude-md-improver** | Audit and improve CLAUDE.md files: quality scoring, targeted updates | [claude-plugins-official][src-official] (adapted) |
| **database-migrations** | Safe zero-downtime migrations, reversible patterns (SQLAlchemy, Django, golang-migrate) | [ECC][src-ecc] |
| **deployment-patterns** | CI/CD pipelines, rolling/blue-green deployments, health checks, production readiness | [ECC][src-ecc] (adapted) |
| **django-patterns** | Django architecture, DRF, ORM best practices, caching, signals, middleware | [ECC][src-ecc] |
| **django-security** | Django security: authentication, CSRF/XSS prevention, secure configuration | [ECC][src-ecc] |
| **django-tdd** | TDD with pytest-django, factory_boy, model/view/serializer testing | [ECC][src-ecc] |
| **django-verification** | Django pre-deployment verification: migrations, tests, security scans | [ECC][src-ecc] (adapted) |
| **doc-coauthoring** | Structured documentation co-authoring workflow | [anthropics/skills][src-skills] |
| **docker-patterns** | Docker/Compose: multi-container orchestration, networking, security hardening | [ECC][src-ecc] |
| **fastapi-patterns** | FastAPI on this template's rules: routes → services → repositories, injected settings, domain errors mapped once, OAuth2 with PyJWT and pwdlib, httpx tests; ships a runnable `example/` | [ECC][src-ecc] (adapted) |
| **docx** | Word document and `.dotx` template creation and manipulation | [anthropics/skills][src-skills] |
| **frontend-design** | Visual design direction for new or reshaped UI: aesthetics, typography, avoiding templated defaults | [anthropics/skills][src-skills] |
| **mcp-builder** | Guide for creating MCP servers (Python FastMCP, TypeScript SDK v1 and v2) | [anthropics/skills][src-skills] |
| **pdf** | PDF reading, merging, splitting, OCR | [anthropics/skills][src-skills] |
| **playground** | Interactive HTML playgrounds: visual controls, live preview, prompt output | [claude-plugins-official][src-official] |
| **postgres-patterns** | PostgreSQL query optimization, schema design, indexing, RLS, connection pooling | [ECC][src-ecc] |
| **pptx** | PowerPoint presentation and `.potx` template creation | [anthropics/skills][src-skills] |
| **skill-creator** | Create and optimize skills, run evals, benchmark triggering accuracy | [anthropics/skills][src-skills] |
| **webapp-testing** | Web app testing with Playwright | [anthropics/skills][src-skills] |
| **xlsx** | Spreadsheet creation and manipulation | [anthropics/skills][src-skills] |

### Commands (`.claude/commands/`)

Commands are **the legacy format for skills**. A file at `.claude/commands/review.md` and a skill at `.claude/skills/review/SKILL.md` both create `/review` and work identically. Existing command files continue to work and support the same frontmatter as skills.

Skills are the recommended format because they support additional features (supporting files directory, auto-discovery by Claude). Commands are kept for simplicity when a single `.md` file is sufficient.

> Full documentation: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills)

| Command | Description | Source |
|---------|-------------|--------|
| `/build-fix` | Incremental build/type error fixing with guardrails | [ECC][src-ecc] |
| `/clean-gone` | Clean up stale local branches marked as [gone] and their worktrees | [claude-plugins-official][src-official] |
| `/commit` | Stage and create a git commit with contextual message | [claude-plugins-official][src-official] |
| `/commit-push-pr` | One-command workflow: branch → commit → push → PR creation | [claude-plugins-official][src-official] |
| `/feature-dev` | Guided 7-phase feature development with codebase exploration and architecture design | [claude-plugins-official][src-official] |
| `/notebook-review` | Review Jupyter notebooks | this template |
| `/orchestrate` | Multi-agent workflow: planner → tdd-guide → code-reviewer → security-reviewer | [ECC][src-ecc] (adapted) |
| `/review-pr` | Interactive PR review with formal GitHub decision (approve/request changes/comment) | [claude-plugins-official][src-official] (adapted) |
| `/revise-claude-md` | Capture session learnings and update CLAUDE.md | [claude-plugins-official][src-official] |
| `/test-coverage` | Analyze coverage gaps, generate missing tests for 80%+ target | [ECC][src-ecc] |

### MCP Servers (`.mcp.json`)

MCP (Model Context Protocol) servers **extend Claude Code with external tool integrations**. They run as local processes that Claude communicates with via stdio, providing access to databases, browsers, APIs, and other services.

The `.mcp.json` file in the project root defines which servers are available. Each server declaration specifies a command to launch and its arguments. Environment variables are expanded at runtime using `${VAR:-default}` syntax.

> Full documentation: [code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)

| Server | Description | Recommended |
|--------|-------------|-------------|
| **context7** | Up-to-date library documentation lookup | Always |
| **playwright** | Browser automation, testing, and web scraping | If testing web apps or scraping |
| **postgres** | PostgreSQL database interaction | If using PostgreSQL |
| **docker** | Docker container management | If using Docker |

> **context7** is recommended for all projects — it gives Claude access to current library docs, reducing hallucinated APIs and outdated patterns. The other servers are situational: keep or remove them from `.mcp.json` based on your project's stack.

### Recommended Plugins (not installed)

Plugins bundle skills, agents, hooks, MCP and LSP servers behind one install. Two from Anthropic's `claude-plugins-official` marketplace, which Claude Code ships with, fit a Python project. Neither is enabled in `settings.json`: one needs a tool on your machine, the other spends model calls on every turn, so each is a per-developer choice.

| Plugin | What it adds | Install | Cost and requirements |
|--------|--------------|---------|-----------------------|
| **pyright-lsp** | Pyright as a language server: Claude sees type errors and can go to definitions and references in `.py`/`.pyi` files, instead of grepping | `uv tool install pyright`, then `/plugin install pyright-lsp@claude-plugins-official` | Needs `pyright-langserver` on `PATH` (the PyPI package provides it, and downloads Node.js on first run if none is installed) |
| **security-guidance** | Pattern warnings on edits (`yaml.load`, `pickle.load`, hardcoded secrets…), an LLM review of the diff when Claude finishes a turn, and an agentic review on `git commit` | `/plugin install security-guidance@claude-plugins-official` | The diff review runs on the newest Opus at the end of **every** turn and the commit review on every commit, billed to your account; pin a cheaper model with `SECURITY_REVIEW_MODEL`, or keep only the free pattern warnings with `ENABLE_CODE_SECURITY_REVIEW=0`. Overlaps the on-demand `security-reviewer` agent |

An enabled plugin is part of every session: its skills' and agents' descriptions sit in Claude's context on every turn, and its hooks fire at their events. `/plugin` shows a **Context cost** estimate for official-marketplace plugins before you install. To make one part of the team setup instead, install it at **project scope**, which enables it for everyone through the committed `.claude/settings.json`; each collaborator still installs it on their own machine.

> Full documentation: [code.claude.com/docs/en/plugins](https://code.claude.com/docs/en/plugins)

### Status Line (`.claude/statusline.py`)

A persistent status bar at the bottom of Claude Code that displays session info at a glance. It's **pre-configured** in `.claude/settings.json` and works automatically — no setup needed.

The status line shows three rows:

| Row | Content |
|-----|---------|
| **1** | Model name, current directory, git branch with staged/modified counts (color-coded) |
| **2** | Context window progress bar (green/yellow/red), context % (measured against the auto-compact window, as `/context` does, since Claude Code v2.1.336 — 100% means compaction is due, not that the model's window is full), session cost, elapsed time, prompt-cache hit ratio (green while the cache is warm, yellow once it has gone cold; hidden until first API response, requires Claude Code v2.1.251+) |
| **3** | Rate limit usage bars for 5-hour and 7-day windows (Pro/Max only, hidden until first API response) |

The script is written in Python and works cross-platform: Windows, macOS, and Linux. Git operations are cached for 5 seconds to avoid lag on large repositories.

It is launched with `uv run --no-project python`, not `python3`: on Windows, python.org's installer provides no `python3.exe`, so the name falls through to the Microsoft Store stub and the status line stays blank. `--no-project` skips the project sync `uv run` would otherwise do on every refresh; the script uses only the standard library.

> Full documentation: [code.claude.com/docs/en/statusline](https://code.claude.com/docs/en/statusline)

## Continuous Integration

`.github/workflows/ci.yml` runs on every pull request and on pushes to `main`. It lints and runs the hook tests, so the guardrails this template ships are known to work before anyone copies the `.claude/` folder.

| Check | Catches |
|-------|---------|
| `ruff check` / `ruff format --check` | Lint (rule sets `E`, `F`, `W`, `I`, `UP`, `B`, `SIM`) and formatting on `.claude/statusline.py` and `tests/` (`src/**/*.py` is in scope for projects built from this template) |
| `shellcheck --severity=warning` | Shell quoting and syntax bugs in the hook scripts |
| `pytest` | Hooks reaching the **wrong decision** — see below |

Run the same checks locally with:

```bash
uv run ruff check . && uv run ruff format --check . && uv run pytest
```

### Hook tests (`tests/`)

The hooks are the only enforced guardrails in this setup, and the faults that matter in them are **logic** errors rather than shell errors: a script can be syntactically clean, correctly wired, and still reach the wrong decision — or stop firing altogether. shellcheck sees none of that.

So each test runs the real script in a subprocess with a crafted payload and asserts on the decision it emits. Nothing is mocked, because "the hook stopped firing" is precisely the regression worth catching, and a mock cannot fail that way.

| File | Asserts |
|------|---------|
| `test_protect_main_hook.py` | Force pushes, pushes to main in every refspec form, `reset --hard` and broad `rm -rf` / `Remove-Item -Recurse` are denied — while `--force-with-lease`, `main-fix`, `git rm -r --cached .` and `rm -rf ~/tmp-dir` still pass; a bare `git push` is resolved against the branch checked out in a scratch repository |
| `test_enforce_uv_hook.py` | Bare `python`/`pytest`/`ruff` are rewritten to `uv run ...`; `pip` and compound commands are denied, including a bare tool chained after uv (`uv sync && pytest`); tool names as uv's own arguments (`uv add --dev pytest`) are left alone |
| `test_guard_secrets_hook.py` | Credential-shaped prompts are blocked, prose *about* credentials is not |
| `test_session_start_hook.py` | Missing `.venv` or a stale `uv.lock` is reported; a healthy project stays silent |
| `test_verify_hook.py` | The `stop_hook_active` loop guard and the non-Python-project exit |
| `test_auto_lint_hook.py` | Non-Python files, deleted files and payloads without a path are ignored; a misformatted file outside the project is left untouched, one inside it is formatted even when the hook runs from another directory |
| `test_heredoc_false_positives.py` | Tooling quoted inside a heredoc body is text, not an invocation — while code around the heredoc is still caught |
| `test_permission_rules.py` | The Read deny rules cover credential files (`.env`, `secrets.toml`, `token.json`, `.pypirc`, keys) and leave source and docs readable (`auth/tokens.py`, `secret_manager.py`, `token-counting.md`) |
| `test_hook_wiring.py` | Every hook command in `settings.json` resolves its script from `$CLAUDE_PROJECT_DIR`, and the guards fail closed; the configured commands, run from a subdirectory, still deny and rewrite; `session-start` and `verify` act on the project root, not the current directory |
| `test_powershell_hooks.py` | Every guard wired for Bash in `settings.json` is wired for PowerShell too; PowerShell payloads get the same decisions; here-string bodies are ignored while code after the closer is caught |
| `test_statusline.py` | The status line's prompt-cache segment: green while warm, yellow once cold, hidden until a hit ratio exists; and the command in `settings.json`, run through bash, reaches an interpreter and renders |

One gap is deliberate and worth knowing:

- **`verify.sh`'s ruff/pytest execution path is not covered.** Running it from inside the suite would invoke pytest recursively, and a throwaway uv project would need a network install on every CI run. Only its guard clauses are tested.

The tests check the **hook wiring** in `settings.json` only statically: that each guarded program has an `if` condition for both shells, under a matcher for the same tool. Whether Claude Code then routes a given call through that condition is verifiable only by running Claude Code — a hook can be correct, referenced, and still never fire.

## Contributing

Contributions are welcome! If you have ideas for new agents, skills, rules, or improvements to the existing setup:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-idea`)
3. Make your changes
4. Submit a Pull Request with a clear description of what you added or changed

For bug reports or suggestions, open an [issue](https://github.com/skateddu/claude-code-python-setup/issues).

## Credits

Most agents, skills and commands in `.claude/` are not original to this template. They come from the projects below, whose authors deserve the credit for them. "Adapted" in the Source columns means the file was substantially rewritten here — typically ported to Python, `uv` and `ruff` — while the rest are copies with at most small local edits.

| Source | License | What comes from it | Last synced |
|--------|---------|--------------------|-------------|
| [anthropics/skills][src-skills] | see each skill's `LICENSE.txt` | 9 skills: `doc-coauthoring`, `docx`, `frontend-design`, `mcp-builder`, `pdf`, `pptx`, `skill-creator`, `webapp-testing`, `xlsx` | `c82f95b` (2026-12-04), checked against `719bc4d` (2026-12-22) |
| [anthropics/claude-plugins-official][src-official] | Apache-2.0 | 3 skills, 6 agents and 6 commands from the `claude-code-setup`, `claude-md-management`, `playground`, `feature-dev`, `pr-review-toolkit` and `commit-commands` plugins | skills: `8f814f4` (2026-10-15); agents and commands: checked against `c9308d8` (2026-12-18), local adaptations kept (`/commit` and `/commit-push-pr` also allow the read-only git commands they run) |
| [ECC (Everything Claude Code)][src-ecc] by Affaan Mustafa | MIT | 10 skills, 7 agents and 3 commands | skills: `b92f181` (2026-10-12), checked against `88e768f` (2026-12-23), with `database-migrations` re-synced at `4032747` (2026-11-16), `django-security` at `95e6e4e` (2026-10-14) and `fastapi-patterns` adapted from `c5378bf` (2026-10-14); agents and commands: initial import (2026-03-20), with the security fixes from `6a2f061`–`caab9a2` (2026-12-14) ported to `code-reviewer` and `security-reviewer` |

Where a component exists in both upstreams, the Anthropic copy is the one vendored — except `code-reviewer`, which shares only its name with the Anthropic agents and comes from ECC. `/notebook-review` is the only component written for this template.

[src-skills]: https://github.com/anthropics/skills
[src-official]: https://github.com/anthropics/claude-plugins-official
[src-ecc]: https://github.com/affaan-m/ECC

## References

This project builds on top of the official Claude Code documentation and tooling by Anthropic:

- [Claude Code Documentation](https://code.claude.com/docs): setup guides, CLAUDE.md reference, skills, agents, MCP configuration
- [Anthropic GitHub](https://github.com/anthropics): official repositories and examples
- [Model Context Protocol](https://modelcontextprotocol.io/): open standard for LLM-tool integrations
