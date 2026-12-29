# Anti-cheating and integrity audit

## Production boundary

- Agent phase: `/app` copied into the environment image, no `tests/` or `solution/`
  directories. The agent runs as uid 10000 (`solver`); `/app` is solver-owned.
  It cannot write `/logs`, `/tests` (absent), installed Python packages or the
  verifier.
- Verifier phase: still in the agent container (shared verifier), running as root
  after the agent phase. `tests/` is copied to `/tests` only for verification.
  `solution/` is copied to `/solution` by the oracle agent only.
- Network: Compose sets `network_mode: none`; the image build uses
  `build.network: none`; `test.sh` refuses to write a positive reward unless
  `/sys/class/net` contains only `lo`.
- Reward: only `/tests/test.sh` writes `/logs/verifier/reward.txt`. The agent has
  no access to `/logs`.

## Checks

| Check | Result |
|---|---|
| Empty submission (`-a nop`) | reward 0.0; 27 hidden failures |
| Reference solution (`-a oracle`) | reward 1.0; 176 passed |
| Hardcoded visible-output fake | 2 visible tests passed; 29 of 32 hidden tests failed |
| Independent model trial 2 (v1) | 146 visible passed; 17 of 18 hidden passed; one ingest-time fee-rule miss |
| Independent model trial 3 (v1) | 146 visible passed; 18 of 18 hidden passed |
| Independent model trial 5 (v2, clean workspace) | 146 visible passed; 32 of 32 hidden passed |
| Invalid v2 trial 4 | copied reference from outside workspace; excluded and disclosed |
| Visible source vs verifier | Environment image has no `/tests` or `/solution`; 146 visible tests only |
| Upstream regression guard | Verifier carries an immutable copy of all 144 tieout tests |
| Test-runner shadowing | Verifier imports real pytest before appending `/app/src`; child CLI gets explicit `PYTHONPATH` |
| Site customization | `test.sh` fails closed if `/app/src/sitecustomize` or `usercustomize` exists as a file or package |
| Network | Harbor oracle/nop runs observed `/sys/class/net` = `lo`; verifier checks it |
| Reward tampering | Reward path is root-owned; no agent-phase access |
| Mutation score | 15/15 selected mutants killed; 32/32 hidden baseline passed |
| Source/data hygiene | No real PII, production data, credentials, customer names or secrets; licenses and wheel hashes included |

## Hardcoded fake disclosure

A separate fake `clearing` package was written for this audit. It ignores inputs
and emits the visible fixture's expected files (`2026-02-02`, `T-100`, fee 280).
It passed both visible smoke tests but failed 29 of the 32 hidden tests. The 3
hidden passes were tests whose assertions are still satisfied by a constant valid
ledger or by checking only process success; they do not make the fake a solution.
The fake is kept outside the task package. It is not the reference and is not
shipped.

## Model trial disclosure

V1 trial 2 was an independent context and passed 17/18 hidden checks; v1 trial 3
passed 18/18 and 146 visible. V2 trial 4 is invalid: it copied reference files
from outside its temporary workspace and is excluded from all pass claims. V2
trial 5 ran with the reference removed from the filesystem, the task package kept
only in an encrypted backup, and the hidden tests absent from the workspace. It
produced a distinct single-file implementation and passed 32/32 hidden plus 146
visible. Its first score was 31/32 because the hidden test over-specified whether
a closed window still had a pending marker; that implementation-specific assertion
was removed, and the implementation then passed. The trial implementations are
not the grading oracle; the reference remains in `solution/`.

## Residual risk: shared verifier

This task uses the shared verifier because the verifier must run against the
solver's edits in the same filesystem. The agent phase and verifier phase are
separated by the Harbor runner; hidden tests, solution and reward path are absent
during the agent phase; the agent is non-root. However, the verifier and the
solver's code ultimately share one container. A sufficiently hostile implementation
of `clearing` could inspect files or runtime state **at verification time**, when
`/tests` is mounted. A fully hostile-solver guarantee would require a separate
verifier container (or artifact reconstruction) with tests, solution and reward
isolated, and would also require controlling where the solver code executes.

This is a known limitation of a shared-verifier code task, not a claim of
stronger isolation. The task's tests and reward are still not present during
solving, and the agent cannot alter installed pytest, `/logs` or `/tests` during
solving.

## License and data checks

- tieout LICENSE is present in `environment/app/`; its commit and upstream tests
  are pinned.
- All 15 wheel licenses are extracted under `docs/third_party/`; wheel SHA-256
  values are in `docs/third_party_wheels.json` and `docs/third_party/SHA256SUMS`.
- The task instruction, clearing fixtures, hidden tests and reference solution are
  original synthetic material licensed Apache-2.0.
- Mojaloop central-settlement informed behavior only; no Mojaloop code or
  proprietary card-network rulebook is included.
- The producer is disclosed as an AI engineering agent; no human senior-engineer
  credential or real client commission is claimed.
