- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/story-tracer-repository-skeleton-with-engine-plugin-and-ci-on-thre-plan.md`
  summary: On the developer's Windows machine, Application Control blocks the unsigned uv launcher `archshell-engine.exe`, so `/archshell:ping` cannot run locally.
  evidence: Implementer could not run uv launchers or the analyzer build output; ping.md invokes `archshell-engine` from PATH. Settled by an allow rule, signed launchers, or a plugin fallback such as `python -m archshell.engine`.
  resolved: 2026-11-15 -- mitigated by the `ARCHSHELL_ENGINE` override in `ping.md`, `run.md`, and `hooks.json` (arch-shell `fadb34c`; README:207 documents `python -m archshell.engine`). The unsigned launcher itself stays blocked; signing is not planned.
- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/story-tracer-repository-skeleton-with-engine-plugin-and-ci-on-thre-plan.md`
  summary: `arch-shell` has no `.gitattributes`, so Windows checkouts with `core.autocrlf` convert files to CRLF, against the spine's LF rule.
  evidence: git warns "LF will be replaced by CRLF" on every file in the tracer diff; the cross-OS byte comparison in story 1.6 needs `* text=auto eol=lf`.
  resolved: 2026-11-15 -- `.gitattributes` with `* text=auto eol=lf` added in arch-shell `4990a9c`.
- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/story-claude-code-adapter-loop-for-every-action-type-plan.md`
  summary: Engine prompt files under `.archshell/state/prompts/` are never deleted.
  evidence: Each rerun of a flow creates a new uuid file; real workflows need a cleanup rule (e.g. remove on accepted submit or on terminal action).
- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/story-schema-validation-of-model-outputs-with-bounded-retries-plan.md`
  summary: The `archshell-core` wheel installs a top-level `schemas` package into site-packages, which can collide with any other distribution of that name.
  evidence: `pyproject.toml` sets `module-name = ["archshell", "schemas"]`, `namespace = true` to keep AD-11's `archshell-core/schemas/` path; moving them to `archshell/schemas/` (package data) removes the collision but changes the documented layout.
  resolved: 2026-11-15 -- `pyproject.toml` now sets `module-name = "archshell"` and the schemas live in `archshell/schemas/` (arch-shell `808f3b7`).
- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/story-archshell-layout-and-config-loading-plan.md`
  summary: Move the cursor state file from hand-written sorted-key JSON onto the canonical YAML emitter, `write_text`, and `yaml_read`.
  evidence: Story 1.6's plan assigned it to 1.7; the user deferred it on 2026-11-14 because it changes a persisted format (existing JSON state files must still load) and would raise the story to high risk.
- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/story-end-to-end-no-op-flow-on-three-oses-plan.md`
  summary: `test_records.py::test_concurrent_writers_get_distinct_seqs` failed once under a full-suite run on Windows and passed 5/5 alone and on the next full run.
  evidence: pre-existing flake (records code and test untouched since 4a1d73b); likely the subprocess racer timing under load. Settle by running the test in a loop under parallel CPU load and checking the racer's timeout and seq contention.
  resolved: 2026-11-15 -- not a test flake but a Windows bug: an exclusive create of a delete-pending claim raised `PermissionError`. Fixed with `files.open_exclusive` (bounded retry on Windows), used by the record claims and the cursor-state lock; plan `plan-fix-windows-delete-pending-exclusive-create.md`.
