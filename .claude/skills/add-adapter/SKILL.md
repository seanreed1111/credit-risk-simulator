---
name: add-adapter
description: Use when adding a new implementation of an existing credsim Protocol (a new NewsSource, PortfolioRepository, Telemetry backend, store, analyst, renderer...) or adding a brand-new Protocol to src/credsim/ports.py. Covers the Protocol, the adapter, the in-memory fake, the tests and the composition-root and config wiring, end to end.
---

# Add an adapter (or a new Protocol)

The project's design is ports and adapters (intent.md §5). An adapter is done only when all five
pieces exist: Protocol, adapter, fake, test, wiring. Don't stop after the adapter file.

## 0. Decide which case you're in

- **New implementation of an existing Protocol** (e.g. a GDELT `NewsSource`, a `JsonlRunArchive`):
  skip step 1. The fake already exists, so step 3 is usually a no-op.
- **New Protocol** (a new seam): do every step. First check §5 "Rules of the road": if a standard
  interface already covers it (`BaseChatModel` for LLMs, structlog's bound logger, the OpenTelemetry API),
  that interface *is* the seam. Don't wrap it again.

Read the Protocol in `src/credsim/ports.py` and the existing adapters for it before writing anything.

## 1. The Protocol (new seams only)

In `src/credsim/ports.py`:

```python
class ThingSource(Protocol):
    name: str
    def fetch(self, since: datetime) -> Iterable[Thing]: ...
```

- Methods take and return domain models from `src/credsim/domain/`. Add any new model there (Pydantic v2),
  not in the adapter and not in `agents/state.py`.
- Keep it minimal: only what callers need. Add `@runtime_checkable` only if some caller uses `isinstance`
  (as the eval does with `LabeledNewsSource`).
- If it extends another Protocol, subclass it: `class LabeledThingSource(ThingSource, Protocol): ...`

## 2. The adapter

Put it where intent.md §12 says that kind of adapter lives:

| Protocol | Directory |
|---|---|
| `NewsSource` | `src/credsim/adapters/news/` |
| `PortfolioRepository`, `EntityGraph` | `src/credsim/adapters/portfolio/` |
| `EntityResolver` | `src/credsim/adapters/resolution/` |
| `EventExtractor` | LLM: `src/credsim/agents/nodes/extract.py`; others (e.g. `OracleExtractor`): `src/credsim/adapters/generation/` |
| `ImpactRules` | `src/credsim/domain/rules/` (pure Python, no I/O) |
| `NewsRenderer` | `src/credsim/adapters/generation/` |
| `CreditAnalyst` | `src/credsim/adapters/analysts/` |
| `AssessmentStore`, `NewsStore` | `src/credsim/adapters/storage/` |
| `Clock` | `src/credsim/adapters/clock.py` |
| `Telemetry` | `src/credsim/observability/telemetry.py` |
| `RunRecorder`, `RunArchive` | `src/credsim/replay/` |
| `EvalRunner` | `src/credsim/evals/runner.py` |

Rules for the adapter class:

- **Don't inherit from the Protocol.** Conformance is structural; pyright strict checks it at the wiring
  point and in the test.
- **Inject everything that does I/O through the constructor:** chat models as `BaseChatModel`, clocks as
  `Clock`, paths and URLs as plain values from config. Never construct a chat model, a client or `datetime.now()`
  inside the adapter. That is what lets replay and tests substitute them.
- **Import only from `credsim.ports`, `credsim.domain` and `credsim.observability`.** Never from another
  adapter, never from `credsim.agents`, never `langgraph` (unless the adapter *is* `LangGraphAnalyst`,
  which still only calls `agents.build_analyst_graph`).
- **Errors:** raise a `CredsimError` subclass with a code from `src/credsim/observability/errors.py` (add the
  code to the §10.3 taxonomy if it's new, with `category`, `retryable` and a `remediation` that names the
  file, key or entity). Don't log and re-raise.
- **Spans:** open spans for external calls with the injected `Telemetry.span(...)`.
- **Replay:** anything nondeterministic or external must be reproducible from the run archive. LLM calls
  are covered if you take a `BaseChatModel`. Fetched external data (like RSS items) must be saved to
  `NewsStore` so a replay never refetches.
- Simulated news adapters keep `is_simulated=True`, `source="SimWire"` and the `[SIMULATED]` prefix (§4.6).

## 3. The fake

`tests/fakes.py` holds one in-memory fake per Protocol. For a new Protocol, add one:

```python
@dataclass
class FakeThingSource:
    items: list[Thing] = field(default_factory=list)
    name: str = "fake"
    def fetch(self, since: datetime) -> Iterable[Thing]:
        return [t for t in self.items if t.published_at >= since]
```

Fakes are dumb and deterministic: lists and dicts, no randomness, no I/O. For LLM-backed pieces, use
LangChain's fake chat models instead of writing a fake model.

## 4. The tests

Create `tests/adapters/test_<adapter_name>.py`:

1. **Structural conformance**, so pyright fails if the adapter drifts from the Protocol:
   ```python
   def test_conforms() -> None:
       source: ThingSource = MyThingSource(...)  # pyright checks this assignment
       assert source.name
   ```
2. **Behaviour against the Protocol's contract**, run against both the fake and the real adapter where
   that's cheap (parametrize over factories), so fake and real can't drift apart.
3. **Error paths:** the right `CredsimError` code is raised, with context. If the error reaches a log
   line, check the keys with `structlog.testing.capture_logs`.
4. **No network.** Use local fixture files under `tests/fixtures/` (a saved RSS XML, a tiny YAML seed).
   Mark anything that truly needs the network `@pytest.mark.live` and keep it out of the default run.

## 5. Wiring

1. In `src/credsim/app.py` (the composition root, the only place that imports adapters), add the adapter to
   the factory for its Protocol, keyed by a short name:
   ```python
   case "gdelt": return GdeltNewsSource(url=cfg.news.gdelt_url, clock=clock)
   ```
   An unknown name raises `CONFIG_BAD_ADAPTER`; a missing key raises `CONFIG_MISSING_KEY` naming the key and file.
2. Add its settings as fields on the right sub-model in `src/credsim/settings.py` (pydantic-settings, with
   safe defaults and a description), and put the defaults in `credsim.toml`. Secrets are `SecretStr` and
   never go in `credsim.toml`. The adapter receives only its own sub-model, never the whole `Settings`.
3. If users pick it from the CLI (`--news.source`, `--analyst.kind`), add the name to that settings field's
   `Literal` type; pydantic-settings' `CliApp` builds the flag from it. The CLI passes the name through;
   it never imports the adapter.
4. If the adapter belongs in replay mode, make sure the composition root's replay branch still injects
   `ReplayChatModel` and the replaying tool wrappers around it.

## 6. Check

```bash
uv run ruff check . && uv run ruff format --check .
uv run pyright
uv run pytest
rg -l '^\s*(from|import)\s+langgraph' src/credsim | rg -v '^src/credsim/agents/'          # must be empty
rg -l 'credsim\.adapters|from \.+adapters' src/credsim | rg -v '^src/credsim/(app\.py|adapters/)'  # must be empty
```

Then update the adapters table in intent.md §5 so the spec lists the new implementation.
