---
title: 'Discriminating questions and the top-two fallback'
type: 'feature'
ticket: '5'
created: '2026-12-03'
status: 'built'
baseline_revision: '326c2af4f5f8e5d3a21495873f86f781b0cfd593'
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

**Problem:** When FR-4 fails, the bootstrap flow ends in a `no_proposal` report that writes nothing. ArchShell never asks the questions FR-3 requires, and it never offers the FR-5 human choice.

**Approach:** After the `drivers` step, while FR-4 fails, ask about one `unknown` driver at a time, at most five times. Each question is about the driver that best separates the top two cards. Each answer re-scores the cards. When FR-4 holds, continue to the existing confirm. When the budget runs out, present the top two candidates with their tradeoffs. The developer picks one, and `base.yaml` records `decision: human`.

## Boundaries & Constraints

**Always:** questions arrive one at a time, in the request's language (EN/ES), as plain text from the message catalogs. Scoring and the choice of question stay deterministic and model-free (FR-2, NFR-4). There are never more than 5 questions per selection. A driver whose resolution cannot change the order of the top two is never asked about. Nothing is written before the developer confirms or chooses (FR-7).

**Decisions (user, 2026-12-03):**
- Each question is one multiple-choice `ask` per driver, offering its 3 values plus "not sure". The answer sets the driver directly. "Not sure" keeps it `unknown` and still counts as a question. The cards' yes/no `discriminator.*` texts are not used.
- A candidate's tradeoffs are derived from the scores: the known drivers whose values add weight to it, and those whose values take weight away. There is no new per-card content.
- When no unknown driver separates the top two and FR-4 still fails, the flow goes straight to the top-two choice. `no_proposal` is removed.

**Never:** no override path (story 2.6), no ADR or `ARCHITECTURE.md` rendering (2.8), no golden-set calibration (2.10/2.11), and no change to scores, thresholds or card weights.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Answers settle it | FR-4 fails; an answer makes FR-4 hold | Confirm step with the new proposal; `decision: automatic` | No error expected |
| No separating driver | FR-4 fails, no unknown driver separates the top two | Top-two choice at once, with fewer than 5 questions (possibly 0) | No error expected |
| Budget exhausted | 5 answers, FR-4 still fails | Human choice between the top two; the chosen one is written with `decision: human` | No error expected |
| Clear request | FR-4 holds after `drivers` | No question; behavior unchanged from 2.4/2.14 | No error expected |
| Invalid answer | An `ask` answer outside the offered options | Refused as `invalid_output`, no retries (R3) | Existing refusal path |
| Spanish request | `lang: es` | Questions, options and the choice are in Spanish; `base.yaml` is English | No error expected |

</frozen-after-approval>

## Code Map

Work on branch `feat/2-5-discriminating-questions` in `C:/Users/anton/orca/workspaces/arch-shell/arch-shell-ws` (already checked out at the baseline; do not commit, push, or touch the untracked `_bmad/` and `.atl/`). `<core>` = `archshell-core/archshell/`. Paths below are from the baseline.

- `<core>domain/workflow.py:191-232` `_BOOTSTRAP` -- `drivers` (derives `proposal` via `_score` `:182`, branches to `confirmation` when `scoring.is_automatic`) → `no_proposal` report → `confirmation` → `done` (`_charter_write`) → `override` report. Replace `no_proposal` with the question step and the human-choice step.
- `<core>domain/workflow.py:287-317` `flow_problems` -- forbids back-branches and branches past kept results. `parse_state_results` `:580-590` requires `results` to equal the names kept before the cursor. `on_submit` `:891-895` runs `derives(value, cards, policy)`. `next_step` `:330-342`.
- `<core>domain/workflow.py:88-105,393-419` -- `Step.text/header/options` are catalog keys, and `args` feeds only the main text. Options take no args today.
- `<core>domain/workflow.py:787-816` `human_result_errors` -- checks only that `{"answer": non-blank}` is present. A constrained answer must be checked here (R3: `invalid_output`, no retries).
- `<core>domain/actions.py:15-17,44-96` -- `ask` takes 2–4 options and a header of at most 12 characters.
- `<core>domain/scoring.py` -- `rank` `:163`, `combination` `:192`, `critical_drivers` `:214-234` (pattern for re-ranking per enum value), `propose` `:237`, `Proposal`/`as_result`/`from_result` `:83-136` (the kept result drops `scores`). Reuse these and do not change their formulas.
- `<core>domain/charter.py:28-49,109-120` -- `DRIVERS` (each driver has 3 values plus `unknown`), `AUTOMATIC`, `CharterWrite`, `base_document`. Add a human decision.
- `<core>schemas/charter-v1.json:9,57` -- `decision` enum `["automatic"]`.
- `<core>catalogs/en.yaml:19-30,71-90`, `es.yaml` -- `flow.bootstrap.*` and the `discriminator.*` wording.
- `<core>engine/cli.py:209-218,325-345` -- writes `base.yaml`; passes cards and policy only to steps with derives.
- `archshell-claude-code/commands/run.md:66-80` -- how the host renders `ask` (free text allowed).
- Tests: `tests/test_bootstrap_flow.py` (`scripted`, `InProcess`, `ONE_MODULE`, `CRITICAL_TEAM_SIZE`, the no-proposal tests at `:178-218`), `tests/test_workflow.py`, `tests/test_human_results.py`, `tests/test_scoring.py`, `tests/test_messages.py:305-342` (catalog parity, unused keys, action limits), `tests/golden/manifest.sha256`, `tests/conftest.py:230` (`ScriptedHost` answers `options[0]` once its scripted answers run out).
- Docs: `archshell-core/README.md:59-79`, root `README.md:134,187,346,348`, `archshell-claude-code/commands/init.md:6`.

## Tasks & Acceptance

**Execution:**
- [x] `<core>domain/scoring.py` -- `separating_driver(drivers, cards, enums, scorer)` returns the unknown driver that best separates the top two, or `None`. Also add `top_two` and per-candidate tradeoffs: the drivers in favor and against, each with its weight sign. Pure, deterministic, `Decimal` only.
- [x] `<core>domain/workflow.py` -- a repeatable `ask` step (`questions`) whose kept result is an append-only list of answers, plus the human-choice step; dynamic, validated options; flow checks updated for the self-repeat.
- [x] `<core>domain/charter.py`, `<core>schemas/charter-v1.json`, `<core>engine/cli.py` -- `HUMAN` decision carried by `CharterWrite` into `base.yaml`.
- [x] `<core>catalogs/en.yaml`, `es.yaml` -- one plain-language question per driver (7), a label per driver value, "not sure", the choice text and the favors/against wording. Delete `flow.bootstrap.no_proposal`.
- [x] Tests -- matrix rows, `separating_driver` table tests, the self-repeat flow rule, the five-question cap, constrained-answer refusal, Spanish run; replace the no-proposal tests; regenerate golden bytes only where output legitimately changes.
- [x] Docs listed in the Code Map, plus `run.md` if `ask` rendering changes.

**Acceptance Criteria:**
- Given a scripted unclear request, when the bootstrap flow runs, then every question it asks is about a separating driver, and there are never more than five.
- Given the budget runs out, when the developer picks one of the two candidates, then `base.yaml` records that candidate's patterns with `decision: human`.
- Given the baseline suite, when the change is done, then `uv run pytest` passes with no fewer tests and `uv run lint-imports --no-cache` keeps every contract.

## Implementation Notes

- **Separating rule = spread AND order flip.** The frozen "Always" says a driver whose resolution cannot change the order of the top two is never asked; the Design Note equates that with spread 0. Both are applied: a driver is eligible only when its spread is > 0 *and* some value puts B before A (`rank` order, tie by id). Largest spread wins, tie by driver name. Already-asked drivers ("not sure" included) are excluded, so no driver is asked twice.
- **Top two = top card + best card left out of its combination** (the card the FR-4 margin is measured against), falling back to the second-ranked card when the combination leaves none out. Using the raw second-ranked card would offer e.g. "Clean + Screaming" vs "Screaming + Clean".
- **Tradeoffs are on the candidate's head card** (the card whose score ranked it), not summed over the combination.
- **Flow layout and state rule.** Steps: request → drivers → questions (repeating) → choice → done(human) → confirmation → done(automatic) → override. No linear order lets every path avoid skipping a result-keeping step, so the "no branch past a step that keeps a result" rule was replaced: `parse_state_results` now accepts exactly the name sets kept along some path from the first step to the cursor (`workflow.kept_name_sets`), which equals the old rule for flows that satisfied it. `flow_problems` allows a self-branch only for a `repeats` step (which must be named and non-terminal) and rejects `choices` on non-`ask` steps.
- **Generic mechanics.** `Step.choices` (dynamic `(label Message, kept value)` options; answer must equal a label as issued in the state's language, else `invalid_output` / `error.answer_not_an_option`, no retry), `Step.repeats`, Message-valued args rendered recursively, and derive builders now receive the results so far (`(results, cards, policy)`) instead of the step's value. Each scoring step derives `proposal` and `selection` (`{"next": "confirmation" | "questions" | "choice", ...}`) and branches on `selection`.
- **Budget cap on the shipped catalog** never binds in practice (after 5 answers no separating driver is left on the paths found), so the cap is proven on synthetic cards (`test_no_more_than_five_questions_even_when_more_would_separate`).
- Golden bytes unchanged (the clear request still writes `decision: automatic`).

## Plan Change Log

## Review Triage Log

Pass 1 (quick lens): high 0, medium 1, low 3, false 0, maybe-false 0.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | Bootstrap state saved by the pre-2.5 engine (at the confirm or done) no longer loads: indices shifted and `selection` is now required | low | rejected | Real, but only hits a pre-release user who upgrades mid-bootstrap; the fix is a migration (new complexity). 2.4 accepted the same documented behavior change; list it under the PR's Behavior changes. |
| 2 | Hand-crafted state at `questions`/`choice` with a mismatched `selection` raises `KeyError` (`internal_error`), not `invalid_state` | low | rejected | Cursor state is engine-written and gitignored; only a hand edit reaches it, and it fails loudly. A fix needs new guards. |
| 3 | The two choice candidates can share patterns or a title (`top_two` fallback; `clean-screaming` title equals the `clean`+`screaming` combination); `on_submit` then resolves to the first label | medium | patch | Unreachable on the shipped catalog (the reviewer enumerated 16,384 driver states), but a 2.11 weight recalibration could reach it, and the wrong candidate would be recorded silently. Patch: `candidates` raises on duplicates, with a test. |
| 4 | No test checks the `choice` step's built options against the `ask` limits | low | patch | `test_probe_questions_carry_engine_header_and_options` skips steps with `choices`; add a choice-step limits test. |

## Design Notes

**Self-repeating step instead of back-branches.** A step may name itself as its target while a predicate holds. Its kept result is a list that grows by one answer per pass, so `parse_state_results` keeps exactly the names before the cursor. Five unrolled steps would break the "no branch past kept results" rule when the questions end early.

**Separating driver.** Take the current top two cards A and B. For each `unknown` driver, re-score with each of its non-`unknown` values, then compute the spread of `score(A) - score(B)` (max minus min). Pick the largest spread, with ties broken by driver name. A spread of 0 means the driver does not separate the two and is never asked about.

**Candidate.** A candidate is a top-ranked card plus its combination, built with the existing greedy rule with that card at the head.

## Verification

**Commands:**
- `uv run pytest` -- expected: all pass, count ≥ 847 passed / 2 skipped.
- `uv run lint-imports --no-cache` -- expected: 4 contracts kept.
