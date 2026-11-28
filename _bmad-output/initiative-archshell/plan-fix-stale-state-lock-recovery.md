---
title: 'Recover the cursor-state lock when its holder is dead'
type: 'bugfix'
ticket: ''
created: '2026-11-17'
status: 'built'
baseline_revision: '86a9942cdf7f105dd84ddd90d3835b2d11c01f65'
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

**Problem:** `StateStore.locked` (`archshell-core/archshell/adapters/state_store.py:83-97`) treats the mere existence of `.archshell/locks/<slug>.lock` as "held". If an engine process is killed while holding it, the file stays, and every later `next`/`submit` returns `locked` forever. guard-write and run.md's `allowed-tools` stop the agent from removing it, so a human has to (retro finding R1, epic-platform-baseline).

**Approach:** Hold the lock as an OS advisory lock on the lock file instead of by its existence: `fcntl.flock(LOCK_EX | LOCK_NB)` on POSIX, and `msvcrt.locking(LK_NBLCK)` on byte 0 on Windows. The OS releases the lock when the holder exits or dies, so no pid liveness check is needed. A held lock still raises `LockHeld` (refused with `locked`). The lock file is no longer unlinked on release: unlinking a flock'ed file lets two processes hold "the lock" on different inodes. A lock file left behind with no OS lock (by a killed engine, or by an older engine version) is free.

Constraints:
- Mutual exclusion holds across processes on Windows, Linux and macOS.
- `locked` error code, message, and `{"lock": ...}` detail are unchanged; the state format is unchanged.
- The holder's pid is still written to the lock file, for diagnostics only.
- Record claims (`records._claim`, `files.open_exclusive`) are out of scope.
- The domain stays stdlib-only and the import-linter contracts pass.

</frozen-after-approval>

## Implementation Notes

Oneshot: about 35 lines of production code plus test updates, contained in `adapters/state_store.py`. Risk is high because it touches locking (concurrency, item 4). Work on `fix/stale-state-lock` in `C:\git\arch-shell` from `86a9942`.

- `state_store.py`: `_try_lock`/`_unlock` per OS (`msvcrt.locking(LK_NBLCK)` on byte 0, held when errno is EACCES/EDEADLOCK; `fcntl.flock(LOCK_EX | LOCK_NB)`, held on `BlockingIOError`). `locked` opens `O_RDWR | O_CREAT | O_BINARY` (no truncate before the lock is taken), then truncates and writes the pid. The file is never unlinked; the fd is non-inheritable (PEP 446), so a child process cannot keep the lock alive.
- `open_exclusive` is no longer used by the lock (no unlink means no delete-pending); record claims still use it.
- Tests: RED observed on 6 (a holderless lock file, a killed holder subprocess, the protocol held/recovered cases). The protocol tests hold a real OS lock from the test process instead of writing the file. The three delete-pending lock tests were removed (that path no longer exists for the lock); `delete_pending` stays for record claims. "Lock file gone after release" asserts became "lock is free".
- README: the "delete the lock file by hand" instruction is replaced.
- Windows: full suite 671 passed, 2 skipped; import-linter 4 kept; stress 3 rounds x 8 processes x 200 attempts: 603 ok, 4197 held, 0 overlap, 0 errors. POSIX `flock` path is proven only by CI (Linux, macOS).

## Review Triage Log

Pass 1 (quick): high 0, medium 1, low 3, false 2, maybe-false 0. Three patched, three rejected.

| # | Finding | Verdict | Evidence / action |
|---|---------|---------|-------------------|
| 1 | Windows locks byte 0, which holds the pid, so the pid cannot be read while held (mandatory locks) | medium | Confirmed. Patched: lock one byte at offset `1 << 30`, beyond EOF. The killed-holder test now reads the pid while held; it fails with offset 0 and passes with the fix. |
| 2 | A killed holder's lock may be released by the OS a moment after exit (LockFileEx docs); the test asserts at once | low | Patched: the test polls up to 5 s. README says a command in that moment can still get `locked`. |
| 3 | An older engine sees the never-unlinked file as held forever | false | No engine version was ever released (retro S1: the release never ran), so there is no older engine to downgrade to. |
| 4 | Old and new engines running at once do not exclude each other | false | Same: no released older engine exists. |
| 5 | No test pins the non-inheritable fd | low | Rejected: it is the stdlib default (PEP 446); a test needs a grandchild-survives-parent harness, more than a simple fix. |
| 6 | The removed delete-pending test also pinned "an OS error is not `LockHeld`" | low | Patched: `test_lock_os_error_is_raised_not_lock_held` (EIO from `flock`/`msvcrt.locking` is re-raised). |

After patches: 672 passed, 2 skipped; import-linter 4 kept; stress 595 ok, 4205 held, 0 overlap, 0 errors.

## Verification

**Commands:**
- `uv run python -m pytest` (repo root) -- expected: all pass
- `uv run python -c "import sys; from importlinter.cli import lint_imports; sys.exit(lint_imports(no_cache=True))"` -- expected: all contracts kept
- scratch stress (8 processes x 200 `locked` attempts on one feature) -- expected: never two holders at once, zero unexpected errors
