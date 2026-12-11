# Credit Desk Simulator: v0 Intent

> A simulated corporate credit department that lends to real global companies and countries, takes in a stream of news (simulated or real), and uses an LLM analyst to decide whether each item is **positive, negative or neutral for the lender's portfolio**, and why.

Status: draft intent for v0 · Owner: Sean · Last updated: 2026-12-11
Fixed decisions: Python · `typing.Protocol` at every seam · LangGraph for orchestration · real countries and Fortune Global 500 companies · structlog · Pydantic Logfire + Pydantic Evals

---

## 1. Why this project exists

**The pitch in one line:** "I built a credit risk analyst that reads the news the way a lender does, not the way a stock trader does, runs on simulated or real news through the same interfaces, and I can prove how accurate it is."

What it shows off in a portfolio:

- **Domain modelling.** A credible loan book against real names (Toyota, Shell, Petrobras, Samsung...) with facilities, exposures, ratings, and country and supply-chain links.
- **Software architecture.** Every seam is a `typing.Protocol` (ports and adapters). News, portfolio data, analyst, storage and clock all have more than one implementation, and the core never knows which one it's talking to.
- **Applied LLM engineering with LangGraph.** A typed state graph with parallel fan-out, tool use, structured output, validation loops and checkpointed traces, grounded in the bank's private book.
- **Production-grade observability.** Structured logs that tell a developer what broke and what to do, OpenTelemetry traces in Logfire, and the ability to record and deterministically replay any run end to end.
- **Evaluation discipline.** Simulated events carry a hidden ground-truth label, so the analyst gets a score, a confusion matrix, a baseline to beat, and a test of whether it reasons from the book or from what it already "knows" about famous companies.

### The core insight the project should make visible

Good news for a company is not always good news for its lenders. The interesting cases are where the two split:

| Event | Equity view | Credit (lender) view |
|---|---|---|
| Debt-funded acquisition | Often positive | **Negative**: leverage goes up |
| Large share buyback | Positive | **Negative**: cash leaves, creditors are further back |
| Asset sale to pay down debt | Mixed | **Positive**: deleveraging |
| Local currency devalues 20% | n/a | **Negative** for a borrower with hard-currency debt and local revenue, **positive** for an exporter with dollar revenue and local costs |
| A competitor goes bankrupt | Positive | Positive for the borrower, but **negative** if the competitor was also a borrower |

v0 succeeds if the system gets these right and explains itself.

---

## 2. v0 scope

**In scope**

1. A seeded loan book: real countries, ~30 real Fortune Global 500 companies across regions, simulated facilities and exposures.
2. A Protocol-based core with swappable adapters for news, portfolio data, analyst, storage and clock.
3. Two news sources behind one `NewsSource` protocol: a **simulated** generator with ground-truth labels, and a basic **real** source (RSS) with no labels.
4. A LangGraph analyst that sees only the news text plus the book (never the hidden label): it extracts typed credit events (§4.3), applies tested rules to set direction, and returns a structured assessment with rationales.
5. Agent evals with Pydantic Evals: scored on labelled sources, against a baseline and a name-masked run, including checks on the agent's tool-call trajectory.
6. Observability: structlog logging, Logfire tracing, and record / replay of every agent action.
7. A CLI to run everything, plus a simple dashboard with a chat panel to ask "why?".

**Explicit non-goals for v0**

- Live market data, real credit ratings feeds, or real financial statements pulled automatically. Company profiles are hand-curated, approximate and dated.
- Regulatory capital (Basel IRB), real PD models, or pricing.
- Multi-user, auth, or deployment beyond running locally.
- Streaming infrastructure (Kafka etc.). A loop over a clock is enough.
- Fine-tuning any model.
- Publishing generated news anywhere outside the app (see §4.6).

---

## 3. Domain model

All entities are Pydantic models, loaded from YAML seed files, persisted in SQLite.

**What's real and what's simulated.** The countries and companies are real, and their *profiles* (sector, HQ, where they operate, rough revenue and debt currency mix) are hand-curated from public sources with an `as_of` date. The *bank relationship* is entirely simulated: which companies we lend to, how much, on what terms, and our internal rating. The README says this plainly.

### 3.1 Countries

```
Country
  iso3              "BRA"
  name              "Brazil"
  region            LatAm | Europe | North America | Asia-Pacific | Middle East | Africa
  sovereign_rating  internal scale 1 (best) to 10 (default), loosely anchored to agency ratings
  currency          "BRL"
  fx_regime         floating | pegged | managed
  traits            [commodity_exporter, high_external_debt, political_risk, ...]
  aliases           ["Brasil", "Federative Republic of Brazil"]   # for entity resolution in real news
```

About 12 countries, chosen for variety, for example: United States, United Kingdom, Germany, France, Japan, China, India, South Korea, Brazil, Mexico, Saudi Arabia, Turkey, South Africa.

### 3.2 Counterparties (corporates)

```
Counterparty
  id                    "cp_vale"
  name                  "Vale S.A."
  aliases               ["Vale", "VALE3", "VALE"]       # names and tickers for resolution
  sector                mining | energy | autos | tech | consumer | pharma | industrials | ...
  domicile              iso3
  operations            [{country, revenue_share}]      # links country news to the company
  revenue_currency_mix  {USD: 0.85, BRL: 0.15}
  debt_currency_mix     {USD: 0.7, BRL: 0.3}            # drives FX sensitivity
  financials            {leverage: 1.2, interest_coverage: 14.0, as_of: "2025-12"}
  internal_rating       1..10    # the bank's view, simulated
  pd_1y                 derived from rating via a lookup table
  links                 [{counterparty, type: supplier|customer|competitor|parent|jv}]
  watchlist             bool
```

**Universe:** ~30 names from the top 200 of the Fortune Global 500, spread across regions and sectors, so country shocks and sector shocks hit different subsets. An illustrative mix, to be finalised when seeding:

- **North America:** Apple, ExxonMobil, Ford, Boeing, Pfizer, Walmart
- **Europe:** Shell, Volkswagen, Siemens, Nestlé, TotalEnergies, BMW, AB InBev
- **Asia-Pacific:** Toyota, Samsung Electronics, TSMC, Sony, Reliance Industries, Tata Motors
- **LatAm:** Petrobras, Vale, América Movil, JBS
- **Middle East / Africa:** Saudi Aramco, Koç Holding, Sasol (or a larger South African name if one qualifies)

Supply-chain and competitor links should be real where well known (TSMC → Apple, Samsung competes with Apple and supplies it) and simple elsewhere.

### 3.3 Sovereign borrowers

The bank also lends directly to some governments (e.g. Brazil, Mexico, Turkey, Saudi Arabia). A sovereign exposure is a facility whose obligor is a `Country`.

### 3.4 Facilities and exposure

```
Facility
  id, obligor (counterparty or country)
  product       one of the products in Appendix A (v0 subset still to be chosen)
  currency, committed, drawn, maturity
  seniority     senior_secured | senior_unsecured | subordinated
  lgd           loss given default, defaulted by seniority

Derived per facility:
  EAD = drawn + CCF × (committed − drawn)    # CCF by type, e.g. 0.75 for revolvers
  EL  = PD × LGD × EAD
```

Derivative trades need extra fields (notional, underlying, which side the bank is on, MTM, collateral); Appendix A.8 lists what each product family needs.

Roughly 50 to 70 facilities. Portfolio views roll up EAD and EL by obligor, country (domicile and operating), and sector.

### 3.5 Limits (light touch in v0)

Single-name, country and sector limits as plain numbers. v0 reports utilisation and flags breaches; nothing acts on them.

### 3.6 The linkage graph

Edges:

- counterparty → country (domicile, operations with revenue share)
- counterparty → counterparty (supplier, customer, competitor, parent, JV)
- counterparty → sector

News about a country, a sector, or a company we *don't* lend to can still hit the book through these edges. This is the `EntityGraph` protocol in §5 (not to be confused with the LangGraph graphs in §7).

---

## 4. News

### 4.1 One protocol, several sources

Everything downstream consumes `NewsItem`s from a `NewsSource` (§5). v0 ships:

| Source | What it is | Labelled? | Used for |
|---|---|---|---|
| `SimulatedNewsSource` | The generator below | Yes | Development, eval, demos |
| `ReplayNewsSource` | Reads a frozen JSONL file (e.g. the golden set) | Yes, if the file has labels | Reproducible eval, CI |
| `RssNewsSource` | A few public business-news RSS feeds, filtered to book entities | No | "Real mode" demo |

A `LabeledNewsSource` protocol extends `NewsSource` with `ground_truth(event_id)`. The eval harness only accepts labelled sources, so the type checker stops you scoring against unlabelled real news by accident.

### 4.2 Simulated events: structure first, text second

Simulated events are generated as **structured `CreditEvent`s first**. The structured event determines the ground truth; the text is just a rendering of it. That's what keeps evaluation honest.

```
CreditEvent      (one shared schema: the generator emits it, the extractor reads it back out; see §4.3)
  event_id, as_of
  family, type   e.g. "capital_structure" / "share_buyback"
  status         rumour | reported | announced | pending | completed | cancelled
  parties        [{entity_id, role}]    # role: acquirer, target, issuer, supplier, sovereign, ...
  attributes     typed per event type, e.g. {size_pct_mcap: 8, funding: "debt"}
  stated         which attributes the text actually states (the rest are unknown to a reader)
  noise_kind     none | irrelevant | ambiguous

NewsItem   (what the analyst sees, from any source)
  item_id, published_at, headline, body, source, url?, is_simulated

GroundTruth  (hidden from the analyst; simulated and replay sources only)
  overall        positive | negative | neutral
  impacts        [{obligor, direction, severity 1-5, link, channels}]
  tags           ["fx_mismatch", "leverage_up", ...]
```

### 4.3 Event taxonomy

Events are classified by **how they hurt or help a lender**, not by topic, because the same topic can cut either way. A buyback paid from spare cash and a buyback paid with new debt are both "buybacks"; only one is bad for creditors.

The split of work follows from that:

- **The LLM reads.** It extracts the event's family, type, status, the parties and their roles, and the typed attributes.
- **Tested rules decide.** A deterministic rulebook maps (event, obligor, our facilities) to channel effects, a direction and a severity.

That's easier to score (extraction is checked field by field) and easier to explain (every impact cites a rule code) than letting the model judge direction freely. §7 and §9 show how the graph and evals use this, and where the LLM still judges.

#### 4.3.1 Credit channels

Every event moves one or more channels. The channels follow the building blocks rating agencies use, so the scheme reads naturally to credit people (S&P's corporate criteria: country and industry risk, competitive position, cash flow and leverage, then modifiers for capital structure, financial policy, liquidity, and management and governance, plus group or government influence).

| Channel | What moves | Rating-criteria anchor | Mainly hits |
|---|---|---|---|
| `leverage` | Debt vs earnings and cash flow | Financial risk profile (debt / EBITDA, FFO / debt); financial policy | PD |
| `cash_flow` | Revenue, margins, earnings, FCF | Competitive position; profitability; cash flow | PD |
| `liquidity` | Cash, available lines, maturities, refinancing access | Liquidity modifier; capital structure (maturity profile) | PD, EAD (revolver draws) |
| `asset_quality` | Collateral and asset values, seniority, priming | Recovery analysis | LGD |
| `governance_legal` | Management, controls, fraud, litigation, regulatory action | Management and governance modifier | PD |
| `country_transfer` | Sovereign stress, FX, capital controls, sanctions, political risk | Country risk; capital structure (currency risk) | PD, and payment transfer |
| `support` | Likelihood a parent or government steps in, or steps away | Group and government-related entity criteria | PD |

Most events hit PD, but some hit LGD (collateral) or EAD (revolver draws, derivative mark-to-market), so a channel effect records which.

#### 4.3.2 Families and types

About a dozen families, each with a short list of types. The full list with attributes and rule sketches is in Appendix C.

| Family | Example types | Usual channels |
|---|---|---|
| `capital_structure` | share buyback, special dividend, dividend cut, debt issuance, equity raise, leveraged recap, refinancing | leverage, liquidity |
| `m_and_a` | acquisition, merger, divestiture, spin-off, LBO / take-private | leverage, cash_flow, support |
| `operating_performance` | earnings release, guidance change, major contract win / loss, customer loss | cash_flow |
| `operational_disruption` | plant outage, accident, cyberattack, product recall, strike, supply disruption | cash_flow, liquidity |
| `legal_governance` | litigation outcome, regulatory fine, investigation, accounting restatement, auditor resignation, management change | governance_legal, cash_flow |
| `distress_credit_event` | covenant breach or waiver, missed payment, distressed exchange, bankruptcy filing, acceleration, emergency revolver draw | liquidity, leverage, asset_quality |
| `ratings` | rating action (upgrade, downgrade, outlook, watch) | signal across channels |
| `ownership_support` | parent support or withdrawal, nationalisation, privatisation, change of control | support |
| `macro_markets` | policy rate change, FX move, inflation surprise, commodity price move, growth surprise | cash_flow, leverage, country_transfer |
| `sovereign_political` | sovereign rating action, election, unrest, capital controls, sovereign default or restructuring, IMF programme, fiscal announcement | country_transfer, support |
| `trade_regulation_disaster` | tariff, export ban, sanctions, sector regulation, natural disaster, pandemic | cash_flow, country_transfer |
| `other` | anything that doesn't fit | always goes to LLM judgement (§7) |

Events about **someone else** (a supplier's bankruptcy, a competitor's plant fire) aren't separate types. They're ordinary events on another entity, and the rules propagate them along linkage-graph edges: a supplier's distress hurts its customers' `cash_flow`; a competitor's outage can help.

#### 4.3.3 Facts that set the direction

The type alone never fixes the direction. Each type has a Pydantic attribute schema (a discriminated union on `type`), and the rules read those fields. Three examples:

| Type | Key attributes | How the rule decides |
|---|---|---|
| `acquisition` | borrower's role (acquirer / target), funding mix (cash, debt, stock), deal value vs borrower EBITDA, acquirer stronger or weaker than target | Debt-funded acquirer with deal ≥ 1× EBITDA: `leverage` negative, scaled by pro-forma leverage change. Target bought by a stronger acquirer: `support` positive. Target in an LBO: `leverage` strongly negative. Stock-funded: roughly neutral |
| `share_buyback` | size vs market cap and vs free cash flow, funding (cash / debt), leverage vs stated target | Debt-funded or above FCF: `leverage` negative. Funded from cash with leverage under target: neutral |
| `refinancing` | amount, maturity extension, coupon change, new debt secured or not | `liquidity` positive (maturity pushed out). If new debt is secured and our facility is unsecured: `asset_quality` negative for us. Same event, direction depends on our seniority |

Attributes the text doesn't state are left unknown. Rules use conservative defaults for unknowns, and if a required attribute is missing the rule returns `needs_judgement` instead of guessing.

#### 4.3.4 Status and certainty

| Status | Weight | Note |
|---|---|---|
| `rumour` | 0.25 | Unnamed sources, "considering", "exploring" |
| `reported` | 0.5 | Credible press report, not confirmed |
| `announced` | 0.8 | Official company or government statement |
| `pending` | 0.8 | Announced, awaiting approvals or votes |
| `completed` | 1.0 | Done |
| `cancelled` | reverses | A cancelled debt-funded acquisition undoes the earlier negative |

Severity is the rule's magnitude × status weight × the obligor's sensitivity (exposure size, currency mismatch, seniority), bucketed into 1 to 5. Weights are config, not code.

#### 4.3.5 Anchors credit people will recognise

- **ISDA credit events.** The `distress_credit_event` family uses the 2014 ISDA Credit Derivatives Definitions' events as its hard cases: Bankruptcy, Failure to Pay, Restructuring, Obligation Acceleration, Obligation Default, Repudiation / Moratorium (mainly sovereigns), and Governmental Intervention (added in 2014 for financials, after the SNS Bank nationalisation). Any of these is automatically severity 5 for the named obligor and triggers a cross-default check on its group.
- **Rating-agency criteria.** Channels map to S&P's corporate building blocks (above). Country events map to S&P's five sovereign assessments: institutional, economic, external, fiscal and monetary. That gives each country event a clear home: an IMF programme is external and fiscal; a central bank losing its peg is monetary and external.
- **Rating actions** are treated as signals, not causes: a downgrade confirms a channel move the bank may already have seen, so its severity is lower if a matching event was assessed in the last N days.

#### 4.3.6 Rules

- One registered rule per type, e.g. `@rule("acquisition") def acquisition(event, obligor_ctx) -> RuleOutcome`, returning a list of `ChannelEffect(channel, sign, magnitude, hits: PD | LGD | EAD, code)` or `needs_judgement(reason)`.
- `obligor_ctx` carries the counterparty profile and **our facilities** (seniority, currency, floating or fixed, derivative direction), because the same event can be good for the borrower and bad for us.
- Rule codes (`ACQ_DEBT_FUNDED_LEVERAGE_UP`, `REFI_SECURED_PRIMING`, ...) appear in every rationale and in the dashboard, so any impact traces back to a rule.
- The rulebook is versioned (`rulebook@v1`) and recorded in every run manifest. Each rule has table-driven unit tests and a short "rule card" (inputs, logic, examples). `credsim rules cards` generates `docs/rule_cards.md` from the rule registry and the matching `features/rules/*.feature` scenarios, and CI fails if the committed file is stale.
- Noise: 20 to 25% of simulated items are irrelevant (entity not in the book and not linked), plus a slice of ambiguous or rumour-grade items where the right answer is neutral or low-severity.

### 4.4 Randomisation

- Seeded RNG so a run is fully reproducible (`--seed 42`).
- Subject selection weighted towards the book but not exclusively in it.
- The generator samples a family and type, then fills its attribute schema from per-type distributions (a 25bp hike vs a 500bp emergency hike; a buyback funded from cash vs from debt), then a status.
- It deliberately pairs similar events with opposite directions (cash-funded vs debt-funded buybacks), so the eval can't be passed on keywords.
- It decides which attributes the text will state; the rest stay unknown in the ground truth's `stated` list.
- Optional clustering: a country shock raises the odds of follow-on company events there for a few ticks.

### 4.5 Ground-truth rules and rendering

- **Ground truth:** the rulebook from §4.3.6 applied to the generated `CreditEvent`, **using only book attributes**. Example for an `fx_move` of currency C by −p%: hard-currency debt + revenue in C → `country_transfer` and `leverage` negative, scaled by mismatch × p; hard-currency revenue + costs in C → `cash_flow` positive; the sovereign with hard-currency debt → negative.
- **Rendering:** template mode (default, deterministic) or LLM paraphrase mode (a cheap model rewrites into wire-story style without changing facts). The renderer must include every attribute in `stated` and none of the others; a round-trip check (render, then extract) catches drift. Text never states the impact on the lender.

### 4.6 Simulated news about real companies

Generated stories about real firms are fiction, and some event types (restatements, covenant breaches) would be damaging if mistaken for real news. Rules:

- Every simulated item has `is_simulated = true`, `source = "SimWire"`, and a `[SIMULATED]` prefix on the headline wherever it's displayed or exported.
- Generated text never names real individuals (it says "the chief executive", not a name).
- Simulated news stays inside the app and its eval reports. The README explains this, and screenshots show the label.

### 4.7 Real news (basic, v0)

- `RssNewsSource` polls a short, configurable list of public business-news RSS feeds and keeps headline, summary, link and timestamp only (no full-article scraping in v0).
- A cheap pre-filter drops items that mention no book entity or alias, before anything reaches the analyst.
- Items run through the same analyst graph. With no labels, the dashboard shows them as unscored; spot-labelling a sample by hand is a v1 idea.

---

## 5. Component seams (Protocols)

The core is written against protocols in `src/credsim/ports.py`, using the shared models in `src/credsim/domain/`. Adapters in `src/credsim/adapters/` implement the protocols. Wiring happens in one composition root (`src/credsim/app.py`), which reads a single typed `Settings` object (§12.1) and nothing else. No DI framework: constructor injection and plain functions.

```python
from __future__ import annotations

from collections.abc import Iterable, Iterator
from contextlib import AbstractContextManager
from datetime import datetime
from typing import Protocol, runtime_checkable

from langchain_core.callbacks import BaseCallbackHandler
from opentelemetry.trace import Span
from structlog.typing import Processor

from credsim.domain.models import (
    Assessment, Counterparty, Country, EdgeType, EntityMention, Facility, GraphEdge,
    GroundTruth, NewsItem, Obligor, ResolvedEntity, RollupFilter, RollupKey, RollupRow,
)
from credsim.domain.taxonomy import CreditEvent
from credsim.domain.rules import ObligorContext, RuleOutcome
from credsim.replay.models import CallKey, RecordedCall, RunManifest, RunSummary
from credsim.evals.models import EvalResult

class Clock(Protocol):
    def now(self) -> datetime: ...

class NewsSource(Protocol):
    name: str
    def fetch(self, since: datetime, limit: int | None = None) -> Iterable[NewsItem]: ...

@runtime_checkable
class LabeledNewsSource(NewsSource, Protocol):
    def ground_truth(self, item_id: str) -> GroundTruth | None: ...

class PortfolioRepository(Protocol):
    def counterparty(self, id: str) -> Counterparty | None: ...
    def country(self, iso3: str) -> Country | None: ...
    def facilities(self, obligor_id: str) -> list[Facility]: ...
    def obligors(self) -> list[Obligor]: ...
    def exposure_rollup(self, by: RollupKey, filter: RollupFilter | None = None) -> list[RollupRow]: ...

class EntityGraph(Protocol):
    def neighbours(self, entity_id: str, edge_types: set[EdgeType] | None = None,
                   max_hops: int = 1) -> list[GraphEdge]: ...

class EntityResolver(Protocol):
    def resolve(self, mentions: list[EntityMention]) -> list[ResolvedEntity]: ...

class EventExtractor(Protocol):      # text -> typed events (one item can carry several)
    def extract(self, item: NewsItem) -> list[CreditEvent]: ...

class ImpactRules(Protocol):         # the rulebook (§4.3.6): used for ground truth AND by the analyst
    version: str
    def apply(self, event: CreditEvent, obligor: ObligorContext) -> RuleOutcome: ...

class NewsRenderer(Protocol):        # typed event -> text
    def render(self, event: CreditEvent) -> NewsItem: ...

class CreditAnalyst(Protocol):
    def assess(self, item: NewsItem) -> Assessment: ...

class AssessmentStore(Protocol):
    def save(self, a: Assessment) -> None: ...
    def get(self, item_id: str) -> Assessment | None: ...
    def list(self, since: datetime | None = None) -> list[Assessment]: ...

class NewsStore(Protocol):
    def save(self, item: NewsItem, truth: GroundTruth | None = None) -> None: ...
    def get(self, item_id: str) -> NewsItem | None: ...

# Observability, evals and replay (§10, §11, §9)
class Telemetry(Protocol):                     # the tracing seam (§11.1)
    name: str                                  # "logfire" | "langfuse" | "otlp" | "noop"
    def configure(self, service: str, run: RunManifest) -> None: ...
    def span(self, name: str, **attrs: object) -> AbstractContextManager[Span]: ...
    def langchain_callbacks(self) -> list[BaseCallbackHandler]: ...   # [] unless the backend needs its own LangChain hook
    def structlog_processors(self) -> list[Processor]: ...            # e.g. Logfire's StructlogProcessor; [] otherwise
    def flush(self) -> None: ...

class RunRecorder(Protocol):
    def start_run(self, manifest: RunManifest) -> None: ...
    def record(self, call: RecordedCall) -> None: ...
    def finish_run(self, run_id: str, summary: RunSummary) -> None: ...

class RunArchive(Protocol):
    def manifest(self, run_id: str) -> RunManifest: ...
    def calls(self, run_id: str, item_id: str | None = None) -> Iterator[RecordedCall]: ...
    def lookup(self, key: CallKey) -> RecordedCall | None: ...

class EvalRunner(Protocol):
    def run(self, analyst: CreditAnalyst, cases: LabeledNewsSource, *, name: str) -> EvalResult: ...
```

**Adapters in v0**

| Protocol | Implementations |
|---|---|
| `Clock` | `SimClock` (ticks on command), `WallClock` |
| `NewsSource` | `SimulatedNewsSource`, `ReplayNewsSource`, `RssNewsSource` |
| `PortfolioRepository` | `YamlPortfolio` (reads seed files), `SqlitePortfolio` |
| `EntityGraph` | `InMemoryEntityGraph` (built from the repository; networkx or plain dicts) |
| `EntityResolver` | `AliasResolver` (exact + fuzzy over names, aliases, tickers), optional LLM tiebreak |
| `EventExtractor` | `LlmEventExtractor` in `agents/nodes/extract.py` (structured output against the taxonomy schemas; the `extract` node wraps it), `OracleExtractor` in `adapters/generation/oracle.py` (returns the generator's own event, for testing rules and graph without the LLM) |
| `ImpactRules` | `RuleBook` in `domain/rules/` (pure Python, no I/O, so it lives with the domain, not in `adapters/`) |
| `NewsRenderer` | `TemplateRenderer`, `LlmParaphraseRenderer` |
| `CreditAnalyst` | `LangGraphAnalyst` in `adapters/analysts/langgraph_analyst.py`, a thin wrapper that calls `agents.analyst_graph.build_analyst_graph(deps)` and holds no LangGraph code itself, in `rules_first` mode (default) or `llm_judgement` mode, `BaselineSentimentAnalyst`, `MaskedNamesAnalyst` (wraps another analyst, see §9.4) |
| `AssessmentStore`, `NewsStore` | `SqliteStore`, `InMemoryStore` (tests) |
| `Telemetry` | `LogfireTelemetry` (default), `LangfuseTelemetry`, `OtlpTelemetry` (any OTLP backend), `CompositeTelemetry` (several at once), `NoopTelemetry` (tests) |
| `RunRecorder`, `RunArchive` | `SqliteRunArchive` (default), `JsonlRunArchive` (portable, easy to diff), `NullRecorder` |
| `EvalRunner` | `PydanticEvalsRunner` |

**Rules of the road**

- `domain/` imports nothing else from `credsim`. `agents/` (graphs and nodes) imports from `ports.py` and `domain/` only, never from `adapters/`. `agents/` is the only package that imports LangGraph.
- Where a standard interface already exists, it *is* the seam, and we don't wrap it again: LangChain's `BaseChatModel` for LLMs (it has fake models for tests), structlog's bound logger for logging (tests use `structlog.testing.capture_logs`), and the OpenTelemetry API for spans created inside libraries. `Telemetry` only covers what our own code configures and opens.
- Run pyright or mypy in strict mode in CI so adapters are checked against their protocols structurally.
- Every protocol gets an in-memory fake, so the whole pipeline runs in unit tests without a network or an API key.

---

## 6. The analyst's perspective

The analyst always answers from the **lender's** point of view: does this change the probability or size of loss on our book?

Because the companies are real, the model brings its own priors ("Boeing has quality problems", "Aramco is rock solid"). The system prompt states that:

- the simulation date is the `Clock`'s date, and items marked simulated are hypothetical events in that world;
- the bank's book (exposures, internal ratings, currency mix, financials) is the source of truth, even where it differs from what the model believes about the real company;
- every number in a rationale must come from a tool result.

§9.4 measures whether it actually does this.

---

## 7. The LangGraph graphs

LangGraph orchestrates everything LLM-shaped: the per-item **analyst graph** and the **chat graph**. The deterministic parts (portfolio, generator, rules engine, eval) stay plain Python behind their protocols, which keeps the ground truth independent of the thing being graded.

Graph builders take protocol instances, not concrete classes:

```python
@dataclass(frozen=True)
class AnalystDeps:
    portfolio: PortfolioRepository
    graph: EntityGraph
    resolver: EntityResolver
    store: AssessmentStore
    llm: BaseChatModel
    fast_llm: BaseChatModel
    clock: Clock

def build_analyst_graph(deps: AnalystDeps) -> CompiledStateGraph: ...
```

`LangGraphAnalyst` wraps the compiled graph and implements `CreditAnalyst`, so the CLI, dashboard and eval never import LangGraph directly.

### 7.1 Typed state

```python
class Candidate(BaseModel):
    obligor_id: str
    event_id: str
    link: Link                    # how the event reaches us: direct | country | sector | supply_chain | competitor | parent | sovereign
    path: list[str]               # e.g. ["BRA", "operates_in", "cp_vale"]

class ChannelEffect(BaseModel):
    channel: Channel              # leverage | cash_flow | liquidity | asset_quality | governance_legal | country_transfer | support
    sign: Literal[1, -1]
    magnitude: float              # 0-1, before status weight and exposure sensitivity
    hits: Literal["PD", "LGD", "EAD"]
    code: str                     # rule code, e.g. "ACQ_DEBT_FUNDED_LEVERAGE_UP"

class ObligorImpact(BaseModel):
    obligor_id: str
    direction: Literal["positive", "negative", "neutral"]
    severity: int                 # 1-5
    link: Link
    channels: list[ChannelEffect]
    decided_by: Literal["rules", "llm_judgement"]
    facility_ids: list[str]
    ead_affected: float
    rationale: str

class AnalystState(BaseModel):
    news: NewsItem
    events: list[CreditEvent] = []                               # from extract
    mentions: list[EntityMention] = []
    resolved: list[ResolvedEntity] = []
    candidates: list[Candidate] = []
    impacts: Annotated[list[ObligorImpact], operator.add] = []   # reducer: fan-in from parallel branches
    assessment: Assessment | None = None
    validation_errors: list[str] = []
    attempts: int = 0
```

### 7.2 The analyst graph

```
  START ─► extract ─► resolve ─► expand ──(no candidates)──────────────┐
                                    │                                   │
                       Send() one branch per candidate                  │
                     ┌──────────┬───┴──────┬──────────┐                 │
                     ▼          ▼          ▼          ▼                 │
                apply_rules apply_rules apply_rules  ...                │
                     │ (needs_judgement?)                               │
                     ▼          ▼          ▼          ▼                 │
                  assess     assess     assess  ...  assess             │
                     └──────────┴────┬─────┴──────────┘                 │
                                     ▼  impacts merged by reducer       │
                                 aggregate ◄────────────────────────────┘
                                     ▼
                                 validate ──(errors, attempts < 2)──► retry
                                     │
                                     ├──(severity ≥ 4, review on)──► human_review (interrupt)
                                     ▼
                                  persist ─► END
```

- **extract** (structured output against the taxonomy's discriminated union): a list of `CreditEvent`s with family, type, status, parties and roles, and the attributes the text states. Unknown attributes stay null; nothing is guessed. Anything that doesn't fit becomes `other`.
- **resolve** calls `EntityResolver`. Aliases and tickers matter much more now that names are real ("VW", "Volkswagen AG", "VOW3").
- **expand** is deterministic: `EntityGraph.neighbours()` 1 to 2 hops out gives the candidate obligors and the channel. If a candidate was never generated, it's an `expand` bug, not a model bug, which makes indirect-hit recall debuggable.
- **apply_rules** (deterministic) runs `ImpactRules.apply()` for each candidate with its `ObligorContext` (profile + our facilities). It returns channel effects, direction and severity, or `needs_judgement` (type `other`, a required attribute missing, or rules that conflict).
- **assess** runs once per candidate in parallel via `Send`, as a small ReAct loop (`ToolNode` + `tools_condition`) with read-only tools: `get_counterparty`, `get_facilities`, `get_country`, `get_linked_entities`. In `rules_first` mode it does two jobs: writes the rationale for rule-decided impacts (citing the rule code and tool data, without changing the direction), and **decides** direction only for `needs_judgement` candidates, marked `decided_by: llm_judgement`. In `llm_judgement` mode the rules node is skipped and assess decides everything, which is the comparison arm in §9. Returning `neutral` for a candidate is normal.
- **aggregate** computes the overall label as arithmetic (net of severity × EAD with a neutral band), plus one LLM call for the summary and `suggested_action`.
- **validate** checks the schema, that every id exists, and that `ead_affected` matches the repository. Retries at most twice, then persists with `needs_review`.
- **human_review** (optional v0 stretch): `interrupt()` pauses high-severity assessments until someone approves or overrides in the dashboard.
- **persist** calls `AssessmentStore.save()`.

**Checkpointing:** compile with LangGraph's SQLite checkpointer, one thread per news item. That gives resumable runs, the review pause, and a step-by-step trace for the "why" view.

### 7.3 Output schema

```json
{
  "item_id": "sim_0142",
  "events": [{"family": "macro_markets", "type": "fx_move", "status": "completed", "attributes": {"currency": "BRL", "pct_vs_usd": -20}}],
  "is_simulated": true,
  "overall": "negative",
  "confidence": 0.8,
  "impacts": [
    {
      "obligor_id": "cp_abinbev",
      "direction": "negative",
      "severity": 2,
      "link": "country",
      "channels": [
        {"channel": "country_transfer", "sign": -1, "magnitude": 0.4, "hits": "PD", "code": "FX_DEVAL_HARD_CCY_DEBT"}
      ],
      "decided_by": "rules",
      "facility_ids": ["fac_031"],
      "ead_affected": 65000000,
      "rationale": "In our book, about 25% of AB InBev's revenue is in BRL while its debt is USD and EUR, so a 20% devaluation weakens coverage modestly."
    }
  ],
  "summary": "Devaluation hurts the Brazilian sovereign loan and BRL earners with hard-currency debt, partly offset by Vale and JBS.",
  "suggested_action": "monitor",
  "needs_review": false
}
```

`suggested_action`: `none | monitor | watchlist | rating_review | limit_freeze`.

### 7.4 The chat graph

A ReAct-style agent (`create_react_agent` or a hand-built `agent → ToolNode` loop) with the same read-only tools plus `get_assessment(item_id)`, `get_assessment_trace(item_id)` (checkpoint history, so "why" answers can say which candidates were considered and dropped) and `exposure_rollup(by, filter)`. Memory from the same checkpointer, one thread per chat session. Read-only: it never writes to the book.

---

## 8. How results are surfaced

### 8.1 CLI (pydantic-settings)

```
credsim seed                                  # load YAML seed
credsim generate --n 200 --seed 42 [--paraphrase] [--out evals/datasets/analyst_golden_v1.jsonl]
credsim ingest --source sim|replay|rss        # pull from any NewsSource
credsim classify [--analyst langgraph|baseline|masked]
credsim run --source sim --ticks 30           # ingest + classify on the clock
credsim eval --dataset analyst_golden_v1 [--analyst ...]              # live models
credsim eval --dataset analyst_golden_v1 --from-run demo-v0-seed42    # from a recording, strict, no API key
credsim chat
credsim runs list | show <run_id>
credsim replay <run_id> [--item ID] [--strict] [--show-diff]   # deterministic, no API calls
credsim replay <run_id> --item ID --from-node assess --live   # fork: re-run from a node with a live model
credsim diff <run_a> <run_b>                              # what changed between two runs
credsim config show                                       # resolved settings and where each value came from
credsim rules cards                                       # regenerate docs/rule_cards.md
```

`--source` and `--analyst` just pick adapters in the composition root. That's the protocol design showing up in the UX.

The CLI is built with pydantic-settings' own CLI support (`CliApp` with one subcommand model per command), so every flag is a field on a settings model. `--help`, environment variables and `credsim.toml` can't drift apart because they're generated from the same model (§12.1).

**Decided (2026-12-11):** keep `CliApp`. If its plainer help output ever becomes a problem, Typer can sit on top as a thin layer that passes flags into `Settings(...)` as overrides, which still keeps settings the single source.

### 8.2 Dashboard (Streamlit)

- **Portfolio:** obligor table with rating, EAD, EL, watchlist flag; exposure by country and sector.
- **News feed:** items in time order with a source badge (`SIMULATED` or the real feed's name), an impact badge, affected obligors, and an expandable rationale and trace.
- **Heat view:** country × sector grid coloured by net impact over the last N ticks.
- **Chat panel:** "Why was item 142 negative for AB InBev?", "What's our total exposure to Brazil, including companies that operate there?", "Which borrowers get hurt if oil falls 30%?".

---

## 9. Agent evals (Pydantic Evals)

### 9.1 Why Pydantic Evals fits

- It's code-first and framework-agnostic: the task under test is any Python function, and the package doesn't depend on Pydantic AI. Our task is just `CreditAnalyst.assess`.
- Datasets are `Case`s with inputs, expected outputs and metadata, defined in Python or YAML / JSON, so the golden set can live in the repo.
- It has deterministic evaluators (`EqualsExpected`, `IsInstance`, `MaxDuration`, ...), LLM judges (`LLMJudge`, `StructuredJudge`, `GEval`), and report-level evaluators including `ConfusionMatrixEvaluator` and `PrecisionRecallEvaluator`, which match our metrics exactly.
- `HasMatchingSpan` checks the OpenTelemetry spans emitted while a case runs, so we can grade the agent's **trajectory** (which tools it called, how often it retried), not only its final answer. This requires the Logfire SDK to be installed and configured. No Logfire account is needed for that part, since spans are captured locally, and we're using Logfire anyway.
- It supports online evaluation: evaluators attached to live traffic, which suits unlabelled real news.

What it does **not** do is record and replay runs. That's §11.

### 9.2 Datasets

- **Analyst golden set:** frozen from the simulated source (e.g. 200 items, seed 42), read through `ReplayNewsSource`, in template and paraphrase modes. One `Case` per item: `inputs` = `NewsItem`, `expected_output` = `GroundTruth`, `metadata` = family, type, status, channels, `decided_by`, `divergence`, `prior_conflict`, `noise_kind`, render mode.
- **Extraction golden set:** the same items, scored against the generator's own `CreditEvent`s, plus ~50 hand-written items with tricky wording (rumour vs announced, two events in one story, buyback funding only implied).
- **Rules set:** ~40 hand-labelled scenarios checked against the rulebook by a person with credit experience, independent of the generator.
- **Chat golden set:** ~30 questions with expected facts computed from the portfolio ("total EAD to Brazil including operators" → a number with tolerance), plus "why" questions about stored assessments.
- Datasets are versioned files in `evals/datasets/` (`analyst_golden_v1.jsonl`, `extraction_tricky_v1.yaml`, `rules_handlabelled_v1.yaml`, `chat_golden_v1.yaml`); `--dataset analyst_golden_v1` names one by file stem. A new version is a new file, never an edit. Every eval run records the dataset name and file hash in its run manifest (§11).

### 9.3 Evaluators

| Level | Evaluator | Checks |
|---|---|---|
| Case | `SchemaValid` (`IsInstance`) | Output is a valid `Assessment` |
| Case | `EventTypeCorrect` (custom) | Extracted family and type match the generator's event |
| Case | `AttributesF1` (custom) | Precision and recall of stated attributes; penalises invented values for unstated ones |
| Case | `StatusCorrect` (custom) | Rumour / reported / announced / completed / cancelled read correctly |
| Case | `DirectionCorrect` (custom) | Overall label matches ground truth |
| Case | `AffectedObligors` (custom) | Precision and recall of affected obligors, also per channel |
| Case | `SeverityError` (custom) | Absolute severity error per matched obligor |
| Case | `GroundedNumbers` (custom) | Every `ead_affected` and id matches the portfolio |
| Case | `MaxDuration` | Latency budget per item |
| Case | `RationaleJudge` (`LLMJudge`, Haiku) | Rationale names the mechanism in the ground-truth tags and cites no facts the tools didn't return |
| Trajectory | `HasMatchingSpan` | e.g. country events called `get_linked_entities`; one `assess` span per candidate; no node retried more than twice; the chat agent never called a write path |
| Report | `ConfusionMatrixEvaluator` | Positive / negative / neutral confusion matrix |
| Report | `PrecisionRecallEvaluator` | PR curve on "negative" using the analyst's confidence |
| Report | Cost (custom) | Tokens and cost per item, from recorded calls |

Results are sliced by metadata: family, type, status, channel, `decided_by`, divergence, prior-conflict, template vs paraphrase.

### 9.3a Avoiding a circular eval

The analyst's default mode applies the same rulebook that generated the ground truth. On its own, a perfect direction score would then mostly prove the extractor works, not that the rules are right. So the eval scores each part separately:

| Part | How it's tested | Against what |
|---|---|---|
| Extraction | `EventTypeCorrect`, `AttributesF1`, `StatusCorrect` | The generator's structured events, and the hand-written tricky set |
| Rules | Table-driven unit tests, rule cards, the hand-labelled rules set | A person's judgement, not the generator |
| Judgement fallback | Direction and severity on `needs_judgement` items only | Ground truth from the rules set |
| End to end | Direction, affected obligors, severity | Generator ground truth, read as "extraction + rules work together" |

The `llm_judgement` mode (the LLM decides everything, no rules) runs on the same dataset as a comparison arm. Where it disagrees with the rules, the item goes into a review queue: either the rule is wrong or the model is, and both are worth knowing.

### 9.4 Keeping it honest with real names

Real companies bring model priors into the room, so the eval adds two checks:

1. **Prior-conflict slice.** For a handful of companies, the seed deliberately sets book attributes that differ from reality (e.g. an exporter's debt is mostly local currency in our book). Ground truth follows the book. If the analyst follows its real-world beliefs instead of the tools, this slice exposes it.
2. **Name-masked ablation.** `MaskedNamesAnalyst` wraps any analyst and replaces company and country names with neutral aliases ("Company A17", "Country C04") in both the text and the tool results, then maps the answer back. The same dataset runs masked and unmasked; the gap shows how much the model leans on priors.

**Baseline:** `BaselineSentimentAnalyst`, a generic sentiment model (e.g. FinBERT, or a keyword lexicon) on the headline, run through the same dataset and evaluators.

### 9.5 How evals run

| Mode | When | What it catches |
|---|---|---|
| Replay (strict) | Every PR in CI; free and deterministic: `credsim eval --dataset analyst_golden_v1 --from-run demo-v0-seed42` | Code regressions: same recorded model outputs, different result means our code changed behaviour. A changed prompt fails with `REPLAY_INPUT_CHANGED` and needs a re-record (§11.3) |
| Live | On demand and nightly | Model, prompt and data regressions |
| Online | On the RSS source | No ground truth, so only schema, grounding, trajectory and judge checks on live items |

Each eval run gets a `run_id` and manifest, sends its spans to Logfire, and writes `reports/eval_<run_id>.md`. `credsim diff` compares two eval runs case by case.

---

## 10. Logging (structlog)

Goal: when something fails, the log line alone tells a developer **what failed, where, on which input, whether it's safe to retry, what to do next, and how to reproduce it.**

### 10.1 Setup

- structlog configured once in the composition root. All stdlib logging (LangChain, httpx, the Anthropic SDK) is routed through structlog's `ProcessorFormatter`, so every log line has the same shape.
- Processor chain: `merge_contextvars` → add log level → ISO-8601 UTC timestamp → add OpenTelemetry `trace_id` / `span_id` (from the current span, as structlog's docs suggest; flattened to top-level keys so they're easy to query) → callsite (module, function, line) on WARNING and above → structured tracebacks (`dict_tracebacks`) → redaction → backend processors from `Telemetry` → renderer.
- The tracing backend can add processors via `Telemetry.structlog_processors()`. With Logfire, that's `logfire.StructlogProcessor()`, which sends every log event to Logfire next to the traces (Logfire's docs say it must come before the final renderer). Because each line also carries `trace_id` and `span_id`, the local JSON log file links to the trace with any backend, or none.
- Renderer: JSON lines to `logs/credsim.jsonl` always; pretty console output in dev, JSON in CI.

### 10.2 Bound context

Context is bound with `structlog.contextvars` at the boundary where it becomes known, so nothing is passed around by hand:

| Bound at | Keys |
|---|---|
| Composition root | `run_id`, `run_mode` (sim / replay / rss / eval), `seed`, `git_sha`, `config_hash`, `model_ids`, `prompt_version` |
| Ingest | `item_id`, `source`, `is_simulated` |
| Graph node wrapper (a decorator on every node) | `thread_id`, `checkpoint_id`, `node`, `attempt` |
| `assess` branch | `obligor_id`, `channel` |
| Tool call | `tool`, `tool_args_hash` |

### 10.3 Error taxonomy

All our exceptions subclass `CredsimError`, which carries a stable `code`, a `category`, `retryable`, a `remediation` hint and a `context` dict.

| Category | Example codes | Retryable | Typical remediation |
|---|---|---|---|
| `config` | `CONFIG_MISSING_KEY`, `CONFIG_BAD_ADAPTER` | No | Fix config; names the key and file |
| `data` | `SEED_INVALID`, `PORTFOLIO_REF_MISSING` | No | Fix seed file; names file, row and field |
| `source` | `RSS_FETCH_FAILED`, `REPLAY_FILE_CORRUPT` | Fetch: yes | Check feed URL or file; item is skipped |
| `llm_provider` | `LLM_RATE_LIMITED`, `LLM_TIMEOUT`, `LLM_AUTH` | Rate limit / timeout: yes | Back off, or fix API key |
| `llm_output` | `ANALYST_SCHEMA_INVALID`, `ANALYST_UNGROUNDED_NUMBER` | Yes, via the validate loop | Inspect prompt and recorded response; replay command given |
| `tool` | `TOOL_UNKNOWN_ENTITY`, `TOOL_ERROR` | Depends | Usually a resolver or graph bug; names the entity |
| `replay` | `REPLAY_MISS` (no recording at this call position), `REPLAY_INPUT_CHANGED` (a recording exists but its input differs) | No | Names the call position and which input part changed (prompt version, system prompt, messages, tool schemas, model params), with both hashes and a `credsim replay ... --show-diff` command; re-record if the change was intended |
| `persistence` | `STORE_WRITE_FAILED` | Yes | Check DB path and locks |
| `eval` | `EVAL_CASE_FAILED` | No | Points at the case and the failing evaluator |
| `internal` | anything unexpected | No | Bug: full traceback plus replay command |

### 10.4 What an actionable error line contains

Every ERROR line includes:

- a stable `event` name and `error.code`, `error.category`, `error.retryable`, `error.remediation`;
- exception type, message and structured traceback;
- all bound context (run, item, node, attempt, obligor, tool);
- input fingerprints (hashes and sizes, not raw text by default);
- for LLM errors: model, provider request id, latency, token counts, stop reason, and for output errors the Pydantic validation errors with their field paths;
- `trace_id` (to open the trace in Logfire) and a ready-to-run `replay_cmd`.

Example:

```json
{"timestamp":"2026-12-11T01:20:03.112Z","level":"error","event":"node_failed",
 "run_id":"run_20261211_0119_a3f","run_mode":"sim","item_id":"sim_0142","node":"validate","attempt":2,
 "obligor_id":"cp_abinbev","error":{"code":"ANALYST_UNGROUNDED_NUMBER","category":"llm_output","retryable":true,"retries_left":0,
 "remediation":"ead_affected 72000000 not found in facilities for cp_abinbev (expected 65000000). Retries used up; inspect the assess prompt for this obligor and fork from assess.",
 "validation_errors":[{"loc":["impacts",0,"ead_affected"],"msg":"does not match portfolio"}]},
 "model":"claude-sonnet-5-5","prompt_version":"assess@v3",
 "trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"00f067aa0ba902b7",
 "replay_cmd":"credsim replay run_20261211_0119_a3f --item sim_0142 --from-node assess --live"}
```

### 10.5 Rules

- **Levels:** DEBUG for prompt and response bodies (off by default, redacted); INFO for lifecycle events (`run_started`, `item_ingested`, `item_assessed` with a one-line outcome); WARNING for recovered problems (retry succeeded, `needs_review`, item skipped); ERROR when an item fails and the run continues; CRITICAL when the run aborts.
- **Log once,** where the error is handled. Lower layers raise `CredsimError` with context attached; they don't log and re-raise.
- **Never log secrets.** A redaction processor masks keys, tokens and anything matching configured patterns.
- **Every run ends with `run_finished`,** carrying counts by status and by error code, so one line says how healthy the run was.

---

## 11. Tracing, recording and replay

"Trace and replay everything end to end" needs three layers, because each answers a different question.

| Layer | Question it answers | Tool |
|---|---|---|
| Traces | What happened, in what order, how long, what it cost? | OpenTelemetry spans in Pydantic Logfire |
| Checkpoints | What was the graph state at every step? Can I resume or fork from there? | LangGraph SQLite checkpointer |
| Recordings | Can I re-run exactly the same thing, with the same model outputs, without calling the model? | `RunRecorder` / `RunArchive` |

### 11.1 Traces: one seam, Logfire or Langfuse

Tracing is the `Telemetry` seam (§5). The principle: **instrument once with the OpenTelemetry API; only setup and export differ per backend.** Logfire and Langfuse both build on OpenTelemetry, so most of this is neutral.

**What every backend gets (backend-neutral code)**

- Our own spans (run → item → graph node → LLM call / tool call, plus ingest, generator, rules engine, eval) are opened through `Telemetry.span(...)`, which wraps the standard OpenTelemetry tracer.
- LLM spans use the OpenTelemetry GenAI attribute conventions (`gen_ai.request.model`, `gen_ai.usage.*`, ...), which Langfuse maps to generations, token usage and cost, and which Logfire displays too.
- Run-level attributes (`run_id`, `item_id`, `run_mode`, `prompt_version`) go on **every** span, not just the root; Langfuse's docs ask for this so you can filter on them. `run_id:item_id` is also set as `session.id`.
- LangGraph and LangChain spans come from the LangSmith SDK's OpenTelemetry bridge, which uses whatever global tracer provider the adapter installed (per Logfire's LangGraph guide; the `LANGSMITH_*` variables from that guide must be set before importing LangChain).

**Adapters**

| Adapter | Setup | LangGraph spans | structlog | Notes |
|---|---|---|---|---|
| `LogfireTelemetry` (default) | `logfire.configure()` | LangSmith OTel bridge | `logfire.StructlogProcessor()` | Best fit with Pydantic Evals |
| `LangfuseTelemetry` | Logfire SDK with `send_to_logfire=False`, exporting OTLP (HTTP/protobuf) to Langfuse's `/api/public/otel` endpoint with its auth headers | LangSmith OTel bridge; or Langfuse's own `CallbackHandler`, returned from `langchain_callbacks()` and passed into the graph config | None; logs stay in the JSON file, linked by `trace_id` | Self-hostable, open source; see caveats |
| `OtlpTelemetry` | Plain OpenTelemetry SDK + OTLP exporter | LangSmith OTel bridge | None | Jaeger, Phoenix, Grafana Tempo, etc. |
| `CompositeTelemetry` | One provider, several exporters | As above | Union of the parts | Run Logfire and Langfuse side by side to compare |
| `NoopTelemetry` | Nothing | Nothing | None | Unit tests |

Using the Logfire SDK purely as a local OpenTelemetry setup inside `LangfuseTelemetry` looks odd but is deliberate: Logfire's docs show it can export to any OTLP backend with `send_to_logfire=False` and the standard `OTEL_EXPORTER_OTLP_*` variables, Langfuse accepts OTLP over HTTP/protobuf, and it keeps Pydantic Evals' span capture working (below). Langfuse's Python SDK is itself a thin layer over OpenTelemetry, so a pure-Langfuse-SDK adapter is a valid alternative if the Logfire SDK ever gets in the way.

**Where it can't be fully neutral**

1. **Pydantic Evals' span-based checks need the Logfire SDK configured** to capture spans locally (no Logfire account or data sent to Logfire needed). That's why both main adapters configure it. With `OtlpTelemetry` or `NoopTelemetry`, `HasMatchingSpan` checks are skipped and trajectory checks fall back to recordings (§11.3). The other evaluators work with any backend.
2. **Langfuse's LangGraph `CallbackHandler` is not OpenTelemetry**: it's a LangChain callback. If we use it, it's contained in the adapter via `langchain_callbacks()`; graph code just passes along whatever the adapter returns. The open question is whether Langfuse renders the LangSmith bridge's spans well enough to skip the handler.
3. **Logs:** Logfire takes structlog events directly; Langfuse is trace-focused, so with Langfuse logs live in the JSON file and are found by `trace_id`.
4. **Backend-only features** (Logfire's SQL querying and dashboards; Langfuse's prompt management, datasets and scores UI) stay outside the seam. Optionally, an eval run can push its per-case scores to Langfuse as scores; that would be one more small adapter, not a change to the eval code.

**How evals stay usable with either backend:** Pydantic Evals is the eval engine regardless of backend (§9). Its spans go to whichever backend is configured, and with `both` you can view the same eval run in Logfire and Langfuse.

### 11.2 Checkpoints (LangGraph)

- One checkpoint thread per news item (and per chat session); `thread_id` = `run_id:item_id`.
- `get_state_history` gives the step-by-step state for the dashboard's "why" view and the chat agent's `get_assessment_trace` tool.
- **Caveat:** LangGraph's time travel *re-executes* every node after the chosen checkpoint, including LLM calls. Nodes before the checkpoint are skipped. Forking with `update_state` creates a new branch and leaves the original history intact. So checkpoints alone give "resume and what-if", not deterministic replay.

### 11.3 Recordings (deterministic replay)

- **What's recorded:** every LLM call (full request, response, model, params, token usage, latency) and every tool call (args, result). Each is stored under its **position**, `CallKey = (run_id, item_id, node, obligor_id, call_index)`, with its input fingerprints kept alongside rather than in the key: an overall `input_hash` and one hash per part (`prompt_version`, system prompt, messages, tool schemas, model and params). Plus raw ingested news (RSS items are stored, so replaying a real-news run never refetches) and the **run manifest**: git sha, config hash, seed, dataset version, model ids, prompt versions, package versions.
- **How replay works:** in replay mode the composition root injects a `ReplayChatModel` (implements `BaseChatModel`) and replaying tool wrappers that serve recorded outputs from `RunArchive.lookup()`. The graph code doesn't know it's replaying.
- **Strict vs lenient:** `lookup()` finds the recording by position, then the replaying model compares fingerprints. No recording at that position raises `REPLAY_MISS` (the graph took a different path). A recording whose input differs raises `REPLAY_INPUT_CHANGED`, naming the parts that changed with old and new hashes, e.g. "assess call 0 for cp_abinbev: system prompt changed (assess@v3 → assess@v4)". `credsim replay <run_id> --item ID --show-diff` prints the text diff. Lenient replay falls through to the live model on either error and logs it.
- **Demo recording:** `runs/demo/demo-v0-seed42/` is a strict-replayable recording of the full analyst golden set, in `JsonlRunArchive` format so it diffs in review. It's committed (`.gitignore` has `runs/*` and `!runs/demo/`); every other run stays local. Re-record after an intended prompt or model change with `credsim eval --dataset analyst_golden_v1 --record --run-id demo-v0-seed42`.
- **Fork from a node:** combine both: recorded outputs for nodes before `--from-node`, a live model from that node on, written as a new run linked to its parent. That's the "what if I change the assess prompt for this one item?" loop.
- **Diff:** `credsim diff <run_a> <run_b>` compares assessments and per-node outputs, which is how prompt or model changes get reviewed.

### 11.4 What "end to end" covers

| Stage | Reproduced by |
|---|---|
| Simulated news | Seed + generator version (deterministic) |
| Real news | Raw items stored in `NewsStore` |
| Entity resolution, graph expansion, aggregation, validation | Deterministic code + pinned seed data |
| Every LLM and tool call | Recordings |
| Graph state at each step | Checkpoints |
| Timing and cost | Logfire traces |
| Eval results | Run manifest + dataset version + recordings |

---

## 12. Stack and layout

LangGraph and Protocols are fixed. The rest are defaults; change any of them.

| Concern | Default |
|---|---|
| Language / tooling | Python 3.12; uv, hatchling, hatch (§12.2); pyright (strict) or mypy; ruff |
| Configuration | pydantic-settings, the only source of config (§12.1) |
| Seams | `typing.Protocol` in `ports.py` |
| Orchestration | LangGraph (`StateGraph`, `Send`, `ToolNode`, `interrupt`, SQLite checkpointer) |
| LLM client | `langchain-anthropic`: `claude-sonnet-5-5` for assess, aggregate and chat; `claude-haiku-5-5` for extract, paraphrase and judging |
| Models / validation | Pydantic v2 |
| Storage | SQLite (SQLModel or SQLAlchemy) |
| Real news | `feedparser` over RSS |
| CLI / UI | pydantic-settings `CliApp` / Streamlit |
| Logging | structlog (JSON lines + Logfire processor) |
| Tracing | Pydantic Logfire by default; Langfuse as an alternative adapter; both behind `Telemetry`, picked by `telemetry.backend` in settings (`logfire` | `langfuse` | `both` | `none`) |
| Agent evals | Pydantic Evals (`pydantic-evals[logfire]` for span-based checks) |
| Replay | Own `RunRecorder` / `RunArchive` + LangGraph SQLite checkpointer |
| Tests | pytest + pytest-bdd (§12.3), in-memory fakes for every protocol, LangChain's fake chat model |
| CI | GitHub Actions: ruff, git-secrets and zizmor on every PR and push to main (already in the repo); type check and tests to add (§12.4) |

### 12.1 Configuration: pydantic-settings is the only source

Every flag, environment variable and config value goes through one typed `Settings` model in `src/credsim/settings.py`. No module reads `os.environ`, `os.getenv` or a config file itself (the one exception, writing third-party variables, is below); a ruff banned-API rule (`TID251`) bans `os.environ` / `os.getenv` outside `settings.py` and `app.py`, so a stray one fails CI.

**Shape.** Nested Pydantic models, one per concern, so each adapter gets only its own slice:

```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_prefix="CREDSIM_",
        env_nested_delimiter="__",          # CREDSIM_TELEMETRY__BACKEND=langfuse
        env_file=".env",
        toml_file="credsim.toml",
        extra="forbid",                     # a typo in a key is an error, not a silent no-op
    )
    news: NewsSettings                      # source = "sim" | "replay" | "rss", feeds, seed
    portfolio: PortfolioSettings            # seed dir, sqlite path
    analyst: AnalystSettings                # kind, mode = "rules_first" | "llm_judgement", retries
    models: ModelSettings                   # model ids per role (extract, assess, judge, ...), temperatures
    rules: RulesSettings                    # rulebook version, status weights, neutral band
    telemetry: TelemetrySettings            # backend = "logfire" | "langfuse" | "both" | "none", sampling
    logging: LoggingSettings                # level, json / console, log dir
    replay: ReplaySettings                  # mode = "record" | "strict" | "lenient" | "off", runs dir, from_run
    evals: EvalSettings                     # dataset path and version, judge model
    secrets: SecretSettings                 # ANTHROPIC_API_KEY, LOGFIRE_TOKEN, LANGFUSE_* as SecretStr
```

**Precedence**, highest first, set explicitly in `settings_customise_sources` so nobody has to remember the library default:

1. CLI flags (`--analyst.mode llm_judgement`)
2. Keyword arguments in code (tests and the eval runner)
3. Environment variables (`CREDSIM_...`)
4. `.env` file (local development only, git-ignored)
5. `credsim.toml` (checked in; the defaults a reviewer sees)
6. Field defaults in `settings.py`

**Secrets** are `SecretStr` fields, so they never appear in logs, traces, `repr` or the run manifest. They're read from the environment or `.env` only, never from `credsim.toml`. Third-party keys keep their usual names via field aliases (`ANTHROPIC_API_KEY`, not `CREDSIM_ANTHROPIC_API_KEY`), because the SDKs and other tools expect them.

**Libraries that read their own environment variables.** The LangSmith OTel bridge (`LANGSMITH_*`) and the OTLP exporter (`OTEL_EXPORTER_OTLP_*`) read `os.environ` directly. The composition root is the one place allowed to write them: it derives them from `Settings.telemetry` and sets them **before** importing LangChain, as Logfire's LangGraph guide requires. They're outputs of settings, never inputs.

**Wiring.** `app.py` builds `Settings` once, then picks one adapter per protocol from it and passes each adapter its own sub-model. Adapters never see the whole `Settings`. Tests build `Settings(...)` with keyword arguments and get the same wiring as production.

**Recorded with every run.** The run manifest (§11) stores the resolved settings with secrets dropped, plus which source set each value. `credsim config show` prints the same thing, so "why did it use Langfuse?" has a one-command answer.

### 12.2 Tooling: uv, hatchling and hatch

The three overlap, so each gets one job:

| Tool | Owns | Doesn't do |
|---|---|---|
| **uv** | Python version, the virtual environment, dependency resolution and `uv.lock`, dependency groups (`dev`, `test`, `eval`), running everything (`uv run pytest`, `uv run credsim ...`), building (`uv build`) | Bumping the version (uv can't set a dynamic version) |
| **hatchling** | Build backend in `pyproject.toml` (`[build-system] requires = ["hatchling"]`), wheel contents, the dynamic version read from `src/credsim/__about__.py` | Anything at run time |
| **hatch** | Version bumps only: `hatch version minor` edits `__about__.py` | Environments. Hatch's own environments would duplicate uv's and drift from `uv.lock`, so the repo defines none |

**`pyproject.toml`** holds everything: project metadata, `dynamic = ["version"]`, dependencies and dependency groups, `[tool.hatch.version]`, `[tool.hatch.build]`, `[tool.ruff]`, `[tool.pyright]`, `[tool.pytest.ini_options]` (including `bdd_features_base_dir`) and the `credsim` entry point. No `setup.py`, `setup.cfg`, `requirements.txt` or `pytest.ini`.

Common commands, all through uv:

```
uv sync                         # create the env from uv.lock
uv run pytest                   # unit, graph and BDD tests
uv run pytest -m bdd            # behaviour specs only
uv run credsim eval --dataset analyst_golden_v1 --from-run demo-v0-seed42   # evals from the recording
uv build                        # sdist + wheel via hatchling
uvx hatch version minor         # bump the version
```

### 12.3 Tests: pytest and pytest-bdd

Plain pytest tests and pytest-bdd scenarios run in the same `pytest` session. The split:

| Goes in `.feature` files (pytest-bdd) | Stays as plain pytest |
|---|---|
| **Rule behaviour** a credit person can read and check: "Given a borrower with 4× leverage and an unsecured loan from us, when it announces a debt-funded acquisition worth 2× EBITDA, then leverage is negative and severity is at least 3." Scenario Outlines with `Examples:` tables cover each rule's cases, which makes the feature files double as the rule cards in §4.3.6 | Exposure math, schema validation, the entity resolver, adapters, settings precedence |
| **End-to-end analyst behaviour** in replay mode: "Given the recorded Brazil devaluation run, when it's replayed strictly, then Vale is positive and the sovereign is negative, with zero API calls" | Each graph node in isolation, with protocol fakes and LangChain's fake chat model |
| **Analyst policy** that should hold whatever the model: never names an obligor that isn't in the book; a rumour never scores above severity 2; an `other` event always goes to judgement | Property-style tests on the generator (same seed, same events) |
| **CLI and replay workflows**: record, replay, fork, diff | Telemetry and logging processors |

Feature files never call a live model. Anything that needs one belongs in the Pydantic Evals suite (§9), which scores quality across a dataset; a feature file checks a behaviour holds, case by case, and must pass every time.

Steps live in `tests/steps/` and are shared across features (`given`, `when`, `then` with `parsers.parse` for numbers and names; `target_fixture` to pass results between steps). Markers: `bdd`, `unit`, `graph`, `slow`.

### 12.4 CI

- **Already in the repo:** GitHub Actions run ruff, git-secrets and zizmor (workflow security audit) on every pull request and on every push to main.
- **To add for v0:** `uv sync --locked` (fails if `uv.lock` is stale), pyright, `uv run pytest` (unit, graph and BDD), the strict-replay eval (`credsim eval --dataset analyst_golden_v1 --from-run demo-v0-seed42`, no API key), and a check that `docs/rule_cards.md` matches `credsim rules cards`. Live evals run on demand, not in CI.

### 12.5 Layout

**Record / replay:** see §11.3. The demo recording `runs/demo/demo-v0-seed42/` ships in the repo, so tests, CI and a reviewer cloning it can run the pipeline and eval without an API key.

```
                       ┌──────────── composition root (app.py + Settings) ───────────────┐
                       │ picks one adapter per protocol and injects them                  │
                       └──────────────────────────────────────────────────────────────────┘
 NewsSource            PortfolioRepository / EntityGraph        AssessmentStore / NewsStore
 (sim | replay | rss)  (yaml | sqlite)                          (sqlite | memory)
        │                         │                                       ▲
        ▼                         ▼                                       │
   ingest ──► CreditAnalyst (LangGraphAnalyst | baseline | masked) ──► persist
                         │
                         └─ analyst graph: extract → resolve → expand → Send(assess×N) → aggregate → validate
 evals (Pydantic Evals) ── LabeledNewsSource + CreditAnalyst ─► reports/
 Telemetry (Logfire | Langfuse | OTLP) ◄── spans + structlog events from everything above
 RunRecorder ◄── every LLM and tool call; RunArchive ─► replay / diff
 CLI / Streamlit / chat graph ── talk to protocols only
```

```
credit-risk-simulator/
├── pyproject.toml          # metadata, deps + groups, hatchling backend, ruff / pyright / pytest config
├── uv.lock
├── credsim.toml            # checked-in settings defaults, no secrets
├── .env.example            # env var and secret names only; the real .env is git-ignored
├── .gitignore              # runs/* ignored, except !runs/demo/
├── CLAUDE.md  .mcp.json  .claude/skills/     # Claude Code setup (existing)
├── .github/workflows/      # ruff + git-secrets + zizmor (existing); tests, pyright, replay eval, rule-card check (to add)
├── docs/
│   ├── intent.md           # this document
│   └── rule_cards.md       # generated by `credsim rules cards`
├── scripts/                # git-secrets setup (existing)
├── src/credsim/
│   ├── __about__.py        # version, bumped by hatch
│   ├── settings.py         # the only place config is read (§12.1)
│   ├── ports.py            # every Protocol
│   ├── domain/             # pure Python, no I/O, imports nothing else from credsim
│   │   ├── models.py       # Country, Counterparty, Facility, NewsItem, Assessment, ObligorImpact, ...
│   │   ├── exposure.py     # EAD, CCF, EL
│   │   ├── taxonomy.py     # channels, families, CreditEvent and the per-type attribute schemas
│   │   └── rules/          # RuleBook: registry, ChannelEffect / RuleOutcome / ObligorContext, one module per family, cards.py
│   ├── adapters/
│   │   ├── news/           # simulated.py (the generator), replay.py, rss.py
│   │   ├── portfolio/      # yaml_repo.py, sqlite_repo.py, entity_graph.py
│   │   ├── resolution/     # alias_resolver.py
│   │   ├── generation/     # templates.py, paraphrase.py, oracle.py (OracleExtractor)
│   │   ├── analysts/       # langgraph_analyst.py (calls agents/ builder), baseline.py, masked.py
│   │   ├── storage/        # sqlite_store.py, memory_store.py
│   │   └── clock.py
│   ├── agents/             # the only LangGraph code
│   │   ├── state.py  tools.py  prompts.py
│   │   ├── nodes/          # extract.py (LlmEventExtractor), resolve.py, expand.py, apply_rules.py, assess.py, aggregate.py, validate.py, persist.py
│   │   ├── analyst_graph.py  # build_analyst_graph(deps)
│   │   └── chat_graph.py
│   ├── evals/              # models.py, datasets.py, evaluators.py, runner.py (Pydantic Evals)
│   ├── observability/      # logging.py (structlog), telemetry.py (Logfire / Langfuse / OTLP / noop), errors.py (CredsimError)
│   ├── replay/             # models.py, recorder.py, archive.py, replay_model.py, diff.py
│   ├── app.py              # composition root: Settings -> adapters
│   ├── cli.py              # pydantic-settings CliApp subcommand models
│   └── ui.py               # Streamlit
├── seed/                   # countries.yaml, counterparties.yaml, facilities.yaml
├── features/               # pytest-bdd: rules/, analyst/, policy/, cli_replay/
├── tests/
│   ├── unit/  graph/       # plain pytest
│   ├── steps/              # shared pytest-bdd step definitions
│   └── fakes.py            # in-memory protocol fakes
├── evals/datasets/         # versioned eval cases (§9.2)
├── reports/  logs/         # git-ignored
└── runs/                   # git-ignored, except runs/demo/demo-v0-seed42/ (committed recording)
```

---

## 13. v0 success criteria

v0 is done when:

1. `credsim seed && credsim run --source sim --ticks 30` works end to end from a fresh clone, and `credsim eval --dataset analyst_golden_v1 --from-run demo-v0-seed42` runs with no API key.
2. The book has ~12 real countries, ~30 Fortune Global 500 companies across at least five regions, 50+ facilities, and a non-trivial linkage graph.
3. Every seam in §5 is a Protocol with at least one real adapter and one in-memory fake, and strict type checking passes.
4. Swapping `--source sim` for `--source rss` runs the same analyst unchanged.
5. The generator covers 15+ event types across at least 8 families of the §4.3 taxonomy, with all statuses, noise and opposite-direction pairs; it's reproducible by seed and labels every item. Every type has a rule with unit tests and a rule card.
6. Every assessment validates against the schema and cites real ids; the analyst graph shows typed state, parallel per-obligor assessment, a validate-and-retry loop and checkpointed traces.
7. On the golden set (Pydantic Evals report): overall direction accuracy ≥ 85%, affected-obligor recall ≥ 80% on indirect channels, a clear margin over the baseline on divergence items, and a small masked-vs-unmasked gap. (Targets to revisit after the first run.)
8. Every ERROR log line carries an error code, category, retryable flag, remediation, `trace_id` and a working `replay_cmd`.
9. Any run, including an eval run, can be replayed in strict mode with zero API calls and produce identical assessments; forking from a node works.
10. Logfire shows one trace per item covering ingest, every graph node, LLM and tool call, with structlog events alongside; switching `telemetry.backend` to `langfuse` shows the same trace in Langfuse with no code change.
11. All configuration comes through `Settings` (pydantic-settings); `credsim config show` explains every value, and CI fails on any `os.environ` read outside `settings.py`.
12. `uv sync --locked && uv run pytest` passes from a fresh clone, including the pytest-bdd rule and policy features, and `uv build` produces a wheel via hatchling.
13. The README has the architecture and graph diagrams, the eval table (including the prior-conflict slice and masking ablation), a worked example, and the note on simulated news about real companies.

---

## 14. A worked example (for the README)

**News (simulated):** "[SIMULATED] Brazil's real fell 20% against the dollar after the central bank abandoned its defence of the currency."

**Ground truth (from the book, not from reality):**
Extracted event: `macro_markets / fx_move`, status `completed`, `{currency: BRL, pct_vs_usd: -20}`.
- Vale (USD export revenue, BRL costs): positive, severity 2, `cash_flow` (`FX_DEVAL_EXPORTER_MARGIN_UP`)
- JBS (USD export revenue): positive, severity 1, `cash_flow`
- AB InBev (a quarter of revenue in BRL, hard-currency debt): negative, severity 2, `leverage` + `country_transfer` (`FX_DEVAL_HARD_CCY_DEBT`)
- Brazil sovereign loan (USD): negative, severity 3, `country_transfer` (`FX_DEVAL_SOVEREIGN_FX_DEBT`)
- Overall: negative (EAD-weighted)

**What a good analyst does:** `extract` reads one completed FX move, `expand` finds the Brazilian operators and the sovereign loan, `apply_rules` sets direction from the book's currency mixes, four `assess` branches write the rationales in parallel, `aggregate` nets the exporters against the losses, and the summary recommends a rating review on the sovereign.

**What the baseline does:** "fell", "abandoned" → negative, names no obligors, misses Vale and JBS entirely.

---

## 15. Beyond v0 (v1+ ideas)

- **Better real news:** more sources (GDELT, a licensed news API) as new `NewsSource` adapters; full-article fetch where licensing allows; hand-labelling a sample to score real-news accuracy.
- **Real data adapters:** a `PortfolioRepository` that refreshes company financials from public filings, and agency ratings as an input to internal ratings.
- **Rating migration:** assessments nudge internal ratings and PDs over time; track EL drift across a simulated quarter.
- **Stress scenarios:** scripted correlated shocks ("oil −40% + EM contagion") and portfolio loss estimates.
- **Human in the loop:** analyst overrides feed back into the eval set.
- **Multi-agent review:** an analyst subgraph proposes, a risk-officer subgraph challenges.
- **Service architecture:** FastAPI + a queue, the graphs served via LangGraph Platform or a plain worker, React front end. New adapters, same ports.
- **Capital view:** simplified Basel IRB RWA so the dashboard shows capital impact, not just EL.

---

## 16. Open questions

- Does Langfuse render the LangSmith OTel bridge's LangGraph spans well, or does `LangfuseTelemetry` need Langfuse's own `CallbackHandler`? Same one-day spike as below.
- Do LangGraph's spans (via the LangSmith OTel bridge) show up in Pydantic Evals' span tree for `HasMatchingSpan`? The docs say evals capture all OpenTelemetry spans during a case, but don't name LangGraph. A one-day spike with `DebugSpans` settles it; the fallback is trajectory checks against recordings instead of spans.
- Which Appendix A products go into v0? The catalogue gives each one's exposure mechanics and a rough modelling effort.
- Which families and types go into v0? Appendix C lists about 60; the success criteria ask for 15+ across 8 families.
- Should rules see the **lender's own facilities** (seniority, currency, derivative direction) in v0, or only the borrower's profile? Facility-aware rules are more realistic (secured refinancing hurts unsecured lenders) but need more seed data.
- Status weights (rumour 0.25 … completed 1.0) are a starting guess. Worth checking against how a credit officer would actually react.
- Should ground truth allow "mixed" as a fourth overall label, or keep three classes with the exposure-weighted net?
- How hard should paraphrase mode be? Misleading quotes and buried details are realistic but make the eval noisier.
- Which RSS feeds for real mode? Pick ones whose terms allow personal, non-commercial use of headlines and links.

---

## Appendix A: Product catalogue (for picking v0 scope)

The products a large international bank offers corporate and sovereign clients, grouped by family. Nothing here is in or out of v0 yet; this is the menu.

For each product: what it is, **how it creates credit exposure for the bank**, and a rough **sim effort** (L / M / H) for modelling it in this project. Effort is about modelling, not importance.

### A.0 How exposure works (read this first)

**Funded vs unfunded.** A drawn loan is money out the door: exposure = drawn amount. Undrawn commitments, guarantees and LCs are unfunded: no cash has gone out, but it can, usually exactly when the client is in trouble.

**Converting unfunded to exposure.** The Basel standardised approach multiplies the off-balance-sheet amount by a credit conversion factor (CCF). Final Basel III numbers (CRE20.95 to CRE20.100, effective 1 Jan 2023), which make sensible sim defaults:

| Off-balance-sheet item | CCF |
|---|---|
| Direct credit substitutes (financial guarantees, financial standby LCs), repo and securities lending, forward asset purchases | 100% |
| Note issuance / revolving underwriting facilities; transaction-related contingents (performance bonds, bid bonds, warranties) | 50% |
| Commitments (any maturity) | 40% |
| Short-term self-liquidating trade LCs (issuing and confirming banks) | 20% |
| Commitments the bank can cancel unconditionally at any time | 10% |

So `EAD = drawn + CCF × undrawn` for lending, and `EAD = CCF × face amount` for guarantees and LCs.

**Derivatives are different.** Exposure isn't a fixed amount; it's what it would cost to replace the trade if the client defaulted, which moves with markets. Under SA-CCR (CRE52): `EAD = 1.4 × (RC + PFE)`, where RC (replacement cost) is today's positive mark-to-market net of collateral, and PFE (potential future exposure) is notional × a supervisory factor × maturity scaling. Supervisory factors give a feel for how volatile each asset class is:

| Asset class | Supervisory factor |
|---|---|
| Interest rate | 0.5% |
| FX | 4% |
| Credit, single name | 0.38% (AAA/AA) to 6% (CCC); index 0.38% IG, 1.06% HY |
| Equity | 32% single name, 20% index |
| Commodity | 18% (oil, gas, metals, agri); 40% electricity |

Two consequences for the simulator:

1. **News changes derivative EAD, not just PD.** A devaluation can multiply the mark-to-market on a cross-currency swap overnight. Direction matters: if the client is in-the-money, the bank has little exposure; if the bank is in-the-money, it has a lot.
2. **Wrong-way risk.** BIS defines *general* wrong-way risk as a counterparty's default probability being positively correlated with general market risk factors, and *specific* wrong-way risk as exposure to a counterparty being positively correlated with that counterparty's own default probability. Classic example: an emerging-market corporate that pays USD to the bank on a cross-currency swap. When its currency collapses, the bank's exposure jumps just as the client weakens.

**Settlement (principal) risk.** On FX deals, the bank can pay out one currency and not receive the other, losing the full amount (the "Herstatt" risk). Payment-versus-payment systems such as CLS are designed to remove this, but replacement cost and liquidity risk remain.

**Collateral (CSA).** Banks with each other usually margin daily. Corporates and sovereigns often trade with no CSA or a one-way CSA, so their derivative exposure is mostly unmargined. That's the realistic default for this book.

### A.1 Core corporate lending

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Bilateral term loan | Fixed amount, drawn early, repaid on a schedule (amortising) or at the end (bullet) | Funded: outstanding balance. Bullet loans keep full exposure to maturity | L |
| Revolving credit facility (RCF) | Line the client can draw, repay and redraw, typically for working capital | Drawn + 40% of undrawn. Clients draw hardest when stressed, so undrawn is real exposure | L |
| Commercial paper backstop | RCF that refinances maturing CP if the market shuts | Usually undrawn; gets fully drawn exactly when CP markets close. High stress sensitivity | M |
| Swingline | Very short (often same-day, up to ~5 days) sub-facility inside an RCF, often supporting CP | Small, short, but drawn in liquidity crunches | L |
| Overdraft / uncommitted line | On-demand borrowing on the operating account | Drawn balance; undrawn often cancellable (10% CCF) | L |
| Syndicated loan (participant) | Large loan split across a syndicate; each lender is severally liable for its own share | Bank's share only, drawn + CCF × undrawn. Agent role adds operational, not credit, exposure | L |
| Syndicated loan (arranger / underwriter) | Bank commits to the whole amount, then sells down to a target hold | Before sell-down, exposure is the full underwrite; if markets turn (bad news), the bank can be stuck holding more than planned | M |
| Bridge loan | Short-term loan to bridge to a bond, equity raise or asset sale, often for an acquisition | Full commitment until the takeout happens. Risk is that the takeout fails, leaving a large, short, often unsecured exposure | M |
| Acquisition / leveraged finance (TLA, TLB, capex facility) | Debt package funding an acquisition or LBO; TLA amortising (~6y), TLB bullet (~7y) | Funded, high leverage, covenant-dependent. Very sensitive to earnings misses and rate rises | M |
| Delayed-draw term loan | Committed term loan drawable later (e.g. for a planned acquisition) | Undrawn commitment until drawn, then funded | L |
| Sustainability-linked loan | Margin steps up or down on ESG KPIs | Same as underlying loan; ESG news affects pricing more than PD | L |
| Asset-based lending | Revolving line capped by a borrowing base of receivables and inventory | Drawn amount, limited by collateral; exposure shrinks if the borrowing base falls | M |
| Reserve-based lending | Oil and gas loan sized on proven reserves, redetermined periodically | Borrowing base moves with oil prices; a price shock can cut the base below drawn amounts | M |
| Holdco / share-backed (margin) loan | Loan to a holding company or founder secured on listed shares | Collateral value moves with the share price; gap risk on a sharp fall | M |

*News that moves these:* earnings and guidance, rating actions, M&A announcements, covenant breaches, refinancing success or failure, rate moves (floating-rate borrowers), commodity prices (RBL), equity crashes (share-backed).

### A.2 Specialised and structured lending

Basel treats these as "specialised lending": usually an SPV with few other assets, repaid mainly from the income of the financed asset.

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Project finance | Lender relies mainly on one project's revenues (power plant, mine, LNG terminal) for repayment and security | Funded, long-dated, limited or no recourse to sponsors. Construction delays, offtake contracts, regulation and political risk drive loss | H |
| Infrastructure / PPP | Project finance with a government counterparty or availability payments | As above, plus sovereign / sub-sovereign payment risk | H |
| Object finance (aircraft, ships, rail) | Loans for specific equipment, repaid from the asset's cash flows | Funded, secured; loss depends on collateral value (aircraft values, shipping rates) | M |
| Commodities finance | Short-term lending against inventories, reserves or receivables of exchange-traded commodities, repaid from sale proceeds | Funded, short, self-liquidating; commodity price and fraud (warehouse receipts) risk | M |
| Pre-export finance (PXF) | Loan to a commodity producer repaid from export contracts, often to named offtakers | Funded; risk shifts towards the offtaker and export flows. Sensitive to export bans and sanctions | M |
| Prepayment finance | Bank funds a trader who prepays a producer for future deliveries | Exposure to the producer's delivery and the trader | M |
| ECA-covered buyer credit | Loan to an overseas buyer of exports, guaranteed by an export credit agency (e.g. UKEF, Euler Hermes, US EXIM) | Covered portion shifts to the ECA's sovereign risk; uncovered portion stays on the borrower | M |
| Commercial real estate | Loans against income-producing property | Funded, secured; rates, vacancy and valuations. (Basel handles under real estate rules) | M |

*News that moves these:* commodity price shocks, sanctions, export bans, natural disasters, regulatory changes, construction or operational outages, political unrest, ECA policy.

### A.3 Trade finance, guarantees and supply chain finance

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Import letter of credit (issuing) | Bank promises to pay the exporter against compliant documents on the importer's behalf | Contingent on the importer; 20% CCF while short-term and self-liquidating, funded once paid and not reimbursed | L |
| Export LC confirmation | Bank adds its own payment promise to another bank's LC | Exposure to the **issuing bank** and its country, not the exporter. Country risk channel | M |
| Documentary collection | Bank handles documents against payment or acceptance, without a payment promise | Minimal credit exposure (mostly operational) | L |
| Bankers' acceptance | Bank accepts a time draft, becoming the primary obligor | Direct credit substitute (100%) on the client | L |
| Financial guarantee / financial standby LC | Bank guarantees a client's debt or financial obligation | 100% CCF; pays out on client default, so equivalent to a loan | L |
| Performance, bid, advance-payment and warranty bonds | Guarantees tied to a contract (e.g. construction) | 50% CCF; triggered by non-performance rather than non-payment | L |
| Payables finance (reverse factoring) | Buyer-led programme; suppliers get early discounted payment on approved invoices, priced on the buyer's credit | Exposure to the **buyer** (anchor), not the suppliers. Large, often under-disclosed; buyer distress hits fast | M |
| Receivables discounting | Seller sells invoices to the bank at a discount | Exposure to the invoice debtors, with or without recourse to the seller | M |
| Factoring | As discounting, with the bank also managing collections | Exposure to the debtor portfolio, plus dilution and fraud risk | M |
| Forfaiting | Bank buys future payment obligations (usually negotiable instruments) without recourse | Exposure to the obligor or guaranteeing bank, often in an emerging market | M |
| Loan against receivables | Loan repaid from current or future receivables, usually secured by them | Funded; collateral is the receivables | L |
| Loan against inventory | Financing secured on goods held, pre-sold or unsold | Funded; collateral price and control risk | L |
| Pre-shipment finance | Loan to a seller to source or make goods before delivery, often backed by a purchase order or LC | Funded; performance risk until goods ship | L |
| Distributor finance | Funding for a manufacturer's distributors to hold goods until end customers pay | Exposure to many smaller distributors, often with manufacturer support | M |

*News that moves these:* sanctions and capital controls (can freeze LC payments), bank downgrades in the issuing country, buyer distress (payables finance), supply-chain disruptions, port closures, trade tariffs.

### A.4 Sovereign and public-sector

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Bilateral sovereign loan | Direct loan to a government or ministry of finance | Funded sovereign exposure; often in USD or EUR, so local devaluation weakens repayment capacity | L |
| Syndicated sovereign loan | Sovereign borrowing across a bank group | Bank's share; restructurings are collective | L |
| ECA-covered sovereign loan | Loan to a sovereign for an export contract, insured by an ECA | Covered share shifts to the ECA's home sovereign | M |
| Quasi-sovereign / state-owned enterprise loan | Loan to a state oil company, utility or development bank | Standalone credit plus implied state support; moves with both | M |
| Sub-sovereign loan | Loan to a state, province or city | Own credit, partly linked to the sovereign | M |
| Loans with multilateral guarantees | Loans partly guaranteed by the World Bank, MIGA or similar | Guaranteed part substitutes to the multilateral; rest stays on the borrower | M |
| Sovereign bonds held | Government bonds in the banking or trading book | Funded; price and default risk | L |
| Derivatives with sovereigns or central banks | Rate and currency hedges for debt management | Often unmargined, so large counterparty exposure; strong wrong-way risk on currency trades | H |

*News that moves these:* rating actions, elections, IMF programmes, devaluations, capital controls, sanctions, commodity prices for exporters, debt restructuring talk.

### A.5 Cash management and payments

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Intraday / daylight overdraft | Credit extended during the day to let payments go out before receipts arrive | Short-lived but large; stops being intraday if the client fails mid-day | M |
| Cash pooling (notional or physical) | Group accounts netted or swept across entities and countries | Exposure arises where one entity's overdraft is offset by another's deposits; depends on cross-guarantees and set-off enforceability | M |
| Commercial card programmes | Corporate and purchasing cards | Revolving unsecured exposure, small per client | L |

*News that moves these:* insolvency (intraday becomes overnight), capital controls (pool cash can't move across borders).

### A.6 Capital markets and securities financing

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Bond underwriting (firm commitment) | Bank buys a new issue and resells it | Short holding period; a market shock before placement leaves the bank holding bonds | M |
| NIF / RUF | Facility guaranteeing a client can issue short-term notes, with the bank buying unsold notes | 50% CCF | L |
| Corporate bonds held | Bonds bought for the banking or trading book | Funded; spread and default risk | L |
| Repo / reverse repo | Cash lent against securities (or vice versa) | Net of collateral; risk is that collateral falls just as the counterparty defaults | M |
| Securities lending | Bank lends securities against collateral | 100% CCF in the standardised approach; collateral-driven | M |
| Accelerated share repurchase (ASR) | Bank delivers shares upfront for a corporate buyback, settled over time | Counterparty exposure to the corporate; links directly to "buyback" news | H |

*News that moves these:* market dislocations, spread blow-outs, buyback announcements, collateral rating downgrades.

### A.7 Derivatives

Most corporate derivatives are hedges of the client's business or debt. Exposure = replacement cost (if the bank is in the money) + potential future exposure; see A.0.

**Interest rate**

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Interest rate swap (IRS) | Swap fixed for floating payments, commonly to hedge a floating-rate loan | MTM moves with rates. If the client pays fixed and rates fall, the bank is in the money, so exposure rises | M |
| Basis swap | Floating vs floating on different indices or tenors | Small MTM sensitivity | M |
| Cap / floor / collar | Option limiting a floating rate | Bank-sold cap: little credit exposure (client prepaid premium). Collars carry two-way exposure | M |
| Swaption | Option to enter a swap later | Exposure as for options, plus the swap if exercised | H |
| Forward rate agreement (FRA) | Locks a rate for a future period | Short-dated, small | L |
| Inflation swap | Swaps fixed for inflation-linked payments (utilities, infrastructure) | Long-dated, MTM moves with inflation expectations | H |

**Foreign exchange**

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| FX spot | Exchange of currencies, settling in ~2 days | Settlement (principal) risk only | L |
| FX forward | Fixed-rate exchange at a future date | MTM moves with the exchange rate; settlement risk at maturity | L |
| Non-deliverable forward (NDF) | Cash-settled forward (usually in USD) on restricted currencies (e.g. INR, BRL, KRW) | MTM exposure without principal exchange; capital controls and fixing disruptions matter | M |
| FX swap | Spot exchange plus reverse forward, short-dated funding tool | Mostly the forward leg's MTM; settlement risk on both legs | L |
| FX option | Right to exchange at a set rate; vanilla or barrier | Bank-sold options: low exposure. Bank-bought or structured: exposure | M |
| Structured FX (collars, TARFs) | Packaged options that reduce hedging cost; can leave clients with large losses on big moves | Big currency moves create big client losses, so bank exposure jumps and wrong-way risk rises | H |
| Cross-currency swap (CCS) | Exchange of principal in two currencies at the start, periodic interest in each, and principal back at maturity at the original rate; used to swap foreign-currency bond issuance back to home currency | Principal is exchanged at the original rate, so FX moves change MTM by large amounts; exposure can dwarf an IRS of the same notional. Strong wrong-way risk for EM clients who pay hard currency | M |

**Commodity**

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Commodity swap / forward | Fix the price of oil, gas, metals or agricultural goods (airlines hedging jet fuel, producers hedging output) | MTM moves with commodity prices; 18% supervisory factor (40% for electricity) | M |
| Commodity option / collar | Caps or floors on commodity prices | As for options; producers' collars gain exposure when prices rise | M |

**Credit**

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Credit default swap (bank buys protection) | Bank hedges a loan by buying protection on the borrower | Reduces exposure to the borrower, adds exposure to the protection seller. Correlation between the two matters | H |
| Credit default swap (bank sells protection) | Bank takes credit risk on a reference name | Credit exposure to the reference name, like a loan | H |
| Total return swap | One side pays the total return of an asset for a funding rate | Exposure to the counterparty and the reference asset | H |
| Credit-linked note | Note whose repayment depends on a reference credit | Funded exposure to issuer and reference credit | H |

**Equity**

| Product | What it is | How it creates exposure | Sim effort |
|---|---|---|---|
| Equity swap / TRS | Synthetic exposure to a share or index | 32% (single name) supervisory factor; high volatility | H |
| Equity collar on a strategic stake | Protects a large shareholder against a fall in a stake's value, often alongside a loan | Exposure linked to share price; specific wrong-way risk if the stake is in a related company | H |

*News that moves derivatives:* central bank decisions (IRS), devaluations and capital controls (FX, CCS, NDFs), commodity shocks (commodity swaps), rating actions and default events (CDS), equity crashes (equity derivatives). Because direction matters, the sim needs to know which side the bank is on for each trade.

### A.8 What each family needs in the data model

If a family makes v0, the `Facility` model needs roughly these extra fields:

| Family | Extra fields |
|---|---|
| Lending (A.1, A.2) | committed, drawn, CCF, amortisation, seniority, collateral type and value, covenants (optional), borrowing base (ABL, RBL) |
| Contingents (A.3, A.5, A.6) | face amount, CCF, expiry, beneficiary, issuing / confirming bank and its country |
| SCF (A.3) | anchor obligor, debtor list or concentration, recourse flag |
| Sovereign / guaranteed (A.4) | guarantor (ECA, multilateral) and covered share, for exposure substitution |
| Derivatives (A.7) | notional, underlying (rate index, FX pair, commodity, reference entity), bank direction (pay / receive, long / short), maturity, current MTM, CSA (none / one-way / two-way), and an SA-CCR-lite EAD = 1.4 × (max(MTM, 0) + notional × supervisory factor × √(maturity)) |

### A.9 Sources

- BIS, Basel Framework CRE20 *Standardised approach: individual exposures* (effective 1 Jan 2023): CCFs (CRE20.95 to 100) and specialised lending (CRE20.48 to 49). https://www.bis.org/committees/bcbs/basel-framework/81415/chapter-no-footnotes.pdf
- BIS, Basel Framework CRE52 *Standardised approach to counterparty credit risk (SA-CCR)*: alpha 1.4, RC + PFE, asset classes and supervisory factors (CRE52.1, CRE52.72). https://www.bis.org/committees/bcbs/basel-framework/81354/chapter-no-footnotes.pdf
- BIS, Basel consolidated guidelines on counterparty credit risk: wrong-way risk definitions. https://www.bis.org/committees/bcbs/basel-consolidated-guidelines/module/cri/40
- BCBS, *Supervisory guidance for managing risks associated with the settlement of FX transactions* (2013): principal risk and PvP. https://www.newyorkfed.org/medialibrary/Microsites/fmlg/files/2013_Basel_Committee_guidance_on_settlement_risk_in_FX_transactions.pdf
- Loan Market Association, *Guide to Syndicated Loans*: facility types (term, TLA / TLB, revolving, swingline, LC, ancillary) and syndicate mechanics. https://www.lma.eu.com/application/files/1614/7749/3386/LMA_Guide_to_Syndicated_Loans.pdf
- Global Supply Chain Finance Forum, *Standard Definitions for Techniques of Supply Chain Finance* (2016). https://ec.europa.eu/digital-building-blocks/sites/download/attachments/42356694/SCF%20Forum%20Supply%20Chain%20Definitions%20-%20Final%20March%202016.pdf?api=v2
- Reserve Bank of Australia, *OTC Derivatives Reforms and the Australian Cross-currency Swap Market* (Bulletin, June 2013): how cross-currency swaps work and who uses them. https://www.rba.gov.au/publications/bulletin/2013/jun/7.html
- Deutsche Bank Corporate Bank, *Lending offering*: an example of a global bank's corporate lending menu. https://corporatebank.db.com/solutions/corporate-bank-solutions/trade-finance/lending-offering

Product descriptions not covered by these sources (bridge loans, RBL, ABL, ASR, structured FX, project-level detail) are standard market practice, written from general knowledge; check them against a textbook or bank product pages before quoting them in the README.

---

## Appendix B: Sources for evals, logging, tracing and tooling (checked 2026-12-11)

- Pydantic Evals overview: works with any Python function, no dependency on Pydantic AI, YAML / JSON datasets, online evaluation. https://pydantic.dev/docs/ai/evals/
- Pydantic Evals built-in evaluators, including `LLMJudge`, `HasMatchingSpan`, `ConfusionMatrixEvaluator`, `PrecisionRecallEvaluator`. https://pydantic.dev/docs/ai/evals/evaluators/built-in/
- Pydantic Evals span-based evaluation: needs the Logfire SDK installed and configured; spans are captured locally. https://pydantic.dev/docs/ai/evals/evaluators/span-based/
- Logfire LangGraph integration: spans via the LangSmith SDK's OpenTelemetry bridge. https://pydantic.dev/docs/logfire/integrations/llms/langgraph/
- Logfire alternative backends: export to any OTLP backend, `send_to_logfire=False`. https://pydantic.dev/docs/logfire/how-to-guides/alternative-backends/
- Logfire structlog integration: `logfire.StructlogProcessor()` placed before the renderer. https://pydantic.dev/docs/logfire/integrations/logging/structlog/
- structlog framework integration: OpenTelemetry span processor example, `contextvars` binding. https://www.structlog.org/en/25.5.0/frameworks.html
- pydantic-settings: `settings_customise_sources`, `TomlConfigSettingsSource`, `env_prefix`, `env_nested_delimiter`, CLI support (`CliApp`, `cli_parse_args`; the CLI source is the top source by default). https://pydantic.dev/docs/validation/2.12/concepts/pydantic_settings/ and https://pydantic.dev/docs/validation/latest/api/pydantic_settings/
- Hatch with uv: hatch environments can use uv as installer (not used here, since uv owns environments). https://hatch.pypa.io/dev/how-to/environment/select-installer/
- uv can't get or set dynamic project versions, so version bumps go through hatch. https://pydevtools.com/handbook/how-to/how-to-add-dynamic-versioning-to-uv-projects/
- pytest-bdd 9.x: `scenarios()`, `given` / `when` / `then`, parsers, `target_fixture`, Scenario Outlines with multiple `Examples`, `datatable`, `bdd_features_base_dir`. https://pytest-bdd.readthedocs.io/en/latest/
- LangGraph time travel: replay re-executes nodes after the checkpoint; `update_state` forks. https://docs.langchain.com/oss/python/langgraph/use-time-travel
- Langfuse OpenTelemetry ingestion: `/api/public/otel`, HTTP / JSON and HTTP / protobuf, GenAI attribute mapping, propagate attributes to every span. https://langfuse.com/integrations/native/opentelemetry.md
- Langfuse LangGraph integration: `CallbackHandler` from `langfuse.langchain`. https://langfuse.com/integrations/frameworks/langgraph.md

---

## Appendix C: Event types, attributes and rule sketches

Direction shown is for the **named borrower** unless noted. "Our seniority" means the rule also reads our facilities. Every type has `status` (§4.3.4); attributes not stated in the text stay unknown.

### C.1 Capital structure and financial policy

| Type | Key attributes | Rule sketch |
|---|---|---|
| `share_buyback` | size % of market cap, size vs FCF, funding (cash / debt), leverage vs target | Debt-funded or above FCF: leverage −. Cash, under target: neutral |
| `special_dividend` | size vs FCF, funding | As buyback |
| `dividend_cut` | % cut, stated reason (conserve cash / distress) | Conserve cash: leverage + (small). Paired with distress: signal − |
| `debt_issuance` | amount vs EBITDA, use of proceeds (refinance / M&A / shareholder returns / capex), secured | Refinance: liquidity +. Shareholder returns: leverage −. Secured and ours unsecured: asset_quality − |
| `equity_raise` | amount, use of proceeds | Deleveraging: leverage +. Rescue raise: + but signals stress |
| `leveraged_recap` | new debt vs EBITDA | leverage − (strong) |
| `refinancing` | amount, maturity extension, coupon change, secured | liquidity +; secured priming over us: asset_quality − |
| `leverage_target_change` | old vs new target | Raised target: leverage − (financial policy) |

### C.2 M&A and portfolio

| Type | Key attributes | Rule sketch |
|---|---|---|
| `acquisition` | role (acquirer / target), funding mix, deal value vs EBITDA, relative credit quality | See §4.3.3 |
| `merger` | relative size, pro-forma leverage | Pro-forma leverage up: −; stronger partner: support + |
| `divestiture` | proceeds use (debt paydown / buyback), share of EBITDA sold | Paydown: leverage +. Buyback with proceeds and EBITDA lost: − |
| `spin_off` | share of EBITDA leaving, debt allocation | Debt left behind with less EBITDA: leverage − |
| `lbo_take_private` | role, pro-forma leverage | Target: leverage − (strong), change-of-control clauses checked |

### C.3 Operating performance

| Type | Key attributes | Rule sketch |
|---|---|---|
| `earnings_release` | revenue and EBITDA surprise %, vs consensus or vs prior year | cash_flow ± scaled by surprise |
| `guidance_change` | direction, size % | cash_flow ± |
| `contract_win_loss` | value vs revenue, duration | cash_flow ± |
| `customer_loss` | share of revenue | cash_flow − |

### C.4 Operational disruption

| Type | Key attributes | Rule sketch |
|---|---|---|
| `plant_outage` | share of capacity, expected duration, insured | cash_flow −; insured reduces magnitude |
| `industrial_accident` | casualties flag, liability estimate vs EBITDA | cash_flow −, governance_legal − |
| `cyberattack` | systems affected, duration, data breach flag | cash_flow −, governance_legal − |
| `product_recall` | cost vs EBITDA | cash_flow − |
| `strike` | share of workforce, duration | cash_flow − |
| `supply_disruption` | input affected, duration | cash_flow −; propagates to customers via the graph |

### C.5 Legal, regulatory and governance

| Type | Key attributes | Rule sketch |
|---|---|---|
| `litigation_outcome` | amount vs EBITDA, final or appealable, outcome (win / loss) | governance_legal ±; large loss: liquidity − |
| `regulatory_fine` | amount vs EBITDA | governance_legal − |
| `investigation_opened` | authority, subject (fraud, antitrust, bribery) | governance_legal − (fraud strongest) |
| `accounting_restatement` | scope, direction | governance_legal − |
| `auditor_resignation` | stated reason | governance_legal − (strong) |
| `management_change` | role (CEO, CFO), planned or abrupt | Abrupt CFO exit: governance_legal −. Planned: neutral |

### C.6 Distress and credit events (ISDA-anchored)

| Type | ISDA 2014 anchor | Key attributes | Rule sketch |
|---|---|---|---|
| `covenant_breach` | (precursor) | covenant, waiver obtained | No waiver: liquidity −, severity ≥ 4. Waiver: − smaller |
| `missed_payment` | Failure to Pay | amount, within grace period | Severity 5 for the obligor; cross-default check on its group |
| `distressed_exchange` | Restructuring | haircut %, maturity extension | Severity 5; asset_quality − |
| `bankruptcy_filing` | Bankruptcy | chapter / regime, DIP financing | Severity 5; LGD up via asset_quality |
| `acceleration` | Obligation Acceleration / Default | amount | Severity 5 |
| `emergency_revolver_draw` | (precursor) | share of facility drawn | liquidity −; EAD up on our revolver |
| `government_intervention` | Governmental Intervention | bail-in, nationalisation | Severity 5 for creditors bailed in; support + if creditors protected |

### C.7 Ratings (signals)

| Type | Key attributes | Rule sketch |
|---|---|---|
| `rating_action` | agency, notches, outlook / watch, fallen-angel flag | ± by notches; damped if a matching event was assessed recently; fallen angel: liquidity − (forced selling, higher funding cost) |

### C.8 Ownership and support

| Type | Key attributes | Rule sketch |
|---|---|---|
| `parent_support` | form (guarantee, equity injection, statement), strength | support + |
| `parent_withdrawal` | form, stated strategic status | support − |
| `nationalisation` | creditor treatment | support +, or − if creditors bailed in |
| `privatisation` | share sold, new owner credit quality | support − for a former government-related entity |
| `change_of_control` | acquirer credit quality, change-of-control clauses | ± on support; put options can hit liquidity |

### C.9 Macro and markets

| Type | Key attributes | Rule sketch |
|---|---|---|
| `policy_rate_change` | country, bps, surprise flag | Floating-rate borrowers in that currency: cash_flow − on hikes. Sovereign: fiscal − |
| `fx_move` | currency, % vs USD | Currency mismatch decides sign (§4.5) |
| `inflation_surprise` | country, pp vs expected | Cost-heavy borrowers: cash_flow − |
| `commodity_price_move` | commodity, % change | Producers +, heavy users −, commodity exporters' sovereigns ± |
| `growth_surprise` | country, pp vs expected | Domestic-revenue borrowers ± |

### C.10 Sovereign and political

Each type also tags an S&P sovereign pillar: institutional, economic, external, fiscal or monetary.

| Type | Pillar | Key attributes | Rule sketch |
|---|---|---|---|
| `sovereign_rating_action` | (signal) | notches, outlook | Sovereign ±; domestic borrowers ± small via country_transfer |
| `election_result` | institutional | policy direction, market reaction | Usually ± small; ambiguous items are fine as neutral |
| `civil_unrest` | institutional | scale, duration | country_transfer − for domestic operators |
| `capital_controls` | external, monetary | scope (outflows, dividends, debt service) | country_transfer − (strong) for borrowers paying us from that country |
| `sovereign_default` | fiscal, external | instrument, haircut | Sovereign severity 5; domestic banks and government-related entities − |
| `imf_programme` | external, fiscal | size, conditions | Short-term + for liquidity; conditions may hit domestic cash_flow |
| `fiscal_announcement` | fiscal | deficit change % GDP | Sovereign ± |
| `currency_peg_change` | monetary, external | devalue / float / repeg | As `fx_move`, with severity bump for disorderly exits |

### C.11 Trade, regulation and disasters

| Type | Key attributes | Rule sketch |
|---|---|---|
| `tariff` | imposing and target country, sectors, rate | Exporters into that market: cash_flow −; domestic competitors + |
| `export_ban` | product, country | Producers in that country: cash_flow − |
| `sanctions` | target (country, entity, sector), scope (asset freeze, SWIFT, debt) | country_transfer −; may make repayment to us illegal, flagged severity 5 for direct hits |
| `sector_regulation` | sector, cost vs EBITDA | cash_flow − or + |
| `natural_disaster` | country / region, share of assets affected, insured | cash_flow −, asset_quality − if collateral hit |
| `pandemic_or_health_shock` | regions, sectors | cash_flow − for exposed sectors |

### C.12 Sources (checked 2026-12-11)

- S&P Global Ratings, *How we rate nonfinancial corporate entities*: business risk (country risk, industry risk, competitive position) and financial risk (cash flow and leverage) form the anchor; modifiers for diversification, capital structure, financial policy, liquidity, and management and governance; group and government influence applied afterwards. https://www.spglobal.com/content/dam/spglobal/ratings/en/documents/pdfs/how-we-rate-nonfinancial-corporate-entities.pdf
- S&P sovereign methodology summary (UNDP credit ratings platform): five factors, institutional, economic, external, fiscal and monetary. https://www.undp.org/africa/credit-ratings-resource-platform/Methodologies/standard-and-poors
- Credit event definitions (Bankruptcy, Failure to Pay, Restructuring, Obligation Acceleration, Obligation Default, Repudiation / Moratorium, Governmental Intervention). https://en.wikipedia.org/wiki/Credit_event
- Harvard Law School Forum on Corporate Governance, *New ISDA 2014 Credit Derivatives Definitions*: Governmental Intervention as a new credit event for financials, asset package delivery, the SNS Bank background. https://corpgov.law.harvard.edu/2014/08/24/new-isda-2014-credit-derivatives-definitions/
