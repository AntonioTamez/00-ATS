---
epic: epic-platform-baseline
date: 2026-11-15
verdict: accepted
verdict_date: 2026-11-26
criteria: declared
headless: false
---

# Retrospective: Platform baseline

## Epic summary

- **Epic:** `epic-platform-baseline` (initiative `initiative-archshell`), code in `C:\git\arch-shell` (GitHub `AntonioTamez/arch-shell`).
- **Tickets:** 13 stories, 1.1–1.13. All have `status: built` and `state: review`, so all count as finished, and none has been marked done in the tree yet. `pending_tickets`: none.
- **Done when:** declared in `epic-platform-baseline.md` (six criteria).
- **Ranges** (each plan's `baseline_revision` runs to the next baseline in ancestry order; 1.6 was built before 1.5):

| Ticket | Range | Commits (merges) | Files |
|---|---|---|---|
| 1.1 | `77c4422..e5cfa2f` | 2 (0) | 29 |
| 1.2 | `e5cfa2f..8d655e7` | 3 (0) | 13 |
| 1.3 | `8d655e7..b752120` | 6 (3) | 11 |
| 1.4 | `b752120..b760a8d` | 4 (1) | 10 |
| 1.6 | `b760a8d..8ad99f0` | 5 (1) | 20 |
| 1.5 | `8ad99f0..70f6fd4` | 2 (1) | 11 |
| 1.7 | `70f6fd4..bccf33d` | 2 (1) | 10 |
| 1.8 | `bccf33d..667bb41` | 3 (1) | 7 |
| 1.9 | `667bb41..590033c` | 2 (1) | 12 |
| 1.10 | `590033c..b79a73c` | 2 (1) | 17 |
| 1.11 | `b79a73c..79f0191` | 2 (1) | 25 |
| 1.12 | `79f0191..4a1d73b` | 2 (1) | 13 |
| 1.13 | `4a1d73b..5a2cb5f` | 2 (1) | 9 |

  The last range ends at `5a2cb5f`, the merge of PR #13 and the last commit of an epic ticket. Every merge in every range was measured.
- **Post-epic work, outside the ranges:** PR #14 (`84f50a4`, merged at `86a9942`) fixes a Windows delete-pending bug that the epic left in the record claims and the state lock (plan `plan-fix-windows-delete-pending-exclusive-create.md`). It is cited as evidence below.
- **Evidence inventory:**
  - Available: the epic file, initiative requirements, all 13 entries and plans (each with a Review Triage Log and Verification), the git ranges, `deferred-work.md`, and CI on PRs #12–#14.
  - Missing: story files (no ticket was pulled); session logs (not captured for this retro, so the process-lesson analysis is limited to what the plans record); a previous retrospective (this is the first epic).

## Findings

All line numbers are at `5a2cb5f` in `C:\git\arch-shell`. Each finding shows what to do about it (fix now, defer, or accept) and the lesson. Findings marked ✔ were re-checked against the code by the parent session.

### Spec reconciliation (Done when and requirements)

| # | Finding | Source | Disposition | Lesson |
|---|---|---|---|---|
| S1 | **Done when 6 never ran.** No signed tag, no release, no `release.yml` run, so nothing was published to TestPyPI or GitHub Packages. Only structural tests and `release_check.py` exist. ✔ | `git tag -l`, `gh release list`, and `gh run list --workflow release.yml` are all empty; plan 1.11:104 says "Not verified locally: the workflow run itself … needs the one-time setup and a pushed signed tag" | fix now (hitl) | A ticket whose `verify` needs a human ended `built` with the check unobserved (see P1). |
| S2 | **Done when 1 "from the Claude Code plugin" has no recorded live run.** CI proves it through the scripted host (1.13). The live checks were never recorded: 1.1 ping, 1.3 `/archshell:run`, 1.4 PreToolUse block. Plan 1.13's Design Notes say they were "already proven by hand", and nothing in the plans backs that. | plan 1.3:83 "Manual hitl runs … are still pending (user)"; plans 1.1 and 1.4 record no live run; plan 1.13 Design Notes | fix now (hitl): run them once in Claude Code, record them, and correct the 1.13 note | A later plan cited an earlier plan's pending check as done. Plans should cite observations, not intents. |
| S3 | Confirmation records come from the scripted host, not from the engine. | plan 1.13 frozen decision (user, 2026-11-15) | accept (user decision) | — |
| S4 | Done when 2–5 and E1–E4 and CAP-14 are met, with tests and green CI on all three OSes. | `test_protocol.py:121,418`; `test_messages.py:104-148`; `test_records.py:62`; `test_boundaries.py:56`; ci.yml steps at :26, :44, :47, :50, :63; PR #13 run 43767274660 | accept | — |

### Diff-scope review (bmad-review: adversarial, edge-case, verification-gap; ticket seams weighted)

| # | Finding | Source | Seam | Disposition |
|---|---|---|---|---|
| R1 | **A stale lock traps the user.** The lock is exclusive-create only, and the pid it holds is never read. If the engine is killed while holding it, every later `next`/`submit` returns `locked` forever. guard-write and run.md's `allowed-tools` stop the agent from removing it, so a human has to. ✔ | `adapters/state_store.py:83-97`; `test_protocol.py:201-211` pins a dead-pid lock as held | 1.2 / 1.3 / 1.4 | fix now (before real flows in epic 2) |
| R2 | **Exhausted retries are a dead end.** After `invalid_output` the state stays at `attempts == max_retries`, and `next` returns the same `llm_task`, so every rerun is refused again. The only way out is editing the protected `config.yaml`. ✔ | `domain/workflow.py:430-431,505-506`; no test resumes after exhaustion | 1.5 / 1.3 / 1.7 | open question (product): what should happen after exhaustion |
| R3 | **`ask`/`confirm` results are not validated.** `{"confirmed": false}`, `"yes"`, and `{}` all advance like `true`, and no test submits a declined confirm. ✔ | `domain/workflow.py:499-511` (only `llm_task` has `output_schema`); no `confirmed": False` in `tests/` | 1.2 / 1.3 / 1.8 | defer to epic 2 (the first flow where declining matters); write declined-confirm semantics into the spec |
| R4 | **The hook protects a different root than the engine runs in.** The hooks `cd "${CLAUDE_PROJECT_DIR}"`, while `next`/`submit` use the agent's Bash cwd, and run.md only says "from the project root". After a `cd sub/`, the engine writes `sub/.archshell/`, which guard-write does not protect, and the cursor splits. ✔ | `hooks.json:10`; `engine/cli.py:410`; `commands/run.md:15` | 1.3 / 1.4 | fix now (run.md: call through `cd "${CLAUDE_PROJECT_DIR:-.}"`, like the hooks) |
| R5 | **guard-write only matches `Write\|Edit\|MultiEdit\|NotebookEdit`.** Bash writes into `.archshell/` get through. | `hooks.json:6`; pinned by `conformance/test_plugin_conformance.py:209-211` | 1.4 / 1.2 | defer to epic-gates-verify-change-control (trust) |
| R6 | **The nonce and `source: "human_ui"` are passed through by the agent.** The check stops replays, but it does not prove a human answered. Later `confirmed_by` records would rest on that. | `domain/workflow.py:437-452`; `run.md:53` | 1.2 / 1.3 / 1.8 | defer to epic-gates-verify-change-control; open question on AD-18 |
| R7 | **State and prompt writes skip normalization and fsync.** `_replace` writes a fixed `.tmp` with no fsync and no cleanup, and prompts skip NFC. A retry prompt can embed non-NFC model text. ✔ | `adapters/state_store.py:35-48,71`; `workflow.py:137-140` | 1.6 / 1.2 / 1.5 | defer, joined to the existing "state to canonical YAML" entry |
| R8 | **The release check covers `ACTION_SCHEMA` only.** The hook and verdict schemas are not in `archshell-host.json`, the compatibility matrix, or the release check. | `scripts/release_check.py:271-280`; `domain/hooks.py:21-22` | 1.11 / 1.4 | fix with S1 (before the first plugin release) |
| R9 | **The clean-install job only runs `archshell --version`.** The `cli` stub loads no catalogs, no schemas, and no `archshell-engine` script, so a wheel missing package data would still publish green. ✔ | `release.yml:182-188`; `archshell/cli/__init__.py` | 1.11 / 1.9 / 1.5 | fix with S1: smoke `archshell-engine next --feature probe` from the installed wheel |
| R10 | Config is loaded on every `submit`, including steps that don't use `max_retries`. An invalid `config.yaml` stops a flow mid-way that `next` would continue. | `engine/cli.py:191` | 1.7 / 1.2 | defer (low) |
| R11 | **Hook deny reasons are English literals outside the catalog.** A Spanish session gets English reasons. This is by design today. | `domain/hooks.py:161-200`; `test_messages.py::test_hook_errors_stay_english` | 1.9 / 1.4 | accept as a recorded deviation; open question |
| R12 | `issued()` returns the stored English text but re-renders Spanish from the current catalog, so after a catalog change a repeated `next` differs between languages. | `domain/workflow.py:236-238` | 1.9 / 1.2 | defer (low) |

The review covered core engine, domain, and adapters, the plugin, release, and CI. It skipped `yaml_emit`, `templates`, `actions`, `domain/records`, `messages`, `files`, `es.yaml` parity, the .NET analyzer, and the 1.12 deletion trace. It found no fingerprint drift between records and the normalizer, and no off-by-one in `max_retries`.

### Aggregate views

| # | View | Finding | Source | Disposition |
|---|---|---|---|---|
| A1 | Duplication | **Exclusive create is done three ways.** `state_store.locked` (1.2), `records._claim` (1.8), and `records._create_in_place`. Two of them carried the Windows delete-pending bug, which PR #14 fixed by moving them onto `files.open_exclusive`. The third (`_create_in_place`, `records.py:246`) still calls `os.open` directly. | `84f50a4`; `records.py:246` | defer (sweep) |
| A2 | Duplication | **Durable writes use three strategies.** `files.write_text` (mkstemp + fsync + replace), `state_store._replace` (fixed tmp, no fsync), and `records._create_exclusive` (link + directory fsync). | `files.py:41-65`; `state_store.py:40-48`; `records.py:222-241` | defer with R7 |
| A3 | Duplication | **The load → validate → raise ladder is written twice.** `layout.load_config` (1.7) and `records._load`/`_check` (1.8). 1.12 kept them apart on purpose. | `adapters/layout.py:47-74`; `records.py:177-199`; plan 1.12 Never list | accept (decision in 1.12) |
| A4 | Duplication | **Test helpers come in threes.** Three submission builders and three engine drivers. | `test_protocol.py:47`; `test_messages.py:28,73`; `conftest.py` (`ScriptedHost`, `run_engine`) | defer (sweep) |
| A5 | Pattern divergence | **Errors use three styles.** Untyped `code` strings (engine/domain), a class-attribute `code` (1.10 `extensions.py:40-68`), and typed adapter exceptions mapped in `cli.run` (`cli.py:413-422`). Base classes are mixed (`Exception`, `ValueError`, `LookupError`). | as cited | defer; lesson: write the error convention down before epic 2 adds more codes |
| A6 | Architecture delta | **Some packages sit outside the layer contract.** `archshell.ports` (empty), the root package `archshell/__init__.py` (imported by adapters), and the .NET pack's own imports are covered by no layer contract. One private name crosses modules (`records.py:27` imports `files._write_synced`). There is a leftover tracer stub `archshell/cli/__init__.py` beside `engine/cli.py`. No cycles, and no violation of the existing contracts. | root `pyproject.toml:28-69`; files cited | defer (low) |
| A7 | Size growth | **No god-class.** The largest production files are `domain/workflow.py` (511 lines; `from_dict` 48, `on_submit` 42) and `engine/cli.py` (441; `run` 47). No path shows churn only in `merge_files`. | `ev-1.*.json`; `git show 5a2cb5f:<path>` | accept; watch `workflow.py` as flows are added |

### Process lessons (from the plans; no session logs)

| # | Lesson | Source |
|---|---|---|
| P1 | **Tickets ended `built` while a human check in their `verify` stayed unobserved**, and a later plan cited those checks as done (S1, S2). | plans 1.1, 1.3:83, 1.4, 1.11:104, and 1.13's Design Notes |
| P2 | **"CI green after push" was listed in Verification but not recorded** in plans 1.1–1.6. Plans 1.12 and 1.13 do record observed counts. | Verification sections of those plans |
| P3 | **Quick review earned its cost.** It found 2 high, 17 medium, and 52 low findings, which led to 58 patches, 9 rejections, 3 deferrals, and one loopback (1.3, an intent gap). | Review Triage Logs |
| P4 | **The Windows concurrency bug surfaced only as a flaky test.** A stress test on Windows would have caught it in 1.2 or 1.8. | deferred-work entry, PR #14 |
| P5 | **Review subagents ran `git stash` against the working tree**, and one stash pop tried to apply an unrelated old stash. Review prompts need a "no stash or checkout" rule. | story 1.13 review report |

## Behavior verification

I exercised the runtime by hand on Windows, at `84f50a4`, which is the epic's code plus the PR #14 fix. The real engine (`python -m archshell.engine`) ran as a subprocess in a fresh scratch project. The driver script, `scratchpad/retro/drive.py`, answered each action the way `run.md` says.

- **`probe`, `en` and `es`:** `llm_task → ask → confirm → instruct_agent → done`, every submit exit 0, and the prompt file existed and was non-empty. The `es` ask text came from the Spanish catalog ("Prueba: ¿te llega el protocolo…").
- **`probe-report`, `en` and `es`:** `llm_task → report`.
- **Submit after a terminal action:** exit 2, `no_pending_action`, with the message in the request language.
- **`guard-write --host claude-code`:** a write to `.archshell/x.txt` got `permissionDecision: deny` at exit 0, and a write to `src/a.py` was silent at exit 0. The deny reason is English in an `es` project: hooks take no `--lang`, which `test_messages.py::test_hook_errors_stay_english` pins (see Open questions).
- **Files left behind:** two state files and two prompt files. The prompt files remain after the flows end, which is the known deferred item.
- **Not exercised:** a live Claude Code session in this retro (the hitl checks of 1.1, 1.3, and 1.4 are the record of that), macOS and Linux by hand (CI covers them), and the release publish path.

## Previous-retro follow-through

None. This is the initiative's first epic, so there is no previous retrospective.

## Action items

These are proposals. Nothing has been applied, and the user decides what runs.

| # | Action | Owner | Kind |
|---|---|---|---|
| 1 | Do the one-time release setup, push a signed pre-release tag, and confirm `release.yml` publishes to TestPyPI and GitHub Packages. Extend the clean-install job to run `archshell-engine next --feature probe` from the installed wheel (R9), and add the hook/verdict schemas to the host declaration and the release check (R8). | user (hitl) + dev loop | remediation (S1, R8, R9) |
| 2 | Run `/archshell:ping`, `/archshell:run probe`/`probe-report`, and a protected Write in a live Claude Code session; record what you observe in plans 1.1, 1.3, and 1.4. Correct plan 1.13's Design Note so it cites those records. | user (hitl) | remediation (S2) |
| 3 | Make the lock recoverable: if the pid in the lock file is dead (or the lock is older than a bound), take the lock over. Add a test for a killed holder. | dev loop (story) | remediation (R1) |
| 4 | Make run.md call the engine from `"${CLAUDE_PROJECT_DIR:-.}"`, as the hooks do. Add a conformance check. | dev loop | remediation (R4) |
| 5 | Decide what happens after exhausted retries (R2), then implement it with a resume test. | user decides, then dev loop | spec reconciliation |
| 6 | Add declined-confirm semantics to the epic 2 spec, and validate `ask`/`confirm` results (R3). | epic 2 inception | spec reconciliation |
| 7 | Process: a ticket whose `verify` needs a human may not end `built` until the observation is in its plan. Otherwise it ends `blocked` with the pending check named. | BMad workflow owner (user) | process (P1, P2) |
| 8 | Process: add "no `git stash`, checkout, or tree changes" to every review and evidence subagent prompt. | BMad workflow owner (user) | process (P5) |
| 9 | Process: write down the error convention (typed exception vs code, naming) before epic 2 adds error codes (A5). | architect (user) | process |
| 10 | Log in `deferred-work.md`: R5 and R6 (to the gates epic), R7 with A2 (joined to the state-to-YAML entry), R10, R12, A1, A4, and A6. | user to approve; retro does not write the ledger | defer |

## Acceptance verdict

**Machine verdict: rejected (not accepted)**, pending a human decision. Criteria were declared in the epic file.

- **Done when 1:** met in CI through the scripted host on all three OSes. The live plugin run is not recorded (S2).
- **Done when 2–5:** met (S4), and confirmed by the behavior check.
- **Done when 6:** **not met.** No signed tag was ever pushed and nothing was published (S1).
- **Tickets:** all 13 are finished; `pending_tickets` is empty.
- **Unresolved findings:** R1 and R4 should be fixed before real flows land in epic 2. They are not blockers for this epic's own criteria.

If the user accepts S1 and S2 as tracked open items, the verdict becomes **accepted-with-open-items**. That is the user's decision to make.

**Human verdict (2026-11-26): accepted.** S1 and S2 were observed and recorded (see Follow-up). The remaining open findings (R3, R5, R6, R7) are deferred to later epics in deferred-work.md, and R11 is an accepted deviation; none is an open item of this epic. Decision (user, 2026-11-26): Done when 1 is met by the scripted-host run in CI on all three OSes plus the live Claude Code run on Windows 11 only; no live run on Linux or macOS is required.

## Open questions

1. **Verdict override.** Should the epic be accepted with S1 (release never executed) and S2 (live plugin run unrecorded) as open items, or held until both are observed?
2. **R2.** After exhausted retries, should `next` reset the step (a fresh attempt budget), return a terminal `report`, or stay refused and point the user at a reset command?
3. **R6 / AD-18.** Is an agent-relayed `source: "human_ui"` acceptable as the trust basis for `confirmed_by`, or does the gates epic need a stronger proof that a human answered?
4. **R11.** Should hook deny reasons follow the developer's language (catalog keys and a `--lang` on hooks), or stay English as they are now?

## Follow-up (2026-11-17 to 2026-11-26)

Decisions and remediation after the retro, recorded with their evidence. Entries without a date are from 2026-11-17.

- **R1** fixed: the cursor-state lock is an OS advisory lock (arch-shell PR #15, merged at 567b2c3).
- **R4** fixed: `next`, `submit`, and the hooks resolve one project root by walking up for `.archshell/`, stopping at `.git` (PR #16, merged at 39b649a). The retro's proposed fix (`cd "${CLAUDE_PROJECT_DIR:-.}"` in run.md) would not have worked: Claude Code does not set `CLAUDE_PROJECT_DIR` in the Bash tool.
- **R2** (open question 2) answered by the user: a new `next` restarts an exhausted step's retries. Implemented in PR #17 (merged at ef550a9).
- **R3** deferred by the user to epic 2 (deferred-work.md, entry R3).
- **R11** (open question 4) answered by the user: hook deny reasons stay English, accepted as a recorded deviation. They are written for the agent, and hooks carry no `--lang`. Later retros should not re-flag it.
- **R5, R6, R7** recorded in deferred-work.md with their target epics.
- **A1, A4, A6** (action item 10) recorded in deferred-work.md on 2026-11-26, after the closure check found them missing.
- **Prompt files** (open deferred entry), 2026-11-20: the engine now deletes a prompt file once the state moves past it (PR #18, merged at 6872d5d).
- **R8** assessed on 2026-11-20: no change needed. The plugin never speaks `archshell/hook/v1` or `archshell/verdict/v1`; all three hooks use `--host claude-code` (`hooks.json:10,22,33`), which the R9 smoke now runs from the installed wheel.
- **R9** fixed on 2026-11-20: the release workflow runs `archshell-engine` from the installed wheel on all three OSes (PR #19, merged at 7103227; its first real run is the next signed release).
- **R10, R12** and the nested `.archshell` guard from the R4 review fixed by the user's decision of 2026-11-20 (PR #20, merged at 5b82e62).
- **S1** done on 2026-11-20: signed tag `v0.1.0-rc.1` (SSH signature, verified by GitHub) published `archshell` and `archshell-dotnet` `0.1.0rc1` to TestPyPI and `Archshell.Analyzer` `0.1.0-rc.1` to GitHub Packages (release run 44831615857). The clean install passed on all three OSes, including the R9 smoke (`archshell-engine smoke ok`). TestPyPI refuses a second pending publisher with the same owner, repository, workflow, and environment, so `archshell-dotnet`'s publisher was registered after the first run created `archshell`, and the failed `publish` job was re-run.
- **S2** done on 2026-11-26: `/archshell:ping`, `/archshell:run probe` and `probe-report`, and a protected Write were run in a live Claude Code session with the 0.1.0-rc.1 plugin; all behaved as specified. Recorded in the "Live run" sections of plans 1.1, 1.3, and 1.4, and plan 1.13 now cites them.
- The story 1.13 plan's unsupported "already proven by hand" claim was corrected.

