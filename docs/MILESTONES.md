# Milestones, dependency graph and checkpoints

The work was executed by one AI engineering agent in a compressed delivery
window. The logical milestones and dependencies are below; their actual wall
timestamps, wait durations and token counts are in `docs/TOKEN_USAGE.md`.

## Milestone graph

```mermaid
flowchart LR
  M0[M0 source, license and scope] --> M1[M1 contract and task environment]
  M1 --> M2[M2 legacy starter and fixtures]
  M1 --> M3[M3 reference solution]
  M2 --> M4[M4 hidden verifier and upstream regression]
  M3 --> M4
  M4 --> M5[M5 mutation, model trial and audit]
  M5 --> M6[M6 final packaging and rerun]
```

The implementation order was not strictly linear: the reference and starter were
written before the final instruction was frozen, and the model trial/mutation
ran in parallel with documentation. The graph records the logical dependency, not
a claim that each stage was serial.

## Milestones and checkpoints

| Milestone | Scope | Checkpoint evidence | Status |
|---|---|---|---|
| M0 | Confirm the public base, license, source commit, producer disclosure and no-real-data boundary. | `docs/SOURCES.md`; tieout `LICENSE`; upstream commit `d0d9d9b2...`; local 144-test run. | Complete |
| M1 | Freeze the solver-facing contract and build the offline image contract. | `instruction.md`, `task.toml`, `environment/Dockerfile`, `environment/requirements.txt`, wheelhouse and SHA-256 inventory; `docker build --network=none` succeeded. | Complete |
| M2 | Provide the deliberately incomplete `clearing` starter, visible smoke tests and synthetic fixtures. | `environment/app/src/clearing`, `environment/app/tests/test_clearing_visible.py`, tieout examples; image runs 146 visible tests as uid 10000. | Complete |
| M3 | Implement the v2 reference clearing package without changing tieout: clearing, corrections, tieout bank reconciliation, seal gating, audit replay, deterministic close failpoints and recovery. | `solution/clearing`; hidden suite 32/32; full visible suite 146/146; 144 upstream tests pass. | Complete |
| M4 | Put the hidden tests and upstream tests behind an isolated verifier and validate the task through Harbor. | `tests/test.sh`, `tests/run_verifier.py`, `tests/test_hidden.py`, `tests/tieout_original/`; `oracle-v2b` = 1.0 (176 passed), `nop-v2b` = 0.0 (27 failed, 149 passed). | Complete |
| M5 | Run mutation testing, an independent clean v2 model trial and an anti-cheating audit; update the milestone, source and verification documents. | `docs/MUTATION_REPORT.md` (15/15 killed), `docs/MODEL_TRIAL.md` (v2 trial 5: 32/32; v1 trial 3: 18/18; invalid v2 trial 4 disclosed), `docs/ANTI_CHEAT_AUDIT.md`; hardcoded-output fake 29/32 hidden failures. | Complete |
| M6 | Freeze the tree, generate the manifest, run the final oracle/nop and package the delivery. | `docs/MANIFEST.sha256`, final oracle/nop evidence, package archive, delivery text. | Complete |

## Reusable checkpoints

The following commands are the checkpoints that can be re-run by the buyer:

```bash
# 1. Visible suite in the image, as the solver user.
python -m pytest -q tests

# 2. Reference solution against the hidden clearing suite.
PYTHONPATH=solution:environment/app/src python -m pytest -q tests/test_hidden.py

# 3. Oracle and empty baselines through Harbor.
harbor run -p . -a oracle
harbor run -p . -a nop

# 4. Candidate-relevant upstream regression (immutable copy).
pytest -q tests/tieout_original/tests
```

## Recorded checkpoint results

| Checkpoint | Command (from the task root) | Exit | Time / result |
|---|---|---:|---|
| Reference hidden suite | `PYTHONPATH=solution:environment/app/src python -m pytest -q tests/test_hidden.py` | 0 | 32 passed in 164.79 s |
| Visible suite | `PYTHONPATH=src python -m pytest -q tests` (in `environment/app`) | 0 | 146 passed |
| Oracle | `harbor run -p . -a oracle` | 0 | 1.0; 176 passed in 47.77 s; job 1 m 34 s |
| Nop | `harbor run -p . -a nop` | 0 | 0.0; 27 failed, 149 passed in 37.63 s; job 1 m 16 s |
| Hardcoded fake | hidden suite against the separate fake package | 1 | 29 failed, 3 passed |
| Mutation | `python mutation_test.py` | 0 (final; the first incorrect mutant matrix exited 1) | 15/15 killed; baseline 32 passed in 201.8 s; 18:35–19:17 |
| Clean v2 model trial | trial 5, isolated workspace | n/a | 146 visible, 32/32 hidden; 18 m 08 s |
| Invalid v2 trial | trial 4, reference copied | n/a | excluded; 32/32 is not a valid trial result |

The mutation result is recorded in `docs/MUTATION_REPORT.md` and
`docs/mutation_results.json`. The final oracle/nop runs use the package version
recorded in `docs/MANIFEST.sha256`; the final public archive hash is recorded in
the delivery text and release note. The raw Harbor job evidence is outside the
task package; the copied verifier stdout/rewards are under `docs/evidence/`.

The final oracle/nop and mutation run use the package version recorded in
`docs/MANIFEST.sha256`. If the tree changes, re-run the checkpoints rather than
reusing these results.
