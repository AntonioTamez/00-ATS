---
title: 'Tracer: selection flow from a request to architecture.yaml'
type: 'feature'
ticket: '1'
created: '2026-11-27'
status: 'built'
baseline_revision: '96c1e65bbcb4a486442c0f7121798e18a04d4547'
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

**Problem:** The engine runs only the `probe` no-op flows. Its steps drop their results, a declined `confirm` advances like an accepted one, and nothing writes a charter. Error codes are bare literals with no registry. So nothing goes from a developer's request to a recorded architecture.

**Approach:** Add the `bootstrap` flow (slug `bootstrap`) and `/archshell:init`. The flow runs: `ask` for the request → `llm_task` extracting `archshell/drivers/v1` → deterministic provisional scoring of Clean vs. Clean + Screaming → `confirm` of the proposal → writing `.archshell/charter/base.yaml` and the rendered `architecture.yaml` through the `.archshell/txn.json` journal. Each step's result is kept in state for the steps after it. Add the core error-code registry and join every code to it.

## Boundaries & Constraints

**Always:**
- **State:** step results go in a new optional `results` field of `archshell/state/v1` (AD-11: an added optional field keeps the version). State without the field still loads.
- **Host contract:** the `llm_task` result stays `{"text": ...}` per `run.md`. The engine parses `text` as JSON before validating it against `drivers-v1.json`. A parse failure counts as `invalid_output` and uses the existing bounded retries.
- **Drivers schema:** closed, with `additionalProperties: false`. The drivers are `domain_complexity`, `scale`, `audit_needs`, `read_write_asymmetry`, `deployment_model`, `team_size`, `integrations`. Each is an enum that includes `unknown`. `modules` is a list of `{name, capabilities: [string]}` with ASCII PascalCase names, unique, at least one.
- **Scoring:** pure `domain` code, `Decimal` only, over two provisional cards held as domain data. Story 2.3 replaces those cards. The same drivers always give the same proposal.
- **Write order:** nothing is written before the proposal's `confirm` is `{"confirmed": true}` (FR-7). A decline ends in a `report` and writes nothing. Story 2.2 generalizes branching.
- **Journal:** render and validate both files first. Then record the planned writes and backups in `.archshell/txn.json`, write, and delete the journal. A journal present at the start refuses with `bootstrap_interrupted`; rollback arrives in 2.9.
- **`architecture.yaml` fields:** `language` (the single loaded language pack's `language`), `patterns`, `modules`, and `versions.core` and `versions.packs.<distribution>`. All are language-neutral except `language` (FR-11).
- **Unknown drivers:** every driver the request does not establish is recorded as `unknown` in `base.yaml`. The confirmed capabilities per module are stored there as the epic-3 backlog handoff.
- **Error registry:** one core list of codes. Every code that reaches `archshell/error/v1` is in it and has `error.<code>` entries in both `en` and `es`, which a test checks. New codes follow snake_case `<noun>_<problem>`.
- **Artifacts:** English and ASCII identifiers in `es` runs too (FR-12). Everything goes through the canonical emitter and normalizer.

**Never:**
- No change to `archshell/action/v1`, `submit/v1`, the `error/v1` shape, the `run.md` result shapes, the `probe`/`probe-report` flows, existing codes, golden bytes, or the import-linter contracts.
- No ADR or `ARCHITECTURE.md` (2.8), no records (2.9), no questions or override (2.5/2.6), no new-project check (2.7), no scaffold (epic 3).
- The core never imports `archshell_dotnet`. Pack versions come from `importlib.metadata` through the extension's distribution.
- Hook verdict codes stay outside the catalog registry (R11 accepted deviation).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Clear Clean + Screaming | request naming 3 business modules; drivers JSON with 3 modules | proposal Clean + Screaming; confirm true; `base.yaml` + `architecture.yaml` written; journal gone | none |
| Single-module request | drivers with 1 module | proposal Clean | none |
| Unestablished drivers | drivers JSON with `unknown` values | `base.yaml` records each as `unknown` | none |
| Declined proposal | confirm `{"confirmed": false}` | `report`; no file under `.archshell/charter/` and no `architecture.yaml` | none |
| Invalid drivers | `text` not JSON, or JSON failing the schema, 3 times | retried twice | `invalid_output` |
| Interrupted earlier run | `.archshell/txn.json` exists at `next` | nothing written | `bootstrap_interrupted` |
| No language pack | no `archshell.language_packs` entry point loads | nothing written | `language_pack_missing` |
| Spanish run | `--lang es`, Spanish request | ask/confirm/report text from `es`; YAML files English and byte-equal to the `en` run's | none |

</frozen-after-approval>

## Code Map

Work on `feat/2-1-selection-tracer` in `C:\git\arch-shell` from `96c1e65`. `<core>` = `archshell-core/archshell/`.

- `<core>domain/workflow.py:76,100,155,177,211,249,426,488` -- `Step`, `FLOWS`, `step_texts`, `build_action`, `CursorState`/`STATE_FIELDS` (:31; legacy read path pattern `PRE_CATALOG_STATE_FIELDS` :36), `pending_prompt` (static `step.text` today), `on_next`, `on_submit` (drops `submission.result`). Steps need: kept results, prompts built from earlier results, confirm-decline handling, and a terminal write effect returned to the shell (the domain stays pure).
- `<core>engine/cli.py:130,170,218` -- `cmd_next`/`cmd_submit` (slug = flow name), `validate` call. The file writes for the journal are executed here or in an adapter, never in the domain.
- `<core>adapters/output_schemas.py` -- schema id → `<core>schemas/<kind>-v<n>.json`, no registration. Add `drivers-v1.json`, `charter-v1.json` (base), `architecture-v1.json`.
- `<core>render/yaml_emit.py` `emit`/`Ordered`; `render/normalize.py` `to_bytes`; `adapters/files.py` `write_text`, `path_of`, `open_exclusive`; `adapters/yaml_read.py` -- reuse for writing and reading YAML.
- `<core>domain/layout.py:13,25,36,41` -- `TXN`, charter dir, gitignore, `DEFAULT_MAX_RETRIES`. Add constants for `architecture.yaml` and `charter/base.yaml`. `adapters/layout.py:34` `create_layout` is idempotent and has no caller yet; call it at bootstrap write.
- `<core>adapters/extensions.py` `language_packs()` -- contract check, duplicate-language refusal; `extension_error`, `incompatible_extension`, `duplicate_language` get catalog entries and join the registry.
- `<core>adapters/state_store.py:74,100,130,177` -- CAS writes, `ensure_prompt` writes the built prompt; reuse unchanged.
- `<core>__init__.py` `__version__` -- core pin. Pack: `archshell-dotnet` `DotnetPack.language="csharp"`.
- `<core>catalogs/en.yaml`, `es.yaml`; `tests/test_messages.py:301,326` -- parity and used-keys tests; the registry test sits beside them. The README code table (`README.md:191-205`) lists the same codes.
- `archshell-claude-code/commands/run.md` -- the loop to mirror in a new `commands/init.md` (feature fixed to `bootstrap`; engine through `${ARCHSHELL_ENGINE:-archshell-engine}`, passes `--lang`). `conformance/test_plugin_conformance.py` globs `commands/*.md`, so the new command is checked automatically.
- `archshell-core/tests/conftest.py:145-331` `ScriptedHost` -- needs scripted per-step replies (ask answer, llm_task JSON, confirm value); today the agent reply is fixed (:198) and the first option is always picked.
- `.github/workflows/ci.yml` -- three-OS matrix; add a bootstrap-flow step after the no-op step.

## Tasks & Acceptance

**Execution:**
- [x] `<core>domain/errors.py` -- the `ERROR_CODES` registry with existing protocol and extension codes plus `bootstrap_interrupted` and `language_pack_missing`; catalog entries in `en`/`es` -- one source for codes.
- [x] `archshell-core/tests/test_error_registry.py` -- every `code=` literal in `<core>` (hook verdicts excluded) is in the registry, and every registry code has `error.<code>` in both catalogs.
- [x] `<core>schemas/drivers-v1.json`, `charter-v1.json`, `architecture-v1.json` -- closed schemas.
- [x] `<core>domain/workflow.py` -- the `results` state field with a legacy read path, prompt built from prior results, decline → `report`, a terminal write effect, and the `bootstrap` flow plus catalog keys `flow.bootstrap.*`.
- [x] `<core>domain/scoring.py` -- provisional cards and `Decimal` scoring → proposal.
- [x] `<core>domain/charter.py` -- pure `base.yaml` content from request, drivers, and proposal; pure `architecture.yaml` derived from base plus version pins.
- [x] `<core>adapters/journal.py` -- `.archshell/txn.json` write-plan, backup, write, delete; refuse when present.
- [x] `<core>engine/cli.py` -- JSON-parse `llm_task` text for schema-bound steps; load the pack, pins, and journal on the write effect; map the new refusals to `error/v1`.
- [x] `archshell-claude-code/commands/init.md` -- `/archshell:init` loop for `bootstrap`.
- [x] `archshell-core/tests/conftest.py`, `tests/test_bootstrap_flow.py` -- scripted replies; one test per I/O row; `en`/`es` YAML byte equality and golden hashes with injected version pins.
- [x] `archshell-core/tests/test_scoring.py` -- table tests for both proposals and determinism.
- [x] `.github/workflows/ci.yml`, `README.md` -- CI step; document `/archshell:init`, the bootstrap flow, and the registry (README code table).

**Acceptance Criteria:**
- Given the scripted host on Windows, Linux, and macOS, when a clear Clean + Screaming request runs through `bootstrap`, then that proposal is confirmed, `base.yaml` and `architecture.yaml` are written with every unestablished driver `unknown`, and their bytes match the committed manifest.
- Given the full suite at baseline count, when the change is done, then pytest passes with no fewer tests, and `probe` golden hashes and the engine smoke step are unchanged.
- Given the conformance suite, when it scans `commands/init.md`, then it passes with no conformance-rule changes.

## Implementation Notes

- Results live in `CursorState.results`: `request`, `drivers`, `proposal` (scored once when the drivers are accepted, via `Step.derives`; the confirm text and the write read it, never re-score, FR-7), `confirmation`. `to_dict` writes `results` only when non-empty, so probe state bytes are unchanged; `from_dict` accepts it on every legacy shape and requires exactly the names kept before the cursor (else `invalid_state`).
- JSON parsing of the `llm_task` text is `cli.decode_json_text`, passed to `on_submit` as `decode=`; the domain applies schema plus `charter.drivers_problems` (unique, fully-matching PascalCase names) and keeps the parsed value.
- Decline handling applies only to a `confirm` with `on_decline` (bootstrap); probe's confirm still advances on any answer. A declinable confirm refuses a non-boolean `confirmed`, and a named `ask` refuses a blank answer, both with `invalid_message` (new keys `error.answer_not_text`, `error.confirmed_not_boolean`).
- The write effect is `Step.effect` on the `done` step (`charter.CharterWrite`); `cmd_submit` executes it (`write_charter`) under the lock before writing the new state, so a refused write leaves the confirm pending.
- `bootstrap_interrupted` is checked before the lock on every `next`/`submit` of a flow with effects, and again by the journal's exclusive create.
- Journal `.archshell/txn.json` (`archshell/txn/v1`): `{path, sha256, backup}` per write, backup is base64 of the previous bytes or null.
- Several installed language packs: the first by `language` is used (no code for ambiguity in this story).
- Registry keys `error.<code>` exist for every code; codes whose refusals render a more specific key (e.g. `invalid_message`) got a new descriptive `error.<code>` entry.
- Spanish row: base.yaml keeps the request verbatim, so byte equality is checked between an `es` and an `en` run of the same Spanish request.
- Version pins for the golden bytes are injected by `tests/pinned_engine.py` (patches `archshell.adapters.versions.pins`); `test_golden.py` now skips `bootstrap/` manifest lines as it skips `no-op/`.

## Plan Change Log

## Review Triage Log

Pass 1 (quick): high 0, medium 2, low 5, false 0, maybe-false 0.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | `parse_state_results` accepts a state missing the results its pending step reads | low | patch | Confirmed: only checks keys name earlier steps; a `confirm` state without `drivers` loads, then `_proposal_args` raises KeyError → `internal_error` instead of `invalid_state`. Reachable only by hand edit (guard-write blocks agents). Patch: keys must equal the earlier step names. |
| 2 | The confirmed proposal is re-scored at write time, not kept | medium | patch | Confirmed: `_charter_write` and `_proposal_args` call `scoring.propose(results["drivers"])`; the `proposal` key keeps only `{"confirmed": true}`. A card change (2.3) between issue and submit writes a proposal the developer never saw (FR-7). Patch: keep the scored proposal in results at drivers acceptance. |
| 3 | `create_layout` writes outside the journal before `journal.apply` | low | reject | Real only if a journal appears between the pre-lock check and the exclusive create; the per-feature lock serializes bootstrap runs, and the layout write is idempotent. Unlikely in everyday use; the fix needs a pre-write hook in the generic journal. Story 2.9 (rollback) should journal it. |
| 4 | Spanish matrix row's `report` text is untested | low | patch | Confirmed: `test_spanish_run_renders_es_and_writes_the_en_bytes` only runs the accept path. Patch: an `es` decline test. |
| 5 | Conformance action-protocol rules check only `run.md`, not `init.md` | medium | patch | Confirmed: those tests are pinned to `RUN = commands/run.md`; only two tests glob every command, so the two loops can drift. Patch: parametrize over both. |
| 6 | `archshell-task.md` description says it is used only by `/archshell:run` | low | patch | Confirmed; `init.md` launches the same agent. Patch: mention `/archshell:init`. |
| 7 | `ScriptedHost.engine` duplicates `engine_process`'s subprocess call | low | patch | Confirmed: a second `subprocess.run(..., timeout=60)`; a launch change would need two edits. Patch: reuse the helper. |

## Design Notes

Provisional scoring (replaced by 2.3/2.4): Clean + Screaming scores higher when `modules` has 2 or more entries, Clean otherwise. Ties break by card id in codepoint order. Both cards are fixed domain data, so the golden output depends only on the drivers.

`base.yaml` shape (sorted keys):

```yaml
schema: archshell/charter/v1
decision: automatic
drivers: {audit_needs: unknown, domain_complexity: medium, ...}
modules: [{name: Appointments, capabilities: [schedule appointments]}, ...]
patterns: [clean, screaming]
request: "<developer request, verbatim>"
```

## Verification

**Commands:**
- `uv run python -m pytest` (from `C:\git\arch-shell`) -- expected: all pass, count ≥ 699 passed.
- `uv run lint-imports --no-cache` -- expected: every contract kept.
- `uv run python -m archshell.engine next --feature probe` -- expected: `llm_task` at revision 1 (smoke unchanged).
- CI on the pushed branch (after the user approves the push) -- expected: green on ubuntu, windows, macos.
