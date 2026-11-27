---
title: 'End-to-end no-op flow on three OSes'
type: 'feature'
ticket: '13'
created: '2026-11-15'
status: 'built'
baseline_revision: '4a1d73be35bfc5a6de0a32ea0e4751090ba5e6ac'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Stories 1.1–1.12 each proved one piece of the platform alone. Nothing runs the whole contract at once, from the Claude Code plugin's side and on every CI OS. So the epic's "Done when" has no single proof.

**Approach:** Add a scripted no-op host. It follows the plugin's own `run.md` loop rules and its `hooks.json` command strings, and drives `archshell-engine` as a subprocess. The run covers all six action types, all three hooks, confirmation records, and both catalogs. A CI step runs it on Windows, Linux, and macOS, and it fills the conformance slot that was reserved for story 1.13.

## Boundaries & Constraints

**Always:**
- Drive the engine only through its public CLI (`python -m archshell.engine` subprocess), reading the hook commands from `archshell-claude-code/hooks/hooks.json` instead of copying them.
- Reuse `tests/conftest.py` helpers (`ENGINE`, `engine_process`, `run_engine`, `single_json_line`, `Project`, `tree`).
- Cover the full flow in `en` and `es`: `probe` (llm_task, ask, confirm, instruct_agent, done) plus `probe-report` (llm_task, report).
- Every engine-written file passes these checks: LF only, UTF-8 without BOM, NFC, and ASCII/English content in `es` runs.

**Never:**
- No change to `archshell/action/v1`, `submit/v1`, `error/v1`, `state/v1`, the record schema, `run.md` rules, or `hooks.json` command strings.
- No change to existing golden bytes or `manifest.sha256` lines. Add new entries only.
- Do not run real Claude Code or a real LLM in CI. The scripted host stands in for both.
- No pattern, charter, or template logic (epic boundary).
- Decision (user, 2026-11-15): the scripted host writes the confirmation records. After `done` it calls `append_record` twice for an existing flow name (`plan`) and validates both against `record-v1.json`. No engine path writes records, and `RECORD_FLOWS` and the record schema stay unchanged.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Full no-op, en | fresh project, `probe` then `probe-report` | six action types seen in order; `done` and `report` terminal; exit 0 | none |
| Full no-op, es | same with `--lang es` | ask/confirm/report texts from the `es` catalog; files English | none |
| Hooks | Claude Code PreToolUse/PostToolUse/Stop payloads, using the hooks.json commands | guard-write test `block` → `permissionDecision: deny` (exit 0); allow paths exit 0; check-edit and on-stop allow | engine unavailable → guard-write exits 2 (fail-closed); the other hooks do not |
| Stale/replay | resubmit an old revision; reuse a nonce | `archshell/error/v1` `stale_action` | flow continues from stored state |
| Invalid output | three invalid llm_task results | retried twice, then `invalid_output` | reported, not crashed |
| Record twice | same feature and flow written twice | second append keeps the first bytes; both validate against `record-v1.json` | none |

</frozen-after-approval>

## Code Map

Work on `feat/1-13-no-op-flow` in `C:\git\arch-shell` from `4a1d73b`. Paths are under `archshell-core/` unless stated.

- `archshell/domain/workflow.py:100-122` -- `FLOWS`: `probe` and `probe-report`. Only both together cover all six types (`done`/`report` both terminal). Don't add flows.
- `archshell/domain/workflow.py:437-452,491-510` -- `nonce_mismatch`, `invalid_source`, `stale_action`, `invalid_output` refusals to assert.
- `archshell/engine/cli.py:96-117` -- `next|submit --feature <slug> [--lang]`; hooks `guard-write|check-edit|on-stop --host claude-code`.
- `archshell-claude-code/commands/run.md:81-144` -- loop and per-type result shapes the host must mirror (`{"text"}`, `{"answer"}`/`{"confirmed"}` + `nonce` + `source:"human_ui"`, `{"status":"done"}`).
- `archshell-claude-code/hooks/hooks.json:4-38` -- commands with the `ARCHSHELL_ENGINE` override. Set that to the module form for Windows Smart App Control (README:207).
- `archshell/adapters/records.py:72` `append_record` -- no engine path calls it today (README:175). `domain/layout.py:45` `RECORD_FLOWS` has no `probe`, so the harness uses `plan`. Reuse `tests/test_records.py:62,193` patterns.
- `archshell/adapters/ids.py:12` -- ids and nonces are random, so the state files differ between runs. The cross-OS byte check covers only the bytes that don't depend on ids.
- Reuse: `tests/test_protocol.py:47` `submission_for`, `:76` `advance_to`; `tests/test_messages.py:28-71` `Engine`; `tests/test_hooks.py:205,262,273` payload builders. Lift them into `conftest.py` if they are shared, keeping the existing `None`-stripping difference.
- `conformance/test_plugin_conformance.py:7` and `conformance/README.md:16` -- "engine-interface (`human_ui`) run arrives with story 1.13".
- `.github/workflows/ci.yml:56-61` -- "engine smoke" step. Add the no-op step after it.
- `tests/golden/manifest.sha256` + `tests/test_golden.py` -- the existing cross-OS hash pattern.

## Tasks & Acceptance

**Execution:**
- [x] `archshell-core/tests/conftest.py` -- add a `ScriptedHost` that issues `next`, answers each type per `run.md`, runs the hook commands parsed from `hooks.json`, and records every action and written file. One harness for the no-op flow and conformance.
- [x] `archshell-core/tests/test_no_op_flow.py` -- one test per I/O matrix row, plus the file-invariant checks. Proves epic Done when 1–4.
- [x] `archshell-core/tests/conftest.py` (`ScriptedHost`) -- after `done`, append a `plan` record twice through `append_record`, then read both back and validate them against the schema. Proves Done when 4 in the same run.
- [x] `archshell-core/tests/golden/` -- a manifest of the id-independent engine output from the `es` no-op run (prompt files, record, report text), checked like `test_golden.py`. Proves byte identity across the three OSes.
- [x] `archshell-core/conformance/test_plugin_conformance.py`, `conformance/README.md` -- the engine-interface `human_ui` run via `ScriptedHost`. Fills the 1.13 slot.
- [x] `.github/workflows/ci.yml` -- a "no-op flow" step running `test_no_op_flow.py` and the conformance run on all three OSes, after engine smoke.
- [x] `README.md` -- document the no-op flow and how to run it locally.

**Acceptance Criteria:**
- Given a push, when CI runs on ubuntu, windows, and macos, then the no-op step, conformance, import-linter, golden, and the full pytest suite are green on all three.
- Given the baseline suite count, when the change is done, then `uv run python -m pytest` passes with no fewer tests and no skipped new tests.
- Given the `es` no-op run on any OS, when its id-independent outputs are hashed, then they match the committed manifest.

## Implementation Notes

- `ScriptedHost` (conftest) runs the literal `hooks.json` strings with `bash -c`; on Windows it skips the WSL `bash.exe` launchers and uses Git Bash found next to `git`. `ARCHSHELL_ENGINE=python -m archshell.engine` with the interpreter's directory prepended to `PATH`, so the override needs no quoting for paths with spaces.
- Hooks row: through the claude-code renderer a protected write is a deny at exit 0 (the Claude Code hook contract; renderer and `hooks.json` unchanged). The exit 2 of the row is the fail-closed path: with the engine unable to start, the guard-write command exits 2, while check-edit and on-stop exit non-2.
- Records are written by the host in `finish` after `done` (`confirmed_by: developer`, fixed `confirmed_at` so the bytes are stable across OSes); `probe-report` writes none.
- Golden: six `no-op/es/...` lines appended to `manifest.sha256`; `test_golden.py` now ignores the `no-op/` prefix and gained a sorted/unique manifest check.
- Only the Claude Code payload builders were lifted into conftest (`tool_payload`, `stop_payload`, used by `test_hooks.py`). `submission_for`/`advance_to`/`Engine` stayed in place: the host needs run.md result shapes (`{"confirmed"}`, `{"status"}`), which those helpers do not produce.

## Plan Change Log

- 2026-11-15, matrix audit (human-approved): the Hooks row said a test `block` exits 2. Through the claude-code renderer a protected write is a JSON `deny` at exit 0 (the Claude Code contract proven in 1.4); exit 2 is the fail-closed path when the engine cannot start. The row now states both. Code unchanged. KEEP: renderer and `hooks.json` untouched.

## Review Triage Log

Pass 1 (quick): high 0, medium 1, low 2, false 0, maybe-false 1.

| # | Finding | Verdict | Route | Evidence / action |
|---|---------|---------|-------|-------------------|
| 1 | `test_full_no_op_flow_en` terminal check accepts any refusal | low | patch | Confirmed: asserts only `code == 2` and the error schema; the engine returns `no_pending_action` (`workflow.py:346`). Patch: assert that code. |
| 2 | `test_hooks_from_hooks_json` log/tree checks are vacuous | low | patch | Confirmed: `2>>` in every `hooks.json` command creates the log even when it is empty; `ScriptedHost.hook` already asserts the tree is unchanged. Patch: assert the log holds the broken engine's error; drop the dead `all(...)` line. |
| 3 | `hook_commands` ignores `matcher`; last command per event wins | medium | patch | Confirmed in `conftest.py`: the dict comprehension overwrites per event, and `write` fires for any tool. A matcher or extra-hook change in a later epic would not break the run, so Design Notes' guarantee fails. Patch: one command per event, with its matcher checked in `write`. |
| 4 | Green on ubuntu/windows/macos unproven | maybe-false | settled at delivery | Only Windows ran locally. The claim is "unverified", not a defect; settled by `gh pr checks` after push (Verification). |

After patches: `uv run python -m pytest` 664 passed, 2 skipped (one earlier run hit a pre-existing flake in `test_records.py::test_concurrent_writers_get_distinct_seqs`, deferred); import-linter 4 kept; manifest diff additions only.

## Design Notes

"From the Claude Code plugin" means from the plugin's own contract files (`run.md` rules and the `hooks.json` strings), run by a scripted host. CI cannot run Claude Code or a model. The plugin's live behavior is the hand-run (hitl) checks of 1.1/1.3/1.4; those runs were not recorded when this plan was written (corrected 2026-11-17, retro finding S2); they were run and recorded on 2026-11-26 in the "Live run" sections of plans 1.1, 1.3, and 1.4. A literal parse of `hooks.json` keeps the test honest: change a hook command and the no-op run breaks.

## Verification

**Commands:**
- `uv run python -m pytest` (repo root) -- expected: all pass, count ≥ baseline
- `uv run python -m pytest archshell-core/tests/test_no_op_flow.py archshell-core/conformance -v` -- expected: all pass
- `uv run python -c "import sys; from importlinter.cli import lint_imports; sys.exit(lint_imports(no_cache=True))"` -- expected: all contracts kept
- `git diff 4a1d73b -- archshell-core/tests/golden/manifest.sha256` -- expected: only added lines
- `gh pr checks` after push -- expected: build green on ubuntu, windows, macos
