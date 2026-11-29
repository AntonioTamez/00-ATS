---
title: 'Branching flows and validated human answers (R3)'
type: 'feature'
ticket: '2'
created: '2026-11-28'
status: 'built'
baseline_revision: '04f35260639ed2a61049e87b7fdd86940bd80d1d'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Only a named `ask` and a `confirm` with `on_decline` get their results checked, and the check refuses as `invalid_message`. The probe confirm advances on `{}`, `"yes"`, or `{"confirmed": false}` (R3). Branching exists only as bootstrap's single `on_decline` jump, and the proposal's decline goes to a report, not to the override path that story 2.6 fills.

**Approach:** Give every step an optional branch on its result, chosen by step name. Check every `ask` result against `{"answer": string}` and every `confirm` result against `{"confirmed": bool}`. Refuse a mismatch at once as `invalid_output` with no retries. A declined confirm takes its declared branch; the bootstrap proposal declares `override`. A confirm that declares no branch ends in a `report` that writes nothing.

## Boundaries & Constraints

**Always:**
- **Shapes:** an ask result is exactly `{"answer": <non-blank string>}` and a confirm result is exactly `{"confirmed": <bool>}`. Extra keys, a non-object, or a wrong type are refused. A non-blank answer keeps 2.1's blank-answer rule.
- **Refusal:** `invalid_output`, with `errors` in the existing `error/v1` details shape. It uses no attempts and never re-issues the step. The action stays pending and the state is unchanged, so a corrected submit is accepted. The message names the expected shape (reuse `error.answer_not_text` / `error.confirmed_not_boolean`) and never mentions `max_retries`.
- **Branching:** a branch names a step of the same flow, and an unknown name fails at import (a flow well-formedness test). Kept results stay valid on reload: every step between a branch's source and its target is unnamed.
- **Override placeholder:** bootstrap's confirm declares `on_decline="override"`. `override` is a terminal `report` step that writes nothing and says the override arrives later (new keys `flow.bootstrap.override` in `en`/`es`). Story 2.6 replaces it.
- **Default decline:** a declined confirm with no declared branch ends in a generic `report` (`flow.declined`, `en`/`es`) that writes nothing. This includes probe's confirm.
- **Decision (user, 2026-11-28):** a non-object `result` such as `"yes"` stays `invalid_message` from `parse_submission`, because it's a malformed `submit/v1` envelope. Only an object whose shape is wrong becomes `invalid_output`. The epic's "mismatch → `invalid_output`" applies to object results.
- Accepted confirms and every existing happy path keep their action sequences, so golden hashes and the engine smoke step don't change.

**Never:**
- No change to `archshell/action/v1`, `submit/v1`, the `error/v1` shape, the `run.md`/`init.md` result shapes, `STATE_FIELDS` or the legacy state shapes, or the `llm_task` retry machinery. No new error code.
- No override questions or tradeoffs (2.6), no discriminating questions (2.5), no records (2.9).
- No schema checking through `Step.output_schema`, because that would switch on retries and config loading for human steps.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Proposal declined | bootstrap confirm `{"confirmed": false}` | `override` report; nothing under `.archshell/charter/`, no `architecture.yaml` | none |
| Undeclared decline | probe confirm `{"confirmed": false}` | generic declined `report`; flow ended; no file written | none |
| Accepted confirm | `{"confirmed": true}` | next step as today | none |
| Empty confirm | `{}` | action still pending, state unchanged | `invalid_output` |
| Bare string | `"yes"` to ask or confirm | refused by `parse_submission`, nothing advances | `invalid_message` (`error.field_not_object`, unchanged) |
| Wrong type | `{"confirmed": "no"}` | refused | `invalid_output` |
| Non-string answer | `{"answer": 3}` | refused | `invalid_output` |
| Extra key | `{"answer": "x", "n": 1}` | refused | `invalid_output` |
| Correct resubmit | a valid result after a refusal | accepted, `attempts` stays 0 | none |
| Spanish decline | `--lang es`, either decline | report text from `es` | none |

</frozen-after-approval>

## Code Map

Repo `C:\git\arch-shell`. Branch `feat/2-2-branching-flows` off `feat/2-1-selection-tracer` at `04f3526`; 2.1 is not merged yet, so this stacks on it. `<core>` = `archshell-core/archshell/`.

- `<core>domain/workflow.py:88-129` `Step`: add the branch field, which generalizes `on_decline` (keep `on_decline` as the confirm-decline declaration). `:163-224` `_BOOTSTRAP`/`FLOWS`: rename the decline target to `override` and add the generic declined report to flows whose confirm has no branch (probe). `:244` `step_index` reuse. `:666-676` `_answer_refusal`: replace it with an ungated shape check that returns `invalid_output`. `:679-737` `on_submit`: the order is stale → human → `output_schema` retry path (llm only) → shape check → keep → route (`:734-736`). `:462-472` `parse_state_results` is a positional-slice invariant; don't touch it, just keep the "unnamed steps between source and target" rule.
- `<core>domain/workflow.py:634` `_invalid_output` is llm-specific (`max_retries`). Add a sibling for human results. Don't widen this one.
- `<core>adapters/output_schemas.py` -- optional: `ask-result-v1.json`/`confirm-result-v1.json` validated outside `output_schema`. A plain-Python check is fine too.
- `<core>catalogs/en.yaml`, `es.yaml` `:19-28,39,58-59` -- new `flow.bootstrap.override` and `flow.declined`. Keep `bootstrap.declined` only if it stays used, otherwise remove it (used-keys test).
- `<core>domain/errors.py` -- no new code. `tests/test_error_registry.py:78` checks the README table against the registry.
- `README.md:87-120,181-189,213,322-344` -- engine protocol (submit example `{"answer":"yes"}` at `:114` is valid for ask only), bootstrap "Writes" (decline → override placeholder), the `invalid_output` row now covers ask/confirm, and `/archshell:init` "Declining writes nothing".
- Tests that break and must change:
  - `tests/test_workflow.py:38-42` `good()` returns `{}` for every action.
  - `tests/test_protocol.py:57-68` and `tests/test_messages.py:73-84` `submission_for` send `{"answer":"yes"}` to a confirm. Make them shape-correct per action type.
  - `test_protocol.py:540` `test_ask_result_content_is_not_schema_checked`: invert it.
  - `test_workflow.py:475` `test_validator_runs_only_for_llm_task_steps` holds if the check stays off `validate`.
  - `test_bootstrap_flow.py:354` now expects `invalid_output`.
  - `test_bootstrap_flow.py:174,277` decline tests: now `override`.
- `tests/conftest.py:149-260` `ScriptedHost` already submits strict shapes. `confirmations=[False]` drives declines. `test_bootstrap_flow.py:289-328` `InProcess` is reusable.
- Baseline: 758 tests collected.

## Tasks & Acceptance

**Execution:**
- [x] `<core>domain/workflow.py` -- step branch field, ungated ask/confirm shape check refusing `invalid_output` with no attempts, the declared-branch/default-report decline routing, the bootstrap `override` placeholder, and the probe default declined report -- the core of R3.
- [x] `<core>catalogs/en.yaml`, `es.yaml` -- `flow.bootstrap.override`, `flow.declined`; drop unused keys -- parity and used-keys tests.
- [x] `archshell-core/tests/test_workflow.py`, `test_protocol.py`, `test_messages.py` -- shape-correct helpers; invert `:540` -- keep the suite green on real shapes.
- [x] `archshell-core/tests/test_human_results.py` -- one test per I/O row (in-process and scripted host), a flow well-formedness test (branch targets exist, only unnamed steps in between), and a reload-after-refusal test -- the story's verify list.
- [x] `archshell-core/tests/test_bootstrap_flow.py` -- decline → `override`, `es` decline, `:354` → `invalid_output`.
- [x] `README.md` -- protocol, bootstrap flow, `invalid_output` row, `/archshell:init` -- docs match the behavior.

**Acceptance Criteria:**
- Given the full suite, when the change is done, then pytest passes with at least 758 tests plus the new ones, and the golden manifest and engine smoke step are unchanged.
- Given `uv run lint-imports --no-cache`, then every contract is kept.
- Given CI on the three-OS matrix, then the scripted-host bootstrap and no-op runs pass unchanged.

## Implementation Notes

- `Step.branches`: `(predicate, step name)` pairs over the kept value, first match wins, none means index + 1. `on_decline` stays as the confirm's decline declaration. `next_step()` routes: branches, then a declined confirm goes to `on_decline` or the generic `DECLINED` report, else + 1.
- `flow_problems()` + `_check_flows()` at import: unknown target, backward target, a step that keeps a result between source and target, a confirm with no `on_decline` and no `DECLINED`, `DECLINED` not right after a terminal step, duplicate names, `on_decline` on a non-confirm.
- `human_result_errors()` / `_invalid_human_result()`: `invalid_output`, `details` = `{error_count, errors}` (no `output_schema`), message `error.answer_not_text` / `error.confirmed_not_boolean`. No config read, no attempt. `_invalid_output` (llm) untouched.
- Catalogs: `flow.bootstrap.declined` removed; `flow.bootstrap.override` and `flow.declined` added (en/es).
- Verification: 788 passed, 2 skipped (was 758 collected); lint-imports 4 kept; smoke `next --feature probe` -> `llm_task` revision 1 (run in a temp dir); golden manifest diff empty.

## Plan Change Log

## Review Triage Log

Pass 1 (quick): high 0, medium 1, low 0, false 0, maybe-false 0.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | The refusal message blames a valid value for an extra-key result | medium | patch | Confirmed: `_HUMAN_RESULTS` fixes the message per step type, and `en.yaml:59-60` only state the value rule. So `{"answer": "x", "n": 1}` reads "answer must be non-blank text", breaking the frozen rule "the message names the expected shape" and README:117. Patch: reword both keys in `en`/`es` to name the exact shape; codes and keys unchanged. |

## Design Notes

The branch is a step's choice of its next step from its kept value: `""` means index + 1, and a name means that step. A confirm with `on_decline` maps `False` to it. A confirm without one maps `False` to the flow's generic declined report, which is added as an unnamed `report` step after the flow's terminal steps, so normal + 1 never reaches it. The shape check goes before keep/route and after `_check_human`, which keeps the nonce and source checks first.

## Verification

**Commands:**
- `uv run python -m pytest` (from `C:\git\arch-shell`) -- expected: all pass, count ≥ 758 plus the new tests.
- `uv run lint-imports --no-cache` -- expected: every contract kept.
- `uv run python -m archshell.engine next --feature probe` -- expected: `llm_task` at revision 1 (smoke unchanged).
- `git diff 04f3526 -- archshell-core/tests/golden/manifest.sha256` -- expected: empty.
