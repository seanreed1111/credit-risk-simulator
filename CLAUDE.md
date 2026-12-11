# credsim: notes for coding agents

Credit desk simulator: a simulated lender's book of real companies and countries, a news stream
(simulated or RSS), and a LangGraph analyst that says whether each item is positive, negative or
neutral for the lender, and why. The spec is `docs/intent.md`; section numbers below (§5, §7...)
point into it. Read the relevant section before changing a component.

## Commands

```bash
uv sync                          # create the env from uv.lock (Python 3.12)
uv run ruff check . && uv run ruff format --check .
uv run pyright                   # strict mode; adapters are checked against their Protocols structurally
uv run pytest                    # unit, graph and BDD tests; no network, no API key
uv run pytest -k <name> -x       # one test, stop at first failure
uv run pytest -m bdd             # pytest-bdd behaviour specs only
uv build                         # sdist + wheel via hatchling
uvx hatch version minor          # bump the version (hatch does versions only; uv owns envs)
```

Before you say a change is done, run all four and the import checks below. All must pass.

### CI checks on every pull request and push to main

`.github/workflows/checks.yml` runs Ruff (`ruff check`, `ruff format --check`, Ruff 0.17.7, settings in
`pyproject.toml`), git-secrets (AWS patterns plus the patterns in `scripts/git-secrets-setup.sh`, over
the tracked files and the whole history) and zizmor 1.33.1 (audits `.github/workflows/`; any finding fails
the job). Check a workflow change locally with `uvx zizmor@1.33.1 .`. Keep every workflow on `pull_request`
(never `pull_request_target`), with `permissions: contents: read`, actions pinned to a commit SHA and
`persist-credentials: false` on checkout. To run the secrets scan locally, install
[git-secrets](https://github.com/awslabs/git-secrets), then:

```bash
./scripts/git-secrets-setup.sh   # once per clone: registers the patterns
git secrets --install            # optional: pre-commit hooks that block a secret before it's committed
git secrets --scan && git secrets --scan-history
```

Never commit a key, even a revoked one: history is scanned too. Add a true false positive to `.gitallowed`.

## Configuration and tooling (§12)

- **pydantic-settings is the only source of config.** Every flag, env var and config value is a field on
  `Settings` in `src/credsim/settings.py` (nested models, `CREDSIM_` prefix, `__` nesting). Precedence:
  CLI > kwargs > env > `.env` > `credsim.toml` > field defaults. Never read `os.environ`/`os.getenv` or a
  config file anywhere else (ruff `TID251` fails CI); secrets are `SecretStr`, from env or `.env` only.
- **uv** owns Python, the env, `uv.lock`, dependency groups and running things. **hatchling** is the build
  backend. **hatch** only bumps the version in `src/credsim/__about__.py`; define no hatch environments.
- **Everything lives in `pyproject.toml`**: no `setup.py`, `setup.cfg`, `requirements.txt` or `pytest.ini`.
- **Tests:** plain pytest for code; pytest-bdd `.feature` files in `features/` for rule behaviour, analyst
  policy, end-to-end replay and CLI workflows, with shared steps in `tests/steps/`. Feature files never
  call a live model.

## Architecture rules (these are the point of the project)

1. **Protocols live in `src/credsim/ports.py`. Nowhere else.** `src/credsim/domain/` holds the shared
   models (`models.py`), exposure math, the event taxonomy (`taxonomy.py`) and the rulebook (`rules/`, one
   module per family). It's pure Python with no I/O and imports nothing else from `credsim`. Adapters in
   `src/credsim/adapters/` implement the Protocols (§5).
2. **Only the composition root picks adapters.** `src/credsim/app.py`, driven by `Settings`, is the one
   place that imports from `src/credsim/adapters/`. Graph nodes, the CLI, the dashboard and the evals
   depend on `ports.py` and `domain/` only. No DI framework: constructor injection and plain functions.
3. **Every Protocol has an in-memory fake in `tests/fakes.py`, and every adapter ships with a test.**
   The whole pipeline must run in unit tests with no network and no API key. For LLMs use LangChain's
   fake chat models; for logs use `structlog.testing.capture_logs`.
4. **Nothing outside `src/credsim/agents/` imports LangGraph.** `LangGraphAnalyst`
   (`adapters/analysts/langgraph_analyst.py`) calls `agents.analyst_graph.build_analyst_graph(deps)` and
   keeps the result behind `CreditAnalyst`; it does not import `langgraph` itself. Graph nodes live in
   `agents/nodes/`, one module each; the LLM extractor (`LlmEventExtractor`) is in `agents/nodes/extract.py`. The CLI, dashboard and evals only see
   `CreditAnalyst`. (LangChain core types such as `BaseChatModel` are allowed outside `agents/`: they are
   the LLM seam, §5 "Rules of the road".)
5. **Deterministic parts stay plain Python:** portfolio and exposure math, the news generator, the rules
   engine (`RuleBook`), entity graph expansion, aggregation arithmetic, validation, the eval harness. No
   LLM calls and no LangGraph in them.
6. **Ground truth stays independent of the thing being graded** (§4.5, §9.3a).
   - Analyst code (`agents/`, `adapters/analysts/`) never reads `GroundTruth`, `LabeledNewsSource` or the
     generator's `CreditEvent`s. It sees `NewsItem` text plus book data from tools, nothing else.
   - The generator and ground-truth code never import `agents/`, an analyst, or a chat model.
   - Never change a rule, a status weight or a seed attribute to make an end-to-end eval pass. Rules are
     judged by their table-driven tests, their `features/rules/` scenarios and the hand-labelled rules set
     (`evals/datasets/rules_handlabelled_v1.yaml`). If the analyst and ground truth
     disagree, report it; don't "fix" whichever side is easier.
   - Never write or edit the expected answers in the hand-labelled rules set. Draft a scenario if asked,
     mark it unreviewed, and leave the label to a person.
7. **LLM-calling adapters take a `BaseChatModel` in their constructor** and never build one themselves.
   That is how replay swaps in `ReplayChatModel` (§11.3). The same goes for anything else that does I/O:
   inject it, so replay and tests can replace it.
8. **Simulated news stays labelled** (§4.6): `is_simulated=True`, `source="SimWire"`, `[SIMULATED]` on
   every displayed or exported headline, and no real individuals named in generated text.

Import checks (each must print nothing):

```bash
rg -l '^\s*(from|import)\s+langgraph' src/credsim | rg -v '^src/credsim/agents/'
rg -l 'credsim\.adapters|from \.+adapters' src/credsim | rg -v '^src/credsim/(app\.py|adapters/)'
rg -l 'GroundTruth|LabeledNewsSource|ground_truth' src/credsim/agents src/credsim/adapters/analysts
rg -lP '^\s*(from|import)\s+credsim\.(?!domain\b)' src/credsim/domain   # domain imports only domain
```

## Errors and logging (§10)

- Raise a `CredsimError` subclass from `src/credsim/observability/errors.py` with a stable `code`, `category`,
  `retryable`, `remediation` and `context`. Add a new code to the taxonomy rather than raising a bare
  exception.
- Log once, where the error is handled. Lower layers raise with context attached; they don't log and re-raise.
- Bind context with `structlog.contextvars` at the boundary where it becomes known (§10.2); don't pass
  `run_id` or `item_id` around by hand.
- Never log secrets or raw prompt bodies above DEBUG.
- Every ERROR line must carry `error.code`, `trace_id` and a working `replay_cmd`. If you add a failure
  path, add a test with `capture_logs` that checks those keys.

## Record, replay and evals without an API key (§9.5, §11.3)

The demo recording `runs/demo/demo-v0-seed42/` ships in the repo (`JsonlRunArchive` format; every
other run under `runs/` is git-ignored). Strict replay serves every LLM and tool call from the recording,
so it needs no `ANTHROPIC_API_KEY` and makes zero model calls:

```bash
env -u ANTHROPIC_API_KEY uv run credsim eval --dataset analyst_golden_v1 --from-run demo-v0-seed42
env -u ANTHROPIC_API_KEY uv run credsim replay <run_id> --strict
uv run credsim replay <run_id> --item <item_id> --show-diff   # text diff of a changed call input
uv run credsim diff <run_id> <replay_run_id>          # what changed, case by case
uv run credsim runs list                              # other run ids
```

Eval datasets are versioned files in `evals/datasets/` (`analyst_golden_v1.jsonl`,
`extraction_tricky_v1.yaml`, `rules_handlabelled_v1.yaml`, `chat_golden_v1.yaml`), named by file stem.
A new version is a new file, never an edit.

Unsetting the key proves the point: a strict replay that tries a live call fails instead of spending money.

- Recordings are looked up by position (`run_id`, `item_id`, node, obligor, call index), and the input
  fingerprints are compared after that.
  - `REPLAY_MISS`: no recording at that position. The graph took a different path (new or dropped call,
    different candidates).
  - `REPLAY_INPUT_CHANGED`: a recording exists but its input differs. The error names the parts that
    changed (prompt version, system prompt, messages, tool schemas, model and params); `--show-diff`
    prints the text. You changed a prompt, a schema, tool output or code upstream of an LLM call.
  - If the change is intended, bump `prompt_version` and re-record with
    `credsim eval --dataset analyst_golden_v1 --record --run-id demo-v0-seed42` (that needs a live key and
    costs money, so ask the developer first). If not, you found the regression.
- Never run `--live`, `--record`, `credsim eval` without `--from-run`, or `--paraphrase` without being
  asked: they call the paid API.
- Rule cards: `uv run credsim rules cards` regenerates `docs/rule_cards.md` from the rule registry and
  `features/rules/*.feature`. Run it after changing a rule or its scenarios; CI will fail on a stale file.
- Span-based eval checks (`HasMatchingSpan`) need the Logfire SDK configured, but not a Logfire account.
  Locally, configure it so nothing is sent (`send_to_logfire=False`); `NoopTelemetry` skips those checks.

## Traces: the Logfire MCP server

`.mcp.json` registers Logfire's remote MCP server as `logfire`. Use it when a question is about what a
run actually did: the span tree for a `trace_id` from an error line, slow nodes, token cost, how often a
node retried, or whether LangGraph spans show up at all. Typical calls:

- `query_schema_reference` first, to see the table and column names, then `query_run` with SQL, for example
  all spans of one trace ordered by start time, filtered on `trace_id = '<id>'`.
- `query_find_exceptions_in_file` to find exceptions raised from one source file.
- `project_logfire_ui_link` to hand the developer a link to the trace.

Use only the query and project tools. Don't create or change dashboards, alerts, channels or managed
variables unless the developer asks. Logfire only has data for runs that were sent to it; for replays,
tests and local runs with `send_to_logfire=False`, read `logs/credsim.jsonl` and the run archive instead.
If the server isn't connected, carry on without it.

## Skills in `.claude/skills/`

- `add-adapter`: a new implementation of a Protocol, or a new Protocol, end to end.
- `add-event-type`: a news event type in every place it must appear, plus the completeness checks.
- `debug-from-log`: from a structlog error line to the failing node, via strict replay and diff.

## Style

Python 3.12, Pydantic v2 models, `typing.Protocol` (add `@runtime_checkable` only where code uses
`isinstance`), full type hints (pyright strict), ruff for lint and format. Keep functions small and pure
where the domain allows. Config values such as status weights and thresholds live in `credsim.toml`, read through `Settings`, not code.
