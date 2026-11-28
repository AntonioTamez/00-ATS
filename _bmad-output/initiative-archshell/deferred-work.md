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
  resolved: 2026-11-20 -- the engine deletes the previous prompt file once the state moves past it (arch-shell PR #18, merged at 6872d5d); plan `plan-fix-delete-stale-prompt-files.md`.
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

- source_plan: none
  summary: Make run.md call the engine through `cd "${CLAUDE_PROJECT_DIR:-.}"` like the hooks, so next/submit run in the root guard-write protects (retro finding R4).
  evidence: Split from the R1 stale-lock fix (2026-11-17) as an independently shippable goal; hooks.json:10 cds to the project dir while engine/cli.py:410 uses the agent's Bash cwd and commands/run.md:15 only says "from the project root".
  resolved: 2026-11-17 -- the proposed `cd` would not work (`CLAUDE_PROJECT_DIR` is unset in the Bash tool); instead the engine walks up for `.archshell/`, stopping at `.git`, for next, submit and the hooks (arch-shell PR #16, merged at 39b649a); plan `plan-fix-engine-project-root.md`.

- source_plan: `_bmad-output/initiative-archshell/plan-fix-engine-project-root.md`
  summary: A nested `.archshell/` below the project root (e.g. `sub/.archshell/` left by the pre-fix engine) makes `next`/`submit` run from `sub/` resolve to `sub/`, while guard-write (run from the project root) protects only the root's `.archshell/` (`domain/hooks.py:154-156` matches only `relative[0] == ".archshell"`).
  evidence: Review of the R4 fix. No engine version was released, so no real project has such a folder yet; settle by making guard-write block any path with an `.archshell` component, or by documenting that nested roots are separate projects.
  resolved: 2026-11-20 -- guard-write blocks any path with an `.archshell` segment (arch-shell PR #20, merged at 5b82e62); plan `plan-fix-epic1-low-findings.md`.

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (R5)
  summary: guard-write matches only `Write|Edit|MultiEdit|NotebookEdit`, so Bash writes into `.archshell/` get through.
  evidence: `hooks.json:6`, pinned by `conformance/test_plugin_conformance.py:209-211`; AD-10 calls shell writes best effort and makes `verify` in CI the real guard. Target: epic-gates-verify-change-control.

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (R6)
  summary: The nonce and `source: "human_ui"` are passed through by the agent, so they stop replays but do not prove a human answered; later `confirmed_by` records would rest on that.
  evidence: `domain/workflow.py:437-452`; `run.md:53`. Target: epic-gates-verify-change-control, with the AD-18 trust question.

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (R7)
  summary: State and prompt writes skip fsync and normalization: `_replace` writes a fixed `.tmp` with no fsync or cleanup, and prompts skip NFC, so a retry prompt can embed non-NFC model text.
  evidence: `adapters/state_store.py:35-48,71`; `workflow.py:137-140`. Join with the existing "state to canonical YAML" entry, since both change how state is written.

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (R10)
  summary: Config is loaded on every `submit`, even for steps that do not use `max_retries`, so an invalid `config.yaml` stops a flow mid-way that `next` would continue.
  evidence: `engine/cli.py:191`. Low.
  resolved: 2026-11-20 -- `submit` loads the config only when the pending step has an output schema (arch-shell PR #20, merged at 5b82e62); plan `plan-fix-epic1-low-findings.md`.

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (R12)
  summary: `issued()` returns the stored English text but re-renders Spanish from the current catalog, so after a catalog change a repeated `next` differs between languages.
  evidence: `domain/workflow.py:236-238`. Low.
  resolved: 2026-11-20 -- `issued()` re-renders from the current catalog in every language (arch-shell PR #20, merged at 5b82e62); plan `plan-fix-epic1-low-findings.md`.

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (R3)
  summary: `ask`/`confirm` results are not validated: `{"confirmed": false}`, `"yes"`, and `{}` all advance like a confirmation, and no test submits a declined confirm.
  evidence: `domain/workflow.py:499-511` (only `llm_task` has `output_schema`). The user deferred it to epic 2 on 2026-11-17, the first flow where declining matters: decide the shape check and what a declined confirm does there, and write it into the spec.

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (A1)
  summary: Exclusive create is done three ways; `records._create_in_place` (`records.py:246`) still calls `os.open` directly instead of `files.open_exclusive`, the helper that fixed the Windows delete-pending bug in the other two.
  evidence: Retro finding A1 (defer, sweep). Settle in the next refactor sweep.

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (A4)
  summary: Test helpers come in threes: three submission builders and three engine drivers.
  evidence: `test_protocol.py:47`; `test_messages.py:28,73`; `conftest.py` (`ScriptedHost`, `run_engine`). Retro finding A4 (defer, sweep).

- source_plan: `_bmad-output/initiative-archshell/epic-platform-baseline/epic-platform-baseline-retrospective.md` (A6)
  summary: Some packages sit outside the import-linter layer contract (`archshell.ports`, the root `archshell/__init__.py`, the .NET pack's imports); `records.py:27` imports the private `files._write_synced`; a leftover tracer stub `archshell/cli/__init__.py` sits beside `engine/cli.py`.
  evidence: Root `pyproject.toml:28-69`. No cycles and no violation of the existing contracts. Retro finding A6 (defer, low).
