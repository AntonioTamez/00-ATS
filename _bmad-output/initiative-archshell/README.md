# initiative-archshell: where things are and where to resume

Handoff notes for continuing the ArchShell work in a new session. Last updated 2026-11-27.

## Two repositories

| Path | Remote | Holds |
| --- | --- | --- |
| `C:\git\arch-shell` | `github.com/AntonioTamez/arch-shell` | All ArchShell code: engine (`archshell-core`), Claude Code plugin (`archshell-claude-code`), .NET pack and analyzer, tests, CI, release workflow, README. Every code change goes here, through a branch and a PR that the user merges. |
| `C:\git\00-ATS` | `github.com/AntonioTamez/00-ATS` (branch `git`) | Planning only, under `_bmad-output/initiative-archshell/` (this folder): PRD, spec, architecture, epics, ticket breakdowns, build plans, retrospectives, `deferred-work.md`. |

## This folder

- `initiative-archshell.md` and `tickets.toml`: the initiative and its 10 epics in build order.
- `epic-*/`: one folder per epic. An epic's `tickets.toml` lists its stories, and `story-*-plan.md` holds each story's build plan and status.
- `plan-fix-*.md`: build plans for fixes outside any story (the epic-1 retro remediation). `tickets.py next` reports them under `problems` as "names no entry"; that warning is expected and harmless.
- `deferred-work.md`: the ledger of deferred findings, each with its target epic or a `resolved:` line.
- `spec-archshell/`, `prd-archshell/`, `architecture-archshell/`: the requirement sources.

## Status

**Epic 1, `epic-platform-baseline`: done (2026-11-26).** All 13 stories are `done`. The retrospective (`epic-platform-baseline/epic-platform-baseline-retrospective.md`) has `verdict: accepted`, and its Follow-up section lists every remediation:

- R1, R2, R4, R9, R10, R12, the prompt cleanup, and the nested `.archshell` guard are fixed (arch-shell PRs #15 to #20, merged).
- S1: the first signed pre-release, `v0.1.0-rc.1`, is published to TestPyPI (`archshell`, `archshell-dotnet` `0.1.0rc1`) and GitHub Packages (`Archshell.Analyzer` `0.1.0-rc.1`).
- S2: the live Claude Code plugin run is recorded in the "Live run" sections of plans 1.1, 1.3, and 1.4.

**Next: epic 2, `epic-pattern-selection-charter`** (Pattern selection and the recorded charter; covers CAP-1, CAP-2). It is not incepted yet: its folder holds only the epic file. Start with `bmad-ticket` ("incept epic-pattern-selection-charter"), then build its stories with `bmad-build`.

## Open items

- **arch-shell PR #21** (`docs/testpypi-pending-publisher`): a README fix for the two-step TestPyPI pending-publisher setup. Awaiting the user's merge. The local `C:\git\arch-shell` checkout is on that branch; switch back to `main` after the merge.
- **Live-test leftovers:** the plugin is installed with project scope in `C:\git\archshell-live`. Remove it with `/plugin uninstall archshell@arch-shell` in Claude Code inside that folder, then delete the folder.
- **Deferred to epic 2:** R3. `ask`/`confirm` results are not validated, and a declined confirm advances like an accepted one. Decide the shape check and what a declined confirm does, and write it into the epic 2 spec.
- **Deferred to later epics:** R5 and R6 go to `epic-gates-verify-change-control`. R7 (together with the state-to-canonical-YAML entry, which names no target epic yet), A1, and A4 go to a later refactor sweep, and A6 is low priority. See `deferred-work.md`.
- **Accepted deviation:** R11. Hook deny reasons stay English. Do not re-flag it.

## How the work is done

- The user's rules: ask before any push, PR, publish, or destructive git operation, and say what it is for; one question at a time; commits are Conventional Commits with no AI attribution; the user merges every PR.
- On this Windows machine, Smart App Control blocks the unsigned `archshell-engine.exe` launcher. Run the engine as `uv run --project C:/git/arch-shell python -m archshell.engine`. For the plugin, set it in `ARCHSHELL_ENGINE` with forward slashes, because the hooks run in Git Bash.
- Tests: `uv run python -m pytest` from `C:\git\arch-shell` (699 passed, 2 skipped on 2026-11-27).
- Releases: see the arch-shell README, section "Releases". The one-time setup (TestPyPI publishers, the `testpypi` environment, the SSH signing key) is already done. Tags are signed with `~/.ssh/id_ed25519`.
