# Mutation-test report

## Version tested

- Task package: `payment-clearing-harbor` 2.0.0
- Reference: `solution/clearing/` as recorded by `docs/MANIFEST.sha256`
- Hidden clearing verifier: `tests/test_hidden.py` (32 tests)
- Original tieout verifier copy: `tests/tieout_original/tests` (144 tests)
- Run environment: Python 3.12.3, pytest 9.2.0, rootless Docker 29.1.3, Harbor 0.31.0
- Final mutation run: 2026-12-29 18:35–19:17 +08:00

## Result

- Baseline reference: **32 passed** in 201.8 s (exit 0).
- Selected mutants: **15/15 killed**, 0 survived.
- The test suite used for mutation was the hidden clearing/reconciliation suite. The
  144 original tieout tests were run separately against the reference and the
  starting legacy code; both passed 144/144. The verifier runs both suites for a
  reward.
- The v2 mutants add the new cross-module decisions: reconciliation break
  propagation, seal gate, sealed-window immutability, audit-replay checking,
  pending-marker recovery and the deterministic close failpoint. This is a
  targeted mutation score, not a claim of exhaustive mutation coverage.

## Mutant table

| Mutant | Change | Killed by | Time |
|---|---|---|---:|
| `cutoff-exclusive` | `occurred > cutoff` becomes `>=` | `test_cutoff_boundary` | 123.7 s |
| `fee-half-up` | half-even rounding becomes half-up | `test_fee_rounding_is_half_even` | 136.3 s |
| `closed-window-accepts-new-files` | closed-window guard disabled | `test_late_correction_after_seal_goes_to_next_window` | 97.3 s |
| `duplicate-positions-not-ignored` | identical duplicate position rows are appended | `test_missing_position_blocks_close_and_retry_succeeds` | 139.5 s |
| `correction-settles-full-again` | prior gross ignored when settling a correction | `test_correction_in_next_window_uses_delta` | 159.8 s |
| `orphan-position-breaks-dropped` | all position breaks skipped | `test_orphan_position_is_reported_as_break` | 136.8 s |
| `stale-transfer-breaks-dropped` | stale transfer rows not reported | `test_latest_revision_wins_and_stale_rows_break` | 164.7 s |
| `earlier-window-race-allowed` | earlier open-window barrier disabled | `test_earlier_open_window_must_close_first` | 173.6 s |
| `close-fee-digest-not-checked` | close accepts a changed fee schedule | `test_fee_schedule_digest_must_match_at_close` | 172.3 s |
| `run-id-depends-on-source-hashes` | source file hashes enter the run id | `test_shuffled_rows_produce_identical_core_outputs` | 146.1 s |
| `seal-accepts-unmatched-reconciliation` | unmatched reconciliation can be sealed | `test_reconcile_missing_bank_entry_blocks_seal_until_fixed` | 26.5 s |
| `reconcile-always-matched` | matched flag ignores tieout breaks/exclusions | `test_reconcile_missing_bank_entry_blocks_seal_until_fixed` | 24.0 s |
| `verify-skips-reconciliation-artifact` | verify ignores the reconciliation artifact | `test_reconcile_then_seal_full_lifecycle` | 18.5 s |
| `recover-does-not-clear-pending` | recover does not report/clear a pending marker | `test_close_failpoint_after_output_is_recoverable` | 107.1 s |
| `failpoint-ignored` | close ignores `CLEARING_FAILPOINT` | `test_close_failpoint_after_output_is_recoverable` | 107.3 s |

The exact old/new source snippets, return codes and output tails are in
`docs/mutation_results.json`. The runner stops at the first failure; the killing
test is the first failing test in that run.

## How the mutation run was performed

The reference `clearing` package was copied to a temporary directory, one literal
source replacement was applied, and `tests/test_hidden.py` was run with
`PYTHONPATH` pointing at the mutant first and at the environment's `src` second.
The mutant was considered killed when pytest exited non-zero. The baseline run did
not use `-x`; mutant runs did. No mutant was edited after the final run.

Two earlier mutation definitions were corrected before this final run: the
fee-digest mutant had four matching copies of the old snippet in v2, so its
mutation text was made close-specific; the initial seal mutant only removed the
existence check and was still killed by an internal type error, so it was replaced
with a mutant that removes the matched-reconciliation gate. The final matrix above
is the corrected run.

## Limits

- The mutation run did not mutate the 144 upstream tieout tests or their
  implementation. Those are treated as the preserved upstream baseline.
- A killed mutant proves the selected hidden tests can distinguish that
  implementation change; it is not a proof that every possible wrong
  implementation is caught.
- The report records the package version at the time of the run. Later changes are
  limited to documentation and final re-runs; if code or tests change, this report
  must be regenerated.
