---
title: 'Run next/submit in the project root that guard-write protects'
type: 'bugfix'
ticket: ''
created: '2026-11-17'
status: 'built'
baseline_revision: '86a9942cdf7f105dd84ddd90d3835b2d11c01f65'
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

**Problem:** The hooks run the engine in `${CLAUDE_PROJECT_DIR}` (`archshell-claude-code/hooks/hooks.json:10,22,33`), while `next`/`submit` take their root from the agent's Bash cwd (`archshell-core/archshell/engine/cli.py:410`, `Path.cwd()`), and `commands/run.md:15` only says "from the project root". After a `cd sub/`, the engine writes `sub/.archshell/`, which guard-write does not protect, and the cursor splits (retro finding R4, epic-platform-baseline).

**Approach:** the engine resolves its project root as the nearest ancestor of the cwd (itself included) that holds `.archshell/`, else the cwd. `next`, `submit`, and the hook commands all use it, so guard-write always protects the root the engine writes in. run.md says how the host finds that root for `prompt_file`.

Decision (user, 2026-11-17): walk up for `.archshell/` (option 1); run.md keeps its `allowed-tools` prefixes. The retro's proposed fix (`cd "${CLAUDE_PROJECT_DIR:-.}"` in run.md) does not work: Claude Code sets `CLAUDE_PROJECT_DIR` for hooks only, not in the Bash tool's environment (observed 2026-11-17: empty in a Bash tool call), so the fallback `.` would keep the agent's cwd.

</frozen-after-approval>

## Implementation Notes

Investigation: `CLAUDE_PROJECT_DIR` is absent from the Bash tool environment, so a host-side cd fallback cannot fix this; the hooks see it because Claude Code sets it for hook commands.

Oneshot, about 70 lines, on `fix/run-md-project-root` from `86a9942` (independent of PR #15).

- `engine/cli.py`: `project_root(start)` walks `start` and its parents for `.archshell/`; `run()` resolves it once when no `root` is passed and uses it for the hooks and for `next`/`submit`. An explicit `root` (tests) still wins.
- The hooks use the walk-up too: otherwise a project whose parent folder holds `.archshell/` would have `next` write the parent's state while guard-write protects only the child.
- run.md: the call may run from any folder inside the project; `prompt_file` joins the walked-up root. allowed-tools prefixes unchanged.
- README: the project-root rule; guard-write's default `cwd` no longer says "the working directory".
- Tests (`test_protocol.py`): next/submit from `src/deep` reuse the root state and create no nested `.archshell/` (RED before); guard-write run from `sub/` blocks the root's `.archshell/` file (RED before); a first `next` with no `.archshell/` above still uses the cwd.
- Windows: 673 passed, 2 skipped; import-linter 4 kept.

## Review Triage Log

Pass 1 (quick): high 0, medium 2, low 4, false 0, maybe-false 0. Five patched, one deferred, one rejected.

| # | Finding | Verdict | Evidence / action |
|---|---------|---------|-------------------|
| 1 | README:89 still said "The project root is the working directory" | medium | Patched: states the walk-up rule. |
| 2 | README:284, 321 said state lives in "the working directory" | low | Patched: "the project root". |
| 3 | A first run attaches to an `.archshell/` in an unrelated outer folder (e.g. home, after a ping there) | medium | Confirmed. Patched: the walk stops at a repository root (a folder holding `.git`). `test_root_walk_stops_at_a_repository_root` fails without the stop, passes with it. run.md and README state the rule. |
| 4 | A stale nested `sub/.archshell/` still splits the cursor and is not guarded | low | Deferred to deferred-work.md: no release exists, so no real project has one; the fix (guard any `.archshell` component) touches the guard. |
| 5 | guard-write test sends a bare hook/v1 message, unused payload, no exit code | low | Patched: runs `--host claude-code` with the payload's `cwd` set to `sub/`, asserts exit 0 and `deny`. |
| 6 | Per-test `from conftest import` | low | Patched: module-level import. |
| 7 | No test for check-edit/on-stop using the walk-up | low | Rejected: all hooks take the same `root` from `run()`, which the guard-write test covers. |

After patches: 674 passed, 2 skipped; import-linter 4 kept.
