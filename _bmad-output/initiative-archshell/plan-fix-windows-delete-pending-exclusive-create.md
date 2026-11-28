---
title: 'Fix Windows delete-pending PermissionError on exclusive create'
type: 'bugfix'
ticket: ''
created: '2026-11-15'
status: 'built'
baseline_revision: '5a2cb5fdc4e11fb14eb04c605f2c5949f1a79889'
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

**Problem:** On Windows, a file that was just unlinked stays "delete pending" for a moment. While it does, `os.open(..., O_CREAT | O_EXCL)` on the same name raises `PermissionError` instead of `FileExistsError`. Two places only catch `FileExistsError`:
- `records._claim` (`archshell-core/archshell/adapters/records.py:209-218`): concurrent `append_record` calls fail with a raw `PermissionError`. That failure is the flaky `test_concurrent_writers_get_distinct_seqs` (deferred from story 1.13; reproduced in 5 of 1,440 appends with 12 writers).
- `StateStore.locked` (`adapters/state_store.py:83-97`): concurrent `next`/`submit` calls on Windows get `internal_error` instead of `LockHeld`/`lock_held` (reproduced in 72 of 4,800 attempts with 8 processes).

**Approach:** Add one shared adapter helper for exclusive create. On Windows only, it retries a `PermissionError` a few times with a short bounded backoff, and re-raises if the error persists (a real permission problem). `_claim` and `locked` both use the helper, so their contracts stay as they are: `False` / `LockHeld` when the file is held. Add a regression test for each caller, plus a Windows stress check for the claim race.

Decision (user, 2026-11-15): fix both the record claim and the cursor-state lock in this change.

Constraints:
- Seqs stay contiguous and unique.
- No format, error-code, or public-API change.
- Non-Windows behavior is unchanged.
- The domain stays stdlib-only and the import-linter contracts pass.

</frozen-after-approval>

## Implementation Notes

Oneshot: about 30 lines of production code plus two focused tests, contained in `adapters/`. Risk is high because it touches concurrency (item 4). Work on `fix/windows-delete-pending` in `C:\git\arch-shell` from `5a2cb5f`.

- `adapters/files.py`: `open_exclusive(path, flags, mode)` with `_WINDOWS` and `_DELETE_PENDING_DELAYS` (25 delays, capped at 50 ms, about 1 s in total). Off Windows a `PermissionError` is raised at once, as before.
- `records._claim` uses it with mode `0o644`, as before. `StateStore.locked` uses `mode=0o777`, the `os.open` default it relied on, so the lock file mode is unchanged.
- Tests: the `delete_pending` fixture in `conftest.py` simulates the Windows error with no sleeps. RED observed on `test_lock_retries_a_delete_pending_lock_file` and `test_delete_pending_claim_is_retried_for_the_same_seq`. They pin a retry of the same seq, so the seq stays contiguous. They also pin a persistent error re-raised, and no retry off Windows.
- Stress after the fix (Windows): 8 rounds of 12 writers x 15 appends gave no problems (5 `PermissionError` before); 8 lockers x 200 gave 0 `PermissionError` (72 before).
- Full suite 668 passed, 2 skipped; import-linter 4 kept. ruff is not installed in the env.

## Review Triage Log

Pass 1 (quick): high 0, medium 1, low 3, false 0, maybe-false 0. All four patched.

| # | Finding | Verdict | Evidence / action |
|---|---------|---------|-------------------|
| 1 | No committed Windows stress check for the claim race (Intent asks for one) | medium | Confirmed: the stress ran only as a scratch script. Added `test_many_concurrent_appends_survive_windows_delete_pending` (12 writers x 15 appends, Windows only). It fails 3/3 against `5a2cb5f` with `PermissionError` on a claim and passes 3/3 with the fix. |
| 2 | Claim path's persistent error is untested; a broadened `except` would skip seqs | low | Confirmed. Added `test_persistent_claim_permission_error_is_raised_not_skipped` (raises, 26 attempts, nothing written). |
| 3 | The persistent-error lock test does not pin the bound | low | Confirmed. Asserts 26 attempts now. |
| 4 | Blank lines around the new `test_records.py` test | low | Confirmed. Fixed to two blank lines. |

After patches: 670 passed, 2 skipped; import-linter 4 kept.

## Verification

**Commands:**
- `uv run python -m pytest` (repo root) -- expected: all pass
- `uv run python -c "import sys; from importlinter.cli import lint_imports; sys.exit(lint_imports(no_cache=True))"` -- expected: all contracts kept
- scratch stress (12 writers × 15 appends × 8 rounds; 8 lockers × 200) -- expected: zero `PermissionError`, no duplicate paths
