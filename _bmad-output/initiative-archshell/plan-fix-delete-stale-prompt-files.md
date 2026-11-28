---
title: 'Delete a prompt file once its action is no longer pending'
type: 'bugfix'
ticket: ''
created: '2026-11-17'
status: 'built'
baseline_revision: '39b649ae18140e9897d66c995c73f4d232719ea8'
route: 'oneshot'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Every `llm_task` (first attempt or retry) writes `.archshell/state/prompts/<action_id>.md`, and nothing ever deletes it, so the folder grows with every action and rerun (deferred-work entry from story 1.3).

**Approach:** When a command replaces the pending action, the engine deletes the previous action's prompt file once the new state is written. That covers an accepted submit, a retry, and a restart after exhausted retries. A failed delete never fails the command: the state is already committed, and the file is only left behind.

Decision (user, 2026-11-17): option 1, delete on advance.

Constraints:
- The pending action's prompt file always exists while it is pending (`ensure_prompt` is unchanged).
- The order is: new prompt, then state, then the old prompt's delete. A crash in between can only leave an old file behind, never lose the pending one.
- No state format, error code, or action schema change.

</frozen-after-approval>

## Implementation Notes

Oneshot: about 20 lines in `adapters/state_store.py` and `engine/cli.py`, plus tests and a README line. Work on `fix/delete-stale-prompts` in `C:\git\arch-shell` from `39b649a`.

- `StateStore.discard_prompt(previous, current)`: unlinks `previous`'s prompt file unless `current` points at the same path; `OSError` is swallowed (the file is only left behind).
- `cmd_submit` calls it after `store.write`; `cmd_next` calls it after a write that replaced an existing state (today only the R2 restart, PR #17, which reaches it after rebase).
- Tests: protocol tests for an accepted submit, a retry, a refused submit (prompt kept), and a full flow leaving no prompt files (RED before); store tests for same-path no-op, idempotent delete, and a failed delete ignored.
- Updated tests that read a prompt after it was answered: `test_prompt_file_stays_while_later_actions_are_pending` (pinned the old behavior, removed; covered by the new accepted-submit test), the stale-replay submission in `test_no_op_flow.py` (now carries its own result), the `es` golden outputs (read from the scripted host's `written` snapshot; hashes unchanged), and `test_spanish_run_writes_only_english_files` (checks the prompt while pending).
- README `prompt_file` paragraph updated.
- Windows: 681 passed, 2 skipped; import-linter 4 kept.

## Review Triage Log

Pass 1 (quick): high 0, medium 1, low 4, false 0, maybe-false 0. Four patched, one rejected.

| # | Finding | Verdict | Evidence / action |
|---|---------|---------|-------------------|
| 1 | The `cmd_next` discard cannot run at the baseline and no test covers the restart path | medium | Confirmed at `39b649a`. Rebased onto `ef550a9` (PR #17 merged) and added `test_restart_after_exhausted_retries_replaces_the_prompt_file`; it fails with the `cmd_next` discard removed. |
| 2 | The retry test checks only the file name | low | Patched: also checks the retry prompt text. |
| 3 | The Spanish-leak check no longer reads later prompt files | low | Rejected: `probe` has one `llm_task`, and its prompt is checked while pending; a multi-`llm_task` flow can add per-prompt checks then. |
| 4 | Store tests call `ensure_prompt`/`discard_prompt` without the lock | low | Patched: wrapped in `store.locked`. |
| 5 | Two test files end with an extra blank line | low | Patched. |

After patches, on `ef550a9`: 688 passed, 2 skipped; import-linter 4 kept.

## Verification

**Commands:**
- `uv run python -m pytest` (repo root) -- expected: all pass
- `uv run python -c "import sys; from importlinter.cli import lint_imports; sys.exit(lint_imports(no_cache=True))"` -- expected: all contracts kept
