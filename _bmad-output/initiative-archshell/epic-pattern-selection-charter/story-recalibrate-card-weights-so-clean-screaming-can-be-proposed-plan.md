---
title: 'Recalibrate card weights so Clean + Screaming can be proposed'
type: 'feature'
ticket: '14'
created: '2026-12-02'
status: 'built'
baseline_revision: '50a32e1b0c850ce91b56e3af1945a0e7a6de1c48'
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

**Problem:** With the 2.3 weights, Clean reaches 0.75 only at `domain_complexity: high`, where Clean, DDD and Onion combine and Screaming, left out, also scores 1 (margin 0), so no driver assignment on the shipped catalog yields an automatic Clean + Screaming proposal.

**Approach:** Change only card weights so a clear Clean + Screaming request passes all four FR-4 criteria; the score formula, the 0.75/0.15 thresholds, and every other card field stay unchanged.

</frozen-after-approval>

## Implementation Notes

Oneshot: the fix is one weight; the rest is adapting shipped-catalog tests, the golden manifest, and one README example.

Work in `C:\git\arch-shell` on `feat/2-14-recalibrate-card-weights` (from `main` 50a32e1). `<core>` = `archshell-core/archshell/`.

- `<core>catalog/clean.yaml` -- `domain_complexity.medium` `"0.2"` → `"0.4"` (sources: Clean = "growing domain", so medium and high both fit). Verified by scratch enumeration: Clean then scores 1 at `medium`; Clean and Screaming list each other, so `{domain_complexity: medium, audit_needs: basic}` (others unknown) proposes Clean + Screaming automatically, runner-up Modular Monolith 0.375 (margin 0.625), no critical unknown (Clean's id wins every tie at 1).
- The clear scripted request: `THREE_MODULES` in `tests/test_bootstrap_flow.py` goes back to the pre-2.4 drivers (`domain_complexity: medium`, `audit_needs: basic`, `scale: unknown`, modules unchanged); `PROPOSED = "Clean + Screaming"`, `PATTERNS = ["clean", "screaming"]`. Expect the golden `bootstrap/base.yaml` and `bootstrap/architecture.yaml` hashes in `tests/golden/manifest.sha256` to return to their pre-2.4 values (`8da9b399…`, `dbc91e91…` at 46088d0); regenerate only those two.
- Side effect over all 2187 fully-known assignments: automatic `Screaming` 180 → 72, `Modular Monolith + Screaming` 108 → 0, new `Clean + Screaming` 108 and `Clean + Modular Monolith + Screaming` 108 (Clean combines with Modular Monolith). At `high` nothing changes (Clean + DDD + Onion, margin fails).
- Tests to adapt (meaning kept, values updated): `test_bootstrap_flow.py` critical-unknown row (`{**THREE_MODULES, "deployment_model": "unknown"}` is no longer critical; use a shipped-catalog case where one unknown flips the top, e.g. `team_size` unknown with `audit_needs: none, deployment_model: monolith, domain_complexity: low, integrations: none, read_write_asymmetry: balanced, scale: small`), `test_config_thresholds_override_the_defaults` (margin is now 0.625; comment and threshold, e.g. `"0.7"`), `test_scoring.py` `CONFIDENT`, `test_confident_drivers_propose_…`, `test_a_critical_unknown_on_the_shipped_catalog`, `test_the_ranking_is_pinned_for_every_os`. The synthetic FR-4 table (`test_fr4_table`) must pass untouched.
- `archshell-core/README.md:49-50` -- Clean example: `medium 0.4`, scores 1 for `medium` and `high`.

Built:
- Only `clean.yaml` changed among the cards (one weight). The golden manifest's bootstrap lines are byte-identical to pre-2.4 (`git diff 46088d0 -- tests/golden/manifest.sha256` empty), so the scripted proposal is the same Clean + Screaming the tracer wrote.
- The critical-unknown case moved to a new `CRITICAL_TEAM_SIZE` constant in both test files (Screaming leads; `team_size` `solo`/`small` → Layered, `large` → Frontend). Also updated `test_a_kept_proposal_reads_back_as_shown_without_scores` and the kept-state test, which pinned the old proposal ids.
- The README example now also shows a fractional score (Clean-Screaming 0.5), since Clean no longer has one at `medium`.
- `uv run pytest`: 847 passed, 2 skipped (= baseline). `uv run lint-imports` could not start (Windows App Control blocked the executable); `test_boundaries` runs the same contracts inside pytest and passed.

## Plan Change Log

## Review Triage Log

Pass 1 (quick): high 0, medium 0, low 1, false 0, maybe-false 0. Patched 1.

| # | Finding | Verdict | Route | Evidence |
|---|---------|---------|-------|----------|
| 1 | README's added "Clean-Screaming scores 0.5 at `medium`" example can be read as the Clean + Screaming combination this story now proposes at `medium` | low | patch | Real naming ambiguity (card `clean-screaming` is titled "Clean + Screaming"); reworded to "the single `clean-screaming` card". |

## Verification

**Commands:**
- `uv run pytest` (from `C:\git\arch-shell`) -- expected: all pass, count ≥ baseline.
- `uv run pytest -v archshell-core/tests/test_scoring.py archshell-core/tests/test_bootstrap_flow.py` -- expected: pass, `test_fr4_table` unchanged.
- `git diff 46088d0 -- archshell-core/tests/golden/manifest.sha256` -- expected: no bootstrap line differs from pre-2.4 (proposal back to Clean + Screaming).
- `uv run lint-imports --no-cache` -- expected: every contract kept.
