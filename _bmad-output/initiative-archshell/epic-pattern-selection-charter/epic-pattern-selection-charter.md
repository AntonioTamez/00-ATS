---
tracker_id: ""
key: ""
type: epic
title: "Pattern selection and the recorded charter"
parent: initiative-archshell
covers: [CAP-1, CAP-2, CAP-13, CAP-14]
after: []
assignee: ""
risk: high
---

# Pattern selection and the recorded charter

## Description

The developer describes a new project and ArchShell proposes the fitting pattern or combination from the catalog, or asks discriminating questions, then records the confirmed architecture as an ADR, `ARCHITECTURE.md`, and `architecture.yaml`.

## Outcome

A developer gets a correct architecture choice recorded as machine-readable rules; the signal is CAP-1's golden-set result.

## Requirements

- CAP-1: pattern selection with discriminating questions (FR-1–FR-8, FR-42).
- CAP-2: charter files ADR, `ARCHITECTURE.md`, `architecture.yaml` (FR-9–FR-11, FR-13).
- E1 (CAP-13): first write of the version pins that generated the project (AD-14).

## Done when

1. The golden set reaches at least 90% correct and 0 wrong automatic proposals; a proposal appears only when every FR-4 criterion holds, otherwise the developer chooses between the top two.
2. After confirmation the three charter files exist, are consistent, and are byte-identical across runs and OSes.
3. The confirmation leaves a record under `records/bootstrap/`.
4. A Spanish request runs the whole selection in Spanish and writes English charter files.
5. Merged to `main` with CI green on Windows, Linux, and macOS, and published as a pre-release (engine to TestPyPI, analyzer to GitHub Packages NuGet).

## Boundaries

Capability boundary: selection and charter only; no scaffold (epic-bootstrap-scaffolding). Spec non-goals apply.

## References

- parent — _bmad-output/initiative-archshell/initiative-archshell.md
- spec — _bmad-output/initiative-archshell/spec-archshell/spec-archshell.md, section Capabilities
- architecture — _bmad-output/initiative-archshell/architecture-archshell/architecture-archshell.md, AD-1–AD-23
- prd — _bmad-output/initiative-archshell/prd-archshell/prd-archshell.md, FR consequences

## Notes

- Waits on epic 1 because: needs the action protocol, schemas, record writer, and message catalogs.
- Decision: epic 2 writes the charter files through the AD-8 bootstrap journal (`.archshell/txn.json`); epic 3 extends the same transaction to the scaffold, so FR-15a atomicity across charter and scaffold is proven in epic 3 (user's decision, 2026-11-27).
- Decision (R3, deferred from epic 1): every `ask`/`confirm` result is schema-checked (`{"confirmed": bool}` for confirm, `{"answer": string}` for ask); a mismatch is refused as `invalid_output` with no retries. Each `confirm` step declares its decline branch: the proposal's decline enters the FR-8 override path; a step with no declared branch ends in a `report` and writes nothing (user's decision, 2026-11-27).
- Decision: the agent drafts the golden set (15–20 requests with expected patterns, from `02-ARQUITECTURA/*` samples, including Spanish and deliberately unclear requests); the user reviews and approves each expected answer, and threshold calibration waits on that approval (user's decision, 2026-11-27).
- Decision: FR-13 deferred to epic-feature-spec-plan, and FR-11's rule-to-test mapping to epic-gates-verify-change-control; this epic gives every rule a stable `id` (user's decision, 2026-11-27).
- Decision: the ADR path is `docs/adr/architecture.md` per AD-23, never sequential numbers; PRD FR-9 and design README §4 corrected (user's decision, 2026-11-27).
- Decision: the bootstrap confirmation record uses a new flow `charter` (`records/bootstrap/<seq>-charter.yaml`); the record schema bumps to `archshell/record/v2` with an idempotent v1→v2 migration, and spine AD-10 now lists `charter` (user's decision, 2026-11-27).
- Decision: the "does a project template ship" flag (FR-8) comes from a sorted `project_templates` list the language pack declares on its extension object, validated by the core and checked by pack conformance; the .NET pack ships it empty until epic 3 adds Clean + Screaming (user's decision, 2026-11-27).
- Decision (epic-1 retro action 9): the error convention is the existing one, now written in the spine's Consistency Conventions (Errors): domain returns refusal values, adapters raise typed exceptions mapped only in the driving layer, stable snake_case `<noun>_<problem>` codes in one core registry checked against both catalogs; the FR-22 environment/violation category goes to epic-gates-verify-change-control (user's decision, 2026-11-27).
