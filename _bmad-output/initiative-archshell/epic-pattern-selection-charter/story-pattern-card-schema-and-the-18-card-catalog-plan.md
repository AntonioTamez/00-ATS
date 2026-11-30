---
title: 'Pattern card schema and the 18-card catalog'
type: 'feature'
ticket: '3'
created: '2026-11-29'
status: 'built'
baseline_revision: 'cf26ef10d871b7293760462acd55db668f30a2f4'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: ['{project-root}/_bmad-output/initiative-archshell/epic-pattern-selection-charter/story-pattern-card-schema-and-the-18-card-catalog-sources.md']
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The tracer's two cards are Python lambdas in `domain/scoring.py`; there is no card schema, no launch catalog, and no localized discriminator wording, so stories 2.4–2.6 have nothing to score or ask from.

**Approach:** Define `archshell/pattern-card/v1`, ship the 18 launch cards as YAML loaded by an adapter in codepoint order and handed to the domain as plain data, and add each discriminator's `en`/`es` text to the message catalogs.

## Boundaries & Constraints

**Always:** card files validate against the closed schema; `combines_with` and `excludes` are symmetric, name existing cards, never the card itself, and never the same target in both; weights are quoted decimals parsed to `Decimal`; the domain imports no YAML or JSON-schema code; existing bootstrap outputs stay byte-identical.

**Never:** real weighted scoring, thresholds, or the D3 policy (story 2.4); asking discriminators (2.5); custom card paths (FR-38); reading `02-ARQUITECTURA` at runtime; a new `error/v1` code for a broken shipped catalog (it is an engine defect, a typed `LookupError` like `CatalogError`).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Load | shipped `catalog/` | 18 cards, ordered by id in codepoint order | none |
| Bad card | a card fails the schema, or its file stem ≠ `id` | load refused naming file and JSON path | `CardCatalogError` |
| Dangling or one-sided link | `combines_with`/`excludes` names a missing card, or B does not list A back | load refused naming both cards | `CardCatalogError` |
| Missing wording | a discriminator has no `en` or no `es` entry | test fails naming the key | test only |
| Clear request | same scripted bootstrap as 2.1 | same Clean + Screaming proposal and bytes | none |

</frozen-after-approval>

## Code Map

Work on `feat/2-3-pattern-cards` in `C:\git\arch-shell` from the baseline. `<core>` = `archshell-core/archshell/`. Card content is distilled in the context file (sources table and decided excludes); use it, not the guides.

- `<core>domain/scoring.py:19-79` -- `Card` (lambda `score`), provisional `CARDS`, `Proposal`, `propose(drivers, cards=CARDS)` (sort `(-score, id)`). Callers: `domain/workflow.py:149-152,184`, `domain/charter.py:18,49,109,118`.
- `<core>adapters/output_schemas.py:21-52` -- `validate(schema_id, instance)` maps `archshell/pattern-card/v1` to `schemas/pattern-card-v1.json`; reuse.
- `<core>adapters/yaml_read.py:121,154` -- `read(path)`; refuses floats, so weights are quoted strings.
- `<core>adapters/catalogs.py:20,39-73` -- pattern to copy: package-relative path, typed `LookupError`, `@cache` load. `adapters/records.py:151` -- sorted directory listing, skip dot files.
- `<core>schemas/drivers-v1.json`, `domain/charter.py:28-36` `DRIVERS` -- the seven drivers and their values; weights may key only non-`unknown` values.
- `<core>schemas/charter-v1.json:43`, `architecture-v1.json:15` -- `patterns` enums `[clean, screaming]`; widen to the 17 pattern ids.
- `<core>catalogs/en.yaml`, `es.yaml` -- keys match `[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)+` (`domain/messages.py:97`), so `-` in card ids becomes `_`.
- `tests/test_messages.py:318-333` -- used-keys test scans only `flow.`/`error.` literals and fails on unused catalog keys; teach it that `discriminator.*` keys are used iff a card references them.
- `tests/test_scoring.py:80-83` -- asserts card patterns equal the charter enum; keep it, against loaded cards. `tests/test_bootstrap_flow.py:407` patches `propose(drivers, cards=...)`.
- Import-linter contracts in root `pyproject.toml:28-69`, enforced by `tests/test_boundaries.py:45` ("4 kept, 0 broken").
- Packaging: uv_build ships only `archshell/`; `archshell-core/catalog/` would miss the wheel.

## Tasks & Acceptance

**Execution:**
- [x] `<core>schemas/pattern-card-v1.json` -- closed schema (see Design Notes).
- [x] `<core>catalog/*.yaml` -- the 18 cards from the sources file.
- [x] `<core>adapters/pattern_cards.py` -- `load() -> tuple[scoring.Card, ...]`: sorted listing, `read`, `validate`, stem = id, link and symmetry checks, `Decimal` weights, `@cache`; `CardCatalogError(LookupError)`.
- [x] `<core>domain/scoring.py` -- `Card` becomes data (id, title, patterns, combines_with, excludes, discriminators, weights); provisional rule moves to a `provisional_score(card, drivers)` function, `clean-screaming` 1 when modules ≥ 2 else 0, `clean` 0.5, every other card 0; `propose(drivers, cards)` takes cards explicitly.
- [x] `<core>domain/workflow.py`, `engine/cli.py` -- the engine loads cards once and passes them to the derive that calls `propose`; domain stays pure.
- [x] `<core>schemas/charter-v1.json`, `architecture-v1.json` -- widen `patterns` to the 17 ids, sorted.
- [x] `<core>catalogs/en.yaml`, `es.yaml` -- `discriminator.<card>.<id>` plain-language questions, NFC.
- [x] `tests/test_pattern_cards.py` -- one test per matrix row on seeded bad catalogs in `tmp_path`, plus: 18 cards, codepoint order, every discriminator in both catalogs.
- [x] `tests/test_messages.py`, `test_scoring.py`, `test_bootstrap_flow.py` -- adapt as in the Code Map; existing assertions keep their meaning.
- [x] `archshell-core/README.md` -- document the card schema and `catalog/`.

**Acceptance Criteria:**
- Given the full suite at baseline count (787), when the change is done, then `uv run pytest` passes with no fewer tests and the golden and bootstrap byte manifests are unchanged.
- Given a built wheel, when its contents are listed, then all 18 `archshell/catalog/*.yaml` files are inside.

## Implementation Notes

- Derive builders now take `(value, cards)`; `workflow.on_submit(..., cards=())` passes them through. `engine/cli.py` loads `pattern_cards.load()` (cached per process) only when the pending step has `derives`, so other submits never read the catalog.
- `scoring.propose(drivers, cards, score=provisional_score)`: the scorer stays injectable so the Decimal-type and tie tests keep their meaning; 2.4 can swap the rule.
- `Card.weights` is a read-only `MappingProxyType` of `Decimal`; `Card` is therefore not hashable (nothing hashes it).
- Beyond the schema, the loader checks: stem = id, sorted `patterns`/`combines_with`/`excludes`, unique discriminator ids that form a valid message key, weights in -1..1 with no surrounding whitespace (a JSON-schema `$` lets a trailing newline through), links existing/non-self/symmetric/not in both lists.
- Weights were authored from the sources table's driver leanings (H/L); they are not used by scoring until 2.4. `mvc-mvvm` has `weights: {}` ("mostly orthogonal").
- `combines_with` = symmetric union of the sources table; no pair overlapped the decided excludes.
- `test_release_check.py` wheel test now also asserts the 18 card files and `pattern-card-v1.json` are in the wheel.

## Plan Change Log

## Review Triage Log

Pass 1 (quick): high 0, medium 0, low 5, false 0, maybe-false 0. Patched 2, rejected 3.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | `pattern_cards._check_card`: weight with trailing whitespace refused with the range message | low | reject | Real (schema `$` allows a trailing `\n`), but only a hand-edited shipped card can reach it, and the fix adds a branch. |
| 2 | `cli.cmd_submit` loads cards before `on_submit` checks the submission, so a broken catalog masks stale-id refusals | low | reject | Only a broken shipped catalog triggers it; `test_pattern_cards` pins the shipped catalog valid, so users cannot reach it. |
| 3 | `workflow.on_submit(cards=())` default reaches `propose` and raises `ValueError` | low | reject | No caller reaches a derives step without cards (only `cmd_submit`, which passes them); making it required changes every caller. |
| 4 | README and card-schema `description` omit the message-key and weight-range/whitespace loader checks | low | patch | Both lists confirmed missing those checks; text-only fix. |
| 5 | One-sided-link test does not assert file and JSON path | low | patch | Every other refusal test asserts them; adding the assertions is a direct fix. |

## Design Notes

Location: `archshell-core/archshell/catalog/` (the spine draws `catalog/` beside the package, but only `archshell/` ships, as `schemas/` does). Combinations of three or more cards are valid when every pair combines and no pair excludes; 2.4 applies the rule.

```yaml
schema: archshell/pattern-card/v1
id: cqrs                       # kebab, = file stem
title: CQRS
patterns: [cqrs]               # sorted unique pattern ids
provenance: 02-ARQUITECTURA/CQRS
signals: [reads far exceed writes, ...]        # minItems 1, English authoring text
anti_signals: [simple CRUD, ...]
combines_with: [clean, ddd, event-sourcing]     # sorted card ids
excludes: []
discriminators:
  - {id: reads_differ, driver: read_write_asymmetry}   # key discriminator.cqrs.reads_differ
weights: {read_write_asymmetry: {read_heavy: "0.4", balanced: "-0.2"}}  # -1..1
```

## Verification

**Commands:**
- `uv run pytest` (repo root) -- expected: all pass, count ≥ 787.
- `uv run pytest -v archshell-core/tests/test_pattern_cards.py archshell-core/tests/test_scoring.py archshell-core/tests/test_bootstrap_flow.py` -- expected: pass.
- `uv build archshell-core` and list the wheel -- expected: 18 card files under `archshell/catalog/`.
