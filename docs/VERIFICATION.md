# Verification record

## Environment

- Harbor 0.31.0
- Docker 29.1.3 (ordinary-user isolated Docker)
- Python 3.12.3
- pytest 9.2.0
- Base image pinned to
  `python@sha256:632b142d1919e68b62ff253ce73cec78dc0ea7ae7809f096f50e36311ac3d0b2`
- Environment image builds with `docker build --network=none` from the pinned base
  and `environment/wheelhouse/`; no network install is used.
- Runtime container has no network. The verifier checks that `/sys/class/net` is
  exactly `lo`.

## Final Harbor trials

Commands, run from the task directory:

```bash
harbor run -p . -a oracle
harbor run -p . -a nop
```

| Trial | Reward | Verifier result | Artifact |
|---|---:|---|---|
| oracle-v2b | 1.0 | 176 passed (32 hidden clearing/reconciliation tests + 144 original tieout tests) in 47.77 s | `docs/evidence/oracle-test-stdout.txt`, `docs/evidence/oracle-reward.txt` |
| nop-v2b | 0.0 | 27 failed, 149 passed in 37.63 s | `docs/evidence/nop-test-stdout.txt`, `docs/evidence/nop-reward.txt` |

The oracle trial took about 1 m 34 s end-to-end; the nop trial took about 1 m 16 s.
The raw Harbor job directories are kept outside the task package for author
audit. The task package does not include the raw job logs, which contain local
paths.

## Visible smoke tests

Inside the environment image, as the non-root `solver` user:

```text
146 passed in 3.28s
```

These are 144 upstream tieout tests plus the 2 clearing smoke tests. They are not
the grading suite.

## Hidden verifier integrity

The verifier is `tests/test.sh` plus `tests/run_verifier.py`. `test.sh`:

1. writes the reward under `/logs/verifier/`;
2. fails closed if the runtime network namespace is not isolated;
3. rejects a solver-supplied `sitecustomize`/`usercustomize` module or package
   directory in `/app/src`;
4. invokes `run_verifier.py`, which imports the real pytest **before** appending
   solver code to `sys.path`, then appends `/app/src` for the upstream tieout
   tests and sets an explicit `CLEARING_PYTHONPATH` for the solver's child CLI.

The verifier itself runs as root. The agent runs as `solver` (uid 10000), so it
cannot modify the installed pytest, `/logs` or the verifier files, which are
root-owned/absent during the agent phase. The shared-verifier lint note applies:
the verifier uses the agent container after the agent has finished. See
`docs/ANTI_CHEAT_AUDIT.md` for the threat model and residual risk.

## Empty and adversarial baselines

- `nop` (no edits) produced reward 0.0: 27 hidden checks failed while 149 tests
  passed. The empty submission is therefore not accepted.
- Output-only fake: a separate fake `clearing` package emits only the visible
  fixture's expected files. It passed the 2 visible smoke tests but failed 29 of
  the 32 hidden tests (3 passed). It is not part of the task package.
- Independent model trials: v1 trial 2 passed 17/18 hidden; v1 trial 3 passed
  18/18 hidden; v2 trial 5, run in a workspace with the reference removed and
  hidden tests absent, passed 32/32 hidden and 146/146 visible. The v1 trials and
  the v2 trial took independent contexts and distinct code. V2 trial 4 is invalid
  because it copied reference files from outside its trial workspace; it is
  disclosed in `docs/MODEL_TRIAL.md` and not counted. See that file for times,
  token counts and the over-specific assertion that was relaxed after trial 5.

## Static checks

`harbor lint` reports two findings:

1. `shared-verifier` — intentional, because the verifier must execute the solver's
   edited `/app/src`, as discussed above.
2. `environment/docker-compose.yaml [invalid-task-config]` — the local Compose CLI
   rejects Harbor's lint-only `--no-env-resolution` flag. The same file passes
   `docker compose config` and is used successfully by the actual Harbor oracle
   and nop runs. No other lint finding is reported.

No `unknown-config-field`, `invalid-task-files`, `verifier-runtime-install` or
`verifier-network-download` finding is reported. The Compose file is kept because
it is what enforces `network_mode: none` for the agent and verifier phases on this
Harbor/Docker provider.

## Version identification

The final tree hash and per-file SHA-256 values are in `docs/MANIFEST.sha256`.
The mutation run is recorded against the same tree; see
`docs/MUTATION_REPORT.md` and `docs/mutation_results.json`.

If code or tests change after this record, this file and the manifest are stale
and the final Harbor trials must be repeated.
