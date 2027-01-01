# AGENTS.md — AI Agent Subsystem

## Overview

dockcheck uses AI coding agents (Claude Code, Codex) as pipeline step executors. Each step maps to a **skill** that provides domain-specific instructions. The orchestrator coordinates step execution, retries, and deployment decisions.

## Skill Definitions

Skills live in `.dockcheck/skills/<name>/SKILL.md`. Each SKILL.md has:

- `# <Name>` — H1 display name
- `## Purpose` — what the skill does
- `## Inputs` — what context it receives
- `## Instructions` — step-by-step instructions for the AI agent

### Built-in Skills

| Skill | Purpose |
|-------|---------|
| `analyze` | Assess blast radius, affected files, and risks from a git diff |
| `test` | Run test suite, interpret results, suggest fixes |
| `test-writer` | Generate test cases for changed code |
| `verify` | Post-deploy verification (health checks, smoke tests) |
| `deploy` | Execute deployment via provider CLI |
| `notify` | Format and send deployment notifications |

## Orchestrator Pipeline

```
┌─────────┐   ┌─────────┐   ┌──────────┐   ┌────────┐
│ analyze │──▶│  test   │──▶│  verify  │──▶│ deploy │
└─────────┘   └─────────┘   └──────────┘   └────────┘
     │              │              │
     ▼              ▼              ▼
  Findings      Findings      Findings
     │              │              │
     └──────────────┴──────────────┘
                    │
              ConfidenceScorer
                    │
              ┌─────▼─────┐
              │  Decision  │
              │  Engine    │
              └────────────┘
              deploy / notify / block
```

## Agent Dispatch

`AgentDispatcher` runs agents as subprocesses:

- **Claude**: `claude --print --output-format json --max-turns N <prompt>`
- **Codex**: `codex --quiet --approval-mode full-auto <prompt>`

Output is parsed into `AgentResult`:
```python
class AgentResult(BaseModel):
    completed: bool
    confidence: float  # 0.0–1.0
    turns_used: int
    summary: str
    findings: list[Finding]
    action_needed: Literal["none", "retry", "escalate"] | None
```

## Confidence Scoring

`ConfidenceScorer` aggregates per-step results into an overall score:

- Critical findings → score capped at 0
- Weighted average of step confidences
- Thresholds from `policy.yaml`:
  - `auto_deploy_staging` (default 0.8) → auto-deploy
  - `notify_human` (default 0.6) → requires human review
  - Below `notify_human` → blocked

## Pipeline Execution

1. Steps sorted topologically (Kahn's algorithm)
2. Steps in same `parallel_group` run concurrently via `asyncio.gather`
3. Policy engine pre-checks each step (hard stops, critical paths)
4. Failed steps retry up to `max_retries` when `action_needed == "retry"`
5. `action_needed == "escalate"` immediately blocks the pipeline
6. Final decision: deploy / notify / block based on confidence thresholds

## CLI Integration

```bash
# Standard subprocess pipeline (default)
dockcheck run

# AI-powered agent pipeline
dockcheck run --agent

# Full magic command with agent mode
dockcheck ship --agent
```

## More project notes

Moved here from CLAUDE.md so that every tool reads the same rules.

### Project Overview

Agentic CI/CD runtime for safe, automated deployment with AI coding agents. A hackathon team runs `dockcheck ship` to go from zero to fully-deployed multi-service project.

### Tech Stack

- **Python 3.10+** (pyenv lewagon env), hatchling build system
- **Pydantic v2** for all models, **Click** for CLI
- **pytest** with `asyncio_mode = "auto"`, ~700+ tests, runs in ~1.5s

### Conventions

- `from __future__ import annotations` in **every** file
- Never use `Self` from typing — use string literal `"ClassName"` instead
- Line length: 100 (ruff)
- Ruff lint: `select = ["E", "F", "I", "N", "W", "UP"]`

### Module Map

```
src/dockcheck/
├── cli.py                 # Click CLI: init, check, run, deploy, ship, validate
├── core/
│   ├── policy.py          # PolicyEngine, Verdict, EvaluationResult
│   ├── confidence.py      # ConfidenceScorer, AgentStepResult
│   └── orchestrator.py    # Pipeline executor (Kahn's DAG sort, retries, decisions)
├── agents/
│   ├── schemas.py         # AgentResult, StepConfig, PipelineConfig, PipelineResult
│   ├── dispatch.py        # AgentDispatcher (Claude CLI / Codex subprocess)
│   └── parallel.py        # Parallel dispatch helpers
├── tools/
│   ├── deploy.py          # DeployProviderFactory (CF, Vercel, Fly, etc.)
│   ├── secrets.py         # MaskedSecret wrapper
│   ├── docker.py          # Docker tool
│   ├── hardstop.py        # DiffAnalyzer
│   ├── notify.py          # Notification tool
│   └── terraform.py       # TerraformTool (destroy always blocked)
├── skills/
│   └── loader.py          # SkillLoader: discover + parse SKILL.md files
├── init/
│   ├── detect.py          # RepoDetector → RepoContext
│   ├── providers.py       # ProviderRegistry (9 providers)
│   ├── auth.py            # AuthBootstrapper (check, prompt, store)
│   ├── preflight.py       # PreflightChecker (7 checks)
│   ├── workspace.py       # WorkspaceConfig, TargetConfig, WorkspaceResolver
│   └── secret_scanner.py  # SecretScanner (env var detection in source)
├── github/
│   └── action.py          # GitHub Actions workflow YAML generation
└── templates/
    └── ...                # Scaffold templates
```

### CLI Commands

| Command | Description |
|---------|-------------|
| `dockcheck init` | Scaffold .dockcheck/ (smart detection or --template) |
| `dockcheck check` | Evaluate policy only |
| `dockcheck run` | Pipeline: lint → test → check (optionally deploy, --agent for AI) |
| `dockcheck deploy` | Thin wrapper, calls detected/specified provider |
| `dockcheck ship` | Magic: preflight → auth → init → lint → test → check → deploy |
| `dockcheck validate` | Validate policy.yaml syntax |

### Test Patterns

```python
## Mock subprocess (deploy providers)
_MOCK_SUBPROCESS_EMPTY = MagicMock(stdout="", stderr="", returncode=0)

## CLI tests use Click's CliRunner
runner = CliRunner()
result = runner.invoke(cli, ["ship", "--dry-run", "--dir", str(tmp_path)])

## Stacked patches for deploy tests
with patch("subprocess.run", return_value=mock_result):
    with patch("os.environ.get", side_effect=lambda k, d=None: env.get(k, d)):
        ...

## Async tests: asyncio_mode = "auto" (no @pytest.mark.asyncio needed in theory,
## but we still add it for clarity)
```

### Key Patterns

- `MaskedSecret`: wraps values, `str()`/`repr()` return `***`, `.reveal()` gets raw value
- `TerraformTool.destroy()` is **always** blocked
- Orchestrator uses Kahn's algorithm for DAG resolution
- `_detect_deploy_provider()` type hint uses `object` to avoid circular import
- `fnmatch` doesn't handle `**/` — custom `_matches_glob()` helper needed
- YAML `on:` key parses as boolean True — access via `parsed.get(True)` in tests
