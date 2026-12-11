# Credit Desk Simulator

A simulated corporate credit desk. The lender has a loan book against real global companies and
countries, takes in a stream of news (simulated or real RSS), and a LangGraph analyst decides whether
each item is **positive, negative or neutral for the lender's portfolio**, and explains why.

The point is the gap between equity and credit views: a debt-funded acquisition or a big buyback can
cheer shareholders while making lenders worse off. Simulated news carries a hidden ground-truth label,
so the analyst can be scored against a baseline.

## Status

v0 is at the spec stage. There is no code yet beyond an empty `credsim` package.

- [`docs/intent.md`](docs/intent.md): the v0 intent, covering scope, domain model, architecture,
  observability, record and replay, and evaluation.
- [`docs/claude-setup.md`](docs/claude-setup.md): the Claude Code setup in this repo
  (`CLAUDE.md`, `.claude/`, `.mcp.json`) and how to connect the Logfire MCP server.

## Planned stack

Python 3.12 with uv (environments and `uv.lock`), hatchling (build backend) and hatch (version bumps),
all configured in `pyproject.toml`. pydantic-settings is the only source of configuration: every flag,
environment variable and config value goes through one `Settings` model. `typing.Protocol` at every seam,
LangGraph for orchestration, Pydantic, structlog, Pydantic Logfire and Pydantic Evals. Tests use pytest
and pytest-bdd.

## Checks

Every pull request and every push to `main` runs Ruff (lint and format check), git-secrets (scans the
files and the full history for AWS keys, private keys and common API tokens) and zizmor (audits the
GitHub Actions workflows for risky patterns such as `pull_request_target`). See
[`.github/workflows/checks.yml`](.github/workflows/checks.yml) and the CI section of `CLAUDE.md` to run
them locally.
