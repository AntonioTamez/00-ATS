---
title: 'Smoke archshell-engine from the installed wheel in the release clean-install job'
type: 'bugfix'
ticket: ''
created: '2026-11-20'
status: 'built'
baseline_revision: 'ef550a9ce7380d918aab1745b64d6faf9b210c17'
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

**Problem:** The release clean-install job only runs `archshell --version` (`.github/workflows/release.yml:182-188`). That entry point loads no catalog, no schema, and not the `archshell-engine` script, so a wheel missing package data would still publish green (retro finding R9, epic-platform-baseline).

**Approach:** After `--version`, run `archshell-engine` (the installed console script) in a fresh folder on all three OSes. The run checks four things: `next` writes the prompt file; an invalid `submit` is retried (which needs the packaged JSON Schema); a valid Spanish `submit` returns an `ask` rendered from the catalog; and `guard-write` blocks `.archshell/x`.

Retro finding R8 (hook and verdict schemas absent from the host declaration and the release check) needs no change. The plugin never speaks `archshell/hook/v1` or `archshell/verdict/v1`: all three hooks call `--host claude-code` and get Claude Code's own output (`hooks.json:10,22,33`). The conformance suite in CI pins the `claude-code` renderer.

</frozen-after-approval>

## Implementation Notes

Oneshot: one new workflow step, about 45 lines, on `fix/release-engine-smoke` from `ef550a9`. Risk is high because it touches release (item 5).

- The smoke is an inline `python -` heredoc run with `uv run --no-sync` in the install project, so `archshell-engine` is the console script on that venv's PATH (`shutil.which`). The job already uses `shell: bash` on every OS.
- Local check (Windows) against `uv build --package archshell`, installed from the wheel into a clean uv project:
  - With the console script swapped for the module form, the smoke passes. Smart App Control blocks unsigned launcher `.exe` files on this machine (see README), so the console script itself can only be proven on the GitHub runners; `archshell-engine.exe` is present in the venv.
  - With `catalogs/` removed from site-packages, the smoke fails (`internal_error` on the Spanish `ask`).
  - With `schemas/` removed, the smoke fails (`internal_error` on the invalid submit).
  - The first version only did a Spanish `next`. It passed without catalogs, because an `llm_task` carries no catalog text, so the Spanish `ask` step was added.
- The workflow YAML parses, and the step sits between `archshell --version` and the analyzer install.
- Not runnable before a tag: the job needs the TestPyPI publish. Its first real run is the release (retro S1).

## Review Triage Log

Pass 1 (quick): high 0, medium 3, low 2, false 0, maybe-false 0. All five patched.

| # | Finding | Verdict | Evidence / action |
|---|---------|---------|-------------------|
| 1 | The guard-write check passes on a fail-closed engine error (block, exit 2) | medium | Confirmed. Now asserts exit 0 and `code: protected_path`. |
| 2 | The hook is not called the way the plugin calls it | medium | Confirmed. Added `guard-write --host claude-code` with a Claude Code payload, asserting exit 0 and `deny`; removing `render/hosts` from the wheel fails the smoke. |
| 3 | Only `llm-text-v1.json` is exercised | medium | Confirmed. The smoke writes `config.yaml` (loads `config-v1.json`) and parses the packaged `record-v1.json` (no command reads it yet). Removing either fails the smoke. |
| 4 | The ask is not checked to be Spanish | low | Patched: the question must appear in the installed `es.yaml` and not in `en.yaml`. |
| 5 | The smoke folder may already exist | low | Patched: `mkdir` without `exist_ok`; a reused folder fails. |

After patches (wheel, module form): passes intact; fails without `catalogs/es.yaml`, `schemas/config-v1.json`, `schemas/record-v1.json`, `schemas/llm-text-v1.json`, or `render/hosts`, and on an existing folder.

## Verification

**Commands:**
- `uv build --package archshell`, install the wheel in a clean project, run the step's script (module form locally) -- expected: `archshell-engine smoke ok`; fails with `catalogs/` or `schemas/` removed
- the release run itself (S1) -- expected: the step passes on ubuntu, windows, macos
