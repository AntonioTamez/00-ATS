---
title: 'Close the three low epic-1 findings: config reads, issued() languages, nested .archshell guard'
type: 'bugfix'
ticket: ''
created: '2026-11-20'
status: 'built'
baseline_revision: '6872d5d31659adb95528a37cb9ad35ef6cbd53ec'
route: 'oneshot'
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

**Problem:** Three low findings from the epic-platform-baseline retro and the R4 review remain in deferred-work.md:
- **R10:** `submit` loads `config.yaml` on every call (`engine/cli.py:199`), so an invalid config stops a flow at an `ask`/`confirm`/`instruct_agent` step that never uses `max_retries`.
- **R12:** `issued()` returns the stored English action but re-renders Spanish from the current catalog (`domain/workflow.py:234-238`), so after a catalog change a repeated `next` differs between languages.
- **Nested root:** guard-write protects only a path whose first segment is `.archshell` (`domain/hooks.py:154-156`). A nested `sub/.archshell/` (another engine root, which a `next` run from `sub/` writes to) is open to agent writes.

**Approach:**
- `submit` reads the config only when the pending step has an output schema.
- `issued()` renders the host's texts from the current catalog in every language alike. The stored action stays the English record.
- guard-write blocks any path with an `.archshell` segment, matched case-insensitively as before.

Decision (user, 2026-11-20): fix all three now.

Constraints:
- An `llm_task` submit with an invalid config is still refused with `invalid_config`, and the state is unchanged.
- Names that only contain `archshell` (`src/archshell/`, `.archshell-notes.md`) stay writable.
- No state format, error code, or action schema change.

</frozen-after-approval>

## Implementation Notes

Oneshot on `fix/epic1-low-findings` from `6872d5d`. Risk is high because guard-write is a guard (item 2); the change only widens what it blocks.

- R10: `cmd_submit` drops the up-front `_load_config_or_refuse`; under the lock it loads the config only when `state.pending_step.output_schema` (a new `CursorState.pending_step` property) is set and the state has not ended. Otherwise `on_submit` uses its default `max_retries`, which no step without a schema reads.
- R12: `issued()` always applies `step_texts(..., self.lang, render)`; for an English state that equals the stored action until a catalog changes.
- Nested root: `is_protected` checks every segment (the last one included, so a write to a path named `.archshell` stays blocked).
- Tests, all RED before the fix: an `ask` submit with an invalid config advances; guard-write blocks `sub/.archshell/state/probe.yaml` and `a/b/.ARCHSHELL/x`; an `en` state's `issued()` follows a changed catalog. Regression pins that passed before and still pass: an `llm_task` submit with an invalid config is still refused with the state unchanged; `src/archshell/x.py` and `docs/.archshell-notes.md` are allowed; `es` still re-renders.
- README: config read, `invalid_config` row, guard-write row, and the catalog-change note.
- Windows: 696 passed, 2 skipped; import-linter 4 kept.

## Review Triage Log

Pass 1 (quick): high 0, medium 1, low 6, false 0, maybe-false 0. All seven patched.

| # | Finding | Verdict | Evidence / action |
|---|---------|---------|-------------------|
| 1 | README language paragraph still says a repeated `next` is "exactly as it was issued" | medium | Patched: the language is fixed at issue time; the wording follows the current catalog. |
| 2 | `CursorState` docstring says "exactly as first issued" | low | Patched. |
| 3 | `on_next` docstring says "exactly as it was issued" | low | Patched. |
| 4 | `issued()` and `pending_prompt()` still spell `FLOWS[self.flow][self.step]` | low | Patched: both use `pending_step`. |
| 5 | `_load_config_or_refuse` docstring omits a submit without a schema | low | Patched. |
| 6 | No nested test for a last `.archshell` segment or the `_key` forms | low | Patched: `sub/.archshell` and `sub/.archshell./x` added. |
| 7 | A submit with no state and an invalid config now answers `no_pending_action`, unpinned | low | Patched: `test_submit_with_no_state_is_no_pending_action_even_with_an_invalid_config`; the README rows already say the config is read only for a pending `llm_task`. |

After patches: 699 passed, 2 skipped; import-linter 4 kept. One commit holds all three fixes: they share `cli.py`, `workflow.py`, `README.md`, and `test_protocol.py`.

## Verification

**Commands:**
- `uv run python -m pytest` (repo root) -- expected: all pass
- `uv run python -c "import sys; from importlinter.cli import lint_imports; sys.exit(lint_imports(no_cache=True))"` -- expected: all contracts kept
