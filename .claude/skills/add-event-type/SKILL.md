---
name: add-event-type
description: Use when adding a new news event type (or a new family) to the credsim taxonomy, or moving an existing Appendix C type into v0. Puts the type in every place it must appear at once (attribute schema, generator distribution, rule and rule tests, text template, Appendix C row, eval cases) and runs the checks that prove nothing was missed. Also use when renaming or removing a type.
---

# Add a news event type

An event type lives in about eight places (intent.md §4.2 to §4.5, §9.2, Appendix C). Missing any one
breaks generation, extraction, ground truth or the eval, sometimes silently. Do them all in one change.

Before starting, read §4.3 (taxonomy, channels, status weights, rules) and the type's row in Appendix C
if it has one. Families and their Appendix C sections:

| Family key | App. C | Family key | App. C |
|---|---|---|---|
| `capital_structure` | C.1 | `ratings` | C.7 |
| `m_and_a` | C.2 | `ownership_support` | C.8 |
| `operating_performance` | C.3 | `macro_markets` | C.9 |
| `operational_disruption` | C.4 | `sovereign_political` | C.10 |
| `legal_governance` | C.5 | `trade_regulation_disaster` | C.11 |
| `distress_credit_event` | C.6 | `other` | none (always LLM judgement) |

Type keys are `snake_case`, unique across all families.

## Checklist (do every item)

### 1. Attribute schema: `src/credsim/domain/taxonomy.py`

Add a Pydantic model and register it in the discriminated union on `type`:

```python
class TariffAttributes(BaseModel):
    type: Literal["tariff"] = "tariff"
    imposing_country: str | None = None   # iso3
    target_country: str | None = None
    sectors: list[str] | None = None
    rate_pct: float | None = None
```

- Every attribute is optional (`None` = not stated in the text). The extractor must never be forced to guess.
- Use units in names (`_pct`, `_bps`, `_x_ebitda`) so templates and rules can't misread them.
- Map the type to its family in the family registry.
- The LLM extractor's structured output is built from this union, so it picks up the new type
  automatically (`LlmEventExtractor`, `agents/nodes/extract.py`). If `agents/prompts.py` lists types or
  gives examples, update that too and bump the extract `prompt_version`.

### 2. Generator distribution

In the generator's per-type distributions (§4.4, `src/credsim/adapters/news/simulated.py`), add one for
the new type:

- Realistic ranges for each attribute, plus which attributes are usually stated vs left unstated.
- Allowed statuses (§4.3.4) and plausible subjects (which entities, roles and parties).
- **An opposite-direction pair** where the type allows one (cash-funded vs debt-funded; win vs loss), so
  the eval can't be passed on keywords.
- Generation stays seeded and deterministic: draw only from the injected RNG.

### 3. The rule: the family's module in `src/credsim/domain/rules/`

```python
@rule("tariff")
def tariff(event: CreditEvent, obligor: ObligorContext) -> RuleOutcome:
    ...
```

- Return `ChannelEffect(channel, sign, magnitude, hits, code)` items, or `needs_judgement(reason)` when a
  required attribute is unknown or effects conflict. Never guess a missing attribute; use conservative
  defaults only where §4.3.3 allows.
- Rule codes are `UPPER_SNAKE`, start with a short type prefix, and say the mechanism:
  `TARIFF_EXPORTER_REVENUE_DOWN`. Codes are stable once released; they appear in rationales and the dashboard.
- Read **our facilities** from `obligor` when the effect depends on our seniority, currency or derivative side.
- Indirect hits (customers, competitors, the sovereign) come from the linkage graph via `expand`; the rule
  handles the obligor it's given, using its link type.
- ISDA credit events (§4.3.5) are severity 5 for the named obligor and trigger the group cross-default check.
- The rulebook is versioned: bump `rulebook@vN` when you add or change a rule.

### 4. Rule tests and rule card

- `tests/unit/rules/test_<type>.py`: table-driven, one row per branch of the rule, including each
  opposite-direction case, each `needs_judgement` path, and each status (`cancelled` reverses).
- A `features/rules/<type>.feature` Scenario Outline a credit person can read, with an `Examples:` row per
  case (steps shared from `tests/steps/`). It must never call a live model.
- Regenerate the rule cards: `uv run credsim rules cards` rewrites `docs/rule_cards.md` from the registry
  and the feature scenarios. Commit it; CI fails on a stale file.

### 5. Text template: `src/credsim/adapters/generation/templates.py`

- A template that states **every attribute in `stated` and none of the others**, and never states the
  impact on the lender (§4.5).
- At least two phrasings per status, so rumour, announced and completed read differently.
- Simulated items keep the `[SIMULATED]` label and name no real individuals (§4.6).
- The round-trip test (render, then extract) must cover the new type.

### 6. Appendix C row in `docs/intent.md`

Add or update the row in the family's table: type key, key attributes, rule sketch (and the ISDA anchor
or sovereign pillar column where that table has one). If the type is new to the taxonomy, also add it
to the examples in §4.3.2 when it's a common one.

### 7. Eval cases (§9.2)

Datasets live in `evals/datasets/`; a new version is a new file, never an edit.

- **Extraction set (`extraction_tricky_vN.yaml`):** add a few hand-written items with tricky wording for this type (rumour vs announced,
  the key attribute only implied, two events in one story).
- **Rules set (`rules_handlabelled_vN.yaml`, hand-labelled):** add scenarios for the type with `expected` left empty and
  `reviewed: false`. **Don't fill in the expected direction by running the rule.** That would make the
  rules set circular (§9.3a). Tell the developer the scenarios need a person with credit experience to label.
- The golden set (`analyst_golden_vN.jsonl`) is regenerated from the generator by seed; don't hand-edit
  it. Regenerating it means a new version file, which the run manifest records.

### 8. Recordings

Adding a type changes the extractor's schema, so the extract calls in the demo recording
(`runs/demo/demo-v0-seed42/`) no longer match: strict replay raises `REPLAY_INPUT_CHANGED` (tool schemas
changed). Say so in your summary. Re-recording needs a live API key and
costs money: leave it to the developer unless they asked you to do it.

## Checks that prove nothing was missed

Add (once) and keep green a completeness test, `tests/unit/test_taxonomy_complete.py`. Adapt the
registry names to whatever `domain/taxonomy.py`, `domain/rules/` and `templates.py` actually export:

```python
import re
from pathlib import Path

from credsim.adapters.generation import templates
from credsim.adapters.news import simulated
from credsim.domain import rules, taxonomy

TYPES = set(taxonomy.EVENT_TYPES) - {"other"}

def test_every_type_has_a_family() -> None:
    assert TYPES <= set(taxonomy.FAMILY_OF)

def test_every_type_has_a_rule() -> None:
    assert TYPES - set(rules.RULES) == set()

def test_every_type_has_a_template() -> None:
    assert TYPES - set(templates.TEMPLATES) == set()

def test_every_type_has_a_distribution() -> None:
    assert TYPES - set(simulated.DISTRIBUTIONS) == set()

def test_every_type_has_rule_tests() -> None:
    tested = {p.stem.removeprefix("test_") for p in Path("tests/unit/rules").glob("test_*.py")}
    assert TYPES - tested == set()

def test_every_type_has_a_rule_feature() -> None:
    featured = {p.stem for p in Path("features/rules").glob("*.feature")}
    assert TYPES - featured == set()

def test_every_type_is_in_appendix_c() -> None:
    text = Path("docs/intent.md").read_text()
    appendix = text[text.index("## Appendix C"):]
    documented = set(re.findall(r"^\| `([a-z_]+)` \|", appendix, flags=re.M))
    assert TYPES - documented == set()
```

Then run:

```bash
uv run pytest tests/unit/test_taxonomy_complete.py tests/unit/rules features/rules -x
uv run credsim rules cards && git diff --exit-code docs/rule_cards.md   # cards up to date
uv run pytest -k "round_trip or generator"      # render/extract round trip, seeded generation
uv run pyright && uv run ruff check .
uv run credsim generate --n 50 --seed 42 --out /tmp/check.jsonl   # template mode: no API calls
rg -c '"type": ?"<new_type>"' /tmp/check.jsonl                   # the new type actually gets generated
```

## Summary for the developer

End with: the type and family, the rule codes added, the rulebook and prompt versions you bumped,
the rules-set scenarios that still need a human label, and whether recordings need re-recording.
