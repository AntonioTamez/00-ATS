---
title: 'Deterministic scoring and the D3 proposal policy'
type: 'feature'
ticket: '4'
created: '2026-11-30'
status: 'built'
baseline_revision: '46088d0c66c69cb19080f460ac37f11c8cde6379'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: ['{project-root}/_bmad-output/initiative-archshell/epic-pattern-selection-charter/story-pattern-card-schema-and-the-18-card-catalog-sources.md']
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Story 2.3 shipped 18 weighted cards, but `propose` still runs the 2.1 tracer rule (`provisional_score`) and always proposes its top card, so a weak or tied ranking is presented as a confident proposal.

**Approach:** Score every card from the drivers' weights with `Decimal`, resolve the proposed combination through `combines_with`/`excludes`, and apply the FR-4 policy (score ≥ 0.75, margin ≥ 0.15, no critical driver `unknown`, no `excludes` conflict) with shipped default thresholds that optional `config.yaml` fields override.

## Boundaries & Constraints

**Always:** pure `domain` scoring (AD-4), `Decimal` only, no float anywhere on the path; the same drivers give the same scores, ranking, and verdict on Windows, Linux, and macOS; a critical driver is an `unknown` driver for which some value of its enum changes the top candidate (PRD glossary, FR-4), computed by enumeration, so a non-changing `unknown` does not block; threshold overrides are optional `archshell/config/v1` fields (AD-11: an added optional field keeps the version), quoted decimal strings, validated; the proposal kept in state is the one shown and written (FR-7).

**Decision (score scale, user 2026-11-30):** a card's score is the sum of the weights its drivers' values match ÷ the sum of each weighted driver's largest positive weight, clamped to 0..1; an `unknown` driver adds 0; a card with no weights scores 0.

**Decision (FR-4 failed, user 2026-11-30):** when any criterion fails, the flow skips the `confirm` and ends in a `report` saying there is no confident proposal yet, writing nothing; story 2.5 replaces that branch with questions and the top-two choice.

**Decision (combinations, user 2026-11-30):** greedy combination: start from the top card; walk the rest in rank order and add each card that also reaches the min score and that every chosen card lists in `combines_with`; a card that reaches the min score but `excludes` a chosen card is the excludes conflict; the margin compares the top card with the best card left out of the combination. The 2.1 "≥ 2 modules" rule for Clean + Screaming is dropped; the weights alone decide.

**Never:** discriminating questions or the top-two fallback (2.5); override (2.6); changing card content beyond what the score formula needs; reading `02-ARQUITECTURA`; the model taking part in scoring (FR-2); a change to `action/v1`, `submit/v1`, `error/v1`, or the probe flows.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Clear proposal | drivers where one card/combination passes all four criteria | `confirm` of that proposal; on accept the charter is written with `decision: automatic` | none |
| Combination | two cards reach the min score and list each other in `combines_with` | one proposal whose patterns are the sorted union and title joins both | none |
| Low score | top score < min score, other criteria hold | no `confirm`; `report` with no confident proposal; nothing written | none |
| Small margin | top − runner-up < min margin, other criteria hold | no `confirm`; `report` with no confident proposal; nothing written | none |
| Critical unknown | an `unknown` driver some value of which changes the top candidate | no `confirm`; `report` with no confident proposal; nothing written | none |
| Non-critical unknown | an `unknown` driver no value of which changes the top candidate | proposal proceeds; driver stays `unknown` in `base.yaml` | none |
| Excludes conflict | a candidate that qualifies for the combination excludes a chosen card | no `confirm`; `report` with no confident proposal; nothing written | none |
| Config override | `config.yaml` sets `proposal_min_score`/`proposal_min_margin` | those values used instead of 0.75/0.15 | invalid value → existing `invalid_config` refusal |
| Determinism | same drivers, three OSes | identical scores, ranking, verdict | none |

</frozen-after-approval>

## Code Map

Work on `feat/2-4-scoring-proposal-policy` in `C:\git\arch-shell` from the baseline. `<core>` = `archshell-core/archshell/`.

- `<core>domain/scoring.py` -- `Card` (data, `weights: Mapping[str, Mapping[str, Decimal]]`), `Proposal(card, title, patterns, scores)`, `as_result`/`from_result`, `provisional_score`, `propose(drivers, cards, score=provisional_score)` (sort `(-score, id)`). Replace the scorer; keep `score=` injectable for the type and tie tests.
- `<core>domain/workflow.py:150-200` -- `_BOOTSTRAP`: the `drivers` step's `derives` builds `proposal`; `confirm` (`on_decline="override"`), `done` (`effect=_charter_write`), `report` named `override`. 2.2 branches by step name; reuse that for the FR-4-failed branch. `Step.derives` builders take `(value, cards)`; thresholds must reach them the same way cards do (`on_submit(..., cards=...)`, `workflow.py:833-868`).
- `<core>engine/cli.py:320-335` -- loads cards and `max_retries` only when the pending step has `derives`; load the thresholds there too via `_load_config_or_refuse` (`cli.py:270`).
- `<core>adapters/layout.py:22-74`, `<core>schemas/config-v1.json`, `<core>domain/layout.py` `default_config` -- `Config(max_retries)`; add the two optional fields; `yaml_read` refuses floats, so values are quoted strings parsed to `Decimal`. Do not change `default_config()` output (bootstrap bytes).
- `<core>domain/charter.py:38-49,109-118` -- `AUTOMATIC` decision, `base_document`; unchanged.
- `<core>domain/charter.py:28-36` `DRIVERS`, `<core>schemas/drivers-v1.json` -- the seven enums enumerated for the critical-driver check.
- `<core>catalog/*.yaml` -- 18 cards; weights authored in 2.3 from driver leanings.
- `tests/test_scoring.py`, `tests/test_bootstrap_flow.py:40-55` (`THREE_MODULES` has `domain_complexity: medium`, `audit_needs: basic`), `tests/pinned_engine.py`, golden manifest under `tests/golden/bootstrap/` -- scripted drivers may need values that pass FR-4; the bootstrap golden bytes change only if the written proposal changes.
- `.github/workflows/ci.yml` -- three-OS matrix already runs pytest.

## Tasks & Acceptance

**Execution:**
- [x] `<core>domain/scoring.py` -- weighted `score`, combination resolution, `Policy(min_score, min_margin)` with shipped defaults, critical-driver enumeration, a verdict naming each failed criterion; remove `provisional_score`.
- [x] `<core>schemas/config-v1.json`, `<core>adapters/layout.py` -- optional `proposal_min_score`, `proposal_min_margin` (quoted decimals, 0..1).
- [x] `<core>domain/workflow.py`, `<core>engine/cli.py` -- pass the policy to the derive; branch on the verdict: a failed verdict goes to a named `report` step; keep the shown proposal in state.
- [x] `<core>catalogs/en.yaml`, `es.yaml` -- `flow.bootstrap.no_proposal` text for the FR-4-failed report.
- [x] `tests/test_scoring.py` -- table tests: one row per FR-4 criterion failing alone, the non-critical-unknown row, ranking determinism, config override.
- [x] `tests/test_bootstrap_flow.py`, golden manifest -- adapt scripted drivers; regenerate golden bytes only where the proposal legitimately changes.
- [x] `archshell-core/README.md` -- document the score formula, the policy, and the config fields.

**Acceptance Criteria:**
- Given the full suite at baseline count, when the change is done, then `uv run pytest` passes with no fewer tests and `lint-imports` keeps every contract.
- Given CI on Windows, Linux, and macOS, when the scoring table tests run, then each OS gives the same ranking for the same drivers.

## Implementation Notes

- `scoring.propose(drivers, cards, enums, policy=DEFAULT_POLICY, score=score)`: `enums` is required (the workflow passes `charter.DRIVERS`; `scoring` cannot import `charter`, which imports `scoring`). Arithmetic runs in a fixed `decimal.Context(prec=28, ROUND_HALF_EVEN)`. `rank`, `combination`, `critical_drivers` are public helpers. An absent driver counts as `unknown`.
- Kept `proposal` gains `cards` and `failed`; `from_result` reads an older kept proposal (no `cards`/`failed`) as its one card, automatic.
- Branching on the verdict: new `Step.branch_on` (a result name the step keeps) lets `branches` read the derived `proposal`. The `drivers` step branches to `confirmation` when `scoring.is_automatic`; otherwise it falls through to the new `report` step `no_proposal`, placed right after it (the branch target must have no result-keeping step before it, so the failed report cannot sit after the named `confirmation`). `Step.kept_names()` now returns `()` for terminal steps (never submitted), so a branch may pass a named report. `flow_problems` reports a `branch_on` the step does not keep.
- Consequence: bootstrap step indices after `drivers` shift by one (confirm 2 -> 3). A bootstrap state file written by the previous engine mid-confirm now reads as `invalid_state`; the state is gitignored and reconstructible.
- `submit` loads `config.yaml` once when the pending step has an output schema or derives; the derive gets `Config.policy`. `default_config()` is unchanged, so bootstrap-written `config.yaml` bytes are unchanged.
- With the shipped weights, Clean + Screaming can never be an automatic proposal (Clean reaches 0.75 only at `domain_complexity: high`, where Clean, DDD, Onion combine and Screaming, left out, also scores 1 -> margin 0). The scripted bootstrap drivers became `domain_complexity: medium, audit_needs: basic, deployment_model: monolith, integrations: none, team_size: small` (scale and read/write left unknown, non-critical), proposing Modular Monolith + Screaming; the golden `bootstrap/base.yaml` and `bootstrap/architecture.yaml` hashes were regenerated for that.
- No driver assignment on the shipped catalog produces an `excludes` conflict (random search over full assignments found none); the excludes row is covered with synthetic cards in `test_scoring.py`.

## Plan Change Log

## Review Triage Log

Pass 1 (quick): high 0, medium 1, low 1, false 0, maybe-false 0. Patched 2.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | `scoring.combination`: a qualifying card is checked for `excludes` only against the cards chosen so far, so one that excludes a later-chosen card is missed | medium | patch | Traced: a=1 (combines c), b=0.8 (excludes c), c=0.79 (combines a) → b is left out with no conflict, c joins, result `('a','c')`, failed `()`. The decision says "excludes a chosen card"; fix: check left-out qualifying cards against the final chosen set. |
| 2 | `scoring.rank`: sort key `-pair[0]` negates under the process-wide `decimal` context | low | patch | `Decimal.__neg__` rounds with `getcontext()`; a low global precision can tie and reorder scores, contradicting the fixed `_CONTEXT`. The engine never changes the global context, but the fix is a direct correction (`_CONTEXT.minus`). |

## Design Notes

Order of evaluation, all `Decimal`: score every card → rank `(-score, id)` → build the combination greedily → verdict. The verdict lists every failed criterion (`score`, `margin`, `critical_unknown`, `excludes`), empty when the proposal is automatic. Critical-driver check: for each `unknown` driver, re-rank with each non-`unknown` value of its enum; if any value changes the top card, that driver is critical. Seven drivers × at most 3 values × 18 cards stays trivially cheap.

`Proposal` keeps the top card's id in `card` and gains the combined `cards`; `patterns` is the sorted union, `title` joins the card titles with ` + ` in rank order. `as_result` keeps `cards` too, so the confirm and the write read the proposal as it was shown.

## Verification

**Commands:**
- `uv run pytest` (from `C:\git\arch-shell`) -- expected: all pass, count ≥ baseline.
- `uv run pytest -v archshell-core/tests/test_scoring.py archshell-core/tests/test_bootstrap_flow.py` -- expected: pass.
- `uv run lint-imports --no-cache` -- expected: every contract kept.
