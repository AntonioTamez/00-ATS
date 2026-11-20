---
title: 'A new next restarts the retries of an exhausted llm_task'
type: 'bugfix'
ticket: ''
created: '2026-11-17'
status: 'built'
baseline_revision: '567b2c3e36fbd08960d811f278181c4299197305'
route: 'oneshot'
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

**Problem:** After `max_retries` invalid `llm_task` results, `submit` refuses with `invalid_output` and the state stays at `attempts == max_retries` (`domain/workflow.py:505-506`). Every later `next` returns the same last retry, so a rerun gets one more shot at it with no fresh retries. The only other way out is editing the protected `config.yaml` (retro finding R2, epic-platform-baseline).

**Approach:** `next` on a state whose pending `llm_task` has used every retry (`attempts > 0` and `attempts >= max_retries`) re-issues the same step as a fresh first attempt: a new `action_id`, `revision` + 1, the step's original prompt, and `attempts` 0 with no errors. A rerun of `/archshell:run` is a human act, so it earns a new retry cycle. The agent's own loop still stops at `invalid_output`.

Decision (user, 2026-11-17): option 1, a new `next` restarts the retries.

Constraints:
- `next` loads `config.yaml` only when the state has `attempts > 0`, so an invalid config still never blocks a `next` that does not need it.
- Every other `next` stays idempotent: it returns the pending action and writes nothing.
- With `max_retries: 0` there is no retry to restart (`attempts` stays 0), so `next` keeps returning the pending action.
- No state format, error code, or action schema change.

</frozen-after-approval>

## Implementation Notes

Oneshot: about 25 lines in `domain/workflow.py` and `engine/cli.py`, plus tests and the README retry paragraph. Work on `fix/retry-after-exhaustion` in `C:\git\arch-shell` from `567b2c3`.

- `workflow.on_next` takes `max_retries`; when `state.attempts and state.attempts >= max_retries` it calls `issue(...)` for the same step at `revision + 1` with `attempts` 0 and no errors. `attempts == max_retries` also covers a last retry that is pending but unanswered; a `next` there is likewise a rerun and restarts it (any in-flight submit for it is then `stale_action`).
- `cli.cmd_next` loads the config only when `state.attempts` is non-zero.
- Tests: `test_next_after_exhausted_retries_restarts_them` (RED before; fresh id, revision +1, original prompt, state reset, idempotent again, a full new cycle, the old retry is stale); `test_valid_output_after_a_restart_advances`; `test_next_with_max_retries_zero_keeps_the_pending_action`; `test_next_ignores_an_invalid_config_when_no_retry_is_pending`. `test_no_op_flow.py::test_invalid_llm_output_is_retried_twice_then_reported` and `test_retries_exhausted_is_invalid_output_and_state_unchanged` pinned the old "next returns the last retry" and now pin the restart (the latter after review finding 7).
- README retry paragraph updated.
- Windows: 676 passed, 2 skipped; import-linter 4 kept.

## Review Triage Log

Pass 1 (quick): high 0, medium 2, low 7, false 0, maybe-false 0. Eight patched, one rejected.

| # | Finding | Verdict | Evidence / action |
|---|---------|---------|-------------------|
| 1 | README `next` row still says repeating `next` never writes | medium | Patched: names the restart exception. |
| 2 | README config and `invalid_config` rows say only `submit` reads the config | medium | Patched: `next` during a retry cycle too. |
| 3 | `adapters/layout.py` docstring says `next` never loads the schema library | low | Patched. |
| 4 | `_load_config_or_refuse` docstring says "submit-only" | low | Patched. |
| 5 | No test for an invalid config on `next` during a retry cycle | low | Patched: `test_next_during_a_retry_cycle_refuses_an_invalid_config` (refused, state unchanged, lock free). |
| 6 | Restart of an unanswered last retry not pinned | low | Patched: `test_next_restarts_an_unanswered_last_retry` (fresh action, old one stale, fresh one advances). |
| 7 | `test_retries_exhausted_...` lost its `next` assertion | low | Patched: asserts the restart revision. |
| 8 | `/archshell:ping` restarts an exhausted probe step | low | Rejected: ping is human-invoked like `/archshell:run`, so it is the same rerun the decision covers. |
| 9 | 102-character line in `on_next` | low | Patched: wrapped like the `issue(` call in `on_submit`. |

After patches: 678 passed, 2 skipped; import-linter 4 kept.

## Verification

**Commands:**
- `uv run python -m pytest` (repo root) -- expected: all pass
- `uv run python -c "import sys; from importlinter.cli import lint_imports; sys.exit(lint_imports(no_cache=True))"` -- expected: all contracts kept
