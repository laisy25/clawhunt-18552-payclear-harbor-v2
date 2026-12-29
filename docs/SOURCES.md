# Sources, licenses and producer disclosure

## Base implementation

| Item | Value |
|---|---|
| Project | tieout |
| Version | v0.1.0 |
| Commit | `d0d9d9b2d3eeea2469f3db427fb41b38ea6a4067` |
| Source | <https://github.com/Vinay-K-Rajith/tieout> |
| License | Apache-2.0 |
| Local verification | 144 original tests passed on Python 3.12.3 |
| Usage in this task | Source snapshot under `environment/app/src/tieout`, original tests under `environment/app/tests` and an immutable verifier copy under `tests/tieout_original/` |

The tieout source is used as the real, publicly available payment/bank
reconciliation engine. The v2 task also invokes tieout's real reconciler,
connectors and break semantics for the bank-statement stage. The package is not a
de-identified private production system, and no claim is made that it is. The task
follows the "real project reproduction" route: the base is a real open-source
financial project, while the clearing window contract, bank reconciliation stage,
audit replay, crash recovery, synthetic data and reference solution are original
work.

## Behavioral reference

Mojaloop central-settlement, Apache-2.0:
<https://github.com/mojaloop/central-settlement>. Its public settlement-window
close, pre-aggregation completeness, participant debit/credit balance and race
discussions (for example PR #469 and PR #490) informed the task's behavioral
requirements: do not aggregate an incomplete window, check balance before
aggregation, and do not allow a close to mutate an already-closed window.

No Mojaloop source code, production data or proprietary rule book is copied. No
Mojaloop code is required at runtime. The license text is not included because no
Mojaloop file is redistributed; the reference URL is provided for traceability.

## Original task material

The following are original to this order and are offered under Apache-2.0:

- `instruction.md`, `task.toml`, the legacy `clearing` package, synthetic CSVs,
  bank fixtures and YAML fee schedules, the hidden verifier tests, the reference
  `clearing` package and the documentation in this package. The v2 additions
  cover camt.053/camt.054 reconciliation through tieout, seal gating, audit
  replay, deterministic close failpoints and crash recovery.
- The task was produced with an AI engineering agent using DeepSeek Harness. It
  does not claim a real enterprise commission, a human senior-engineer identity or
  a professional credential. The actual producer is disclosed so the buyer can
  decide whether that meets its own qualification policy.

No real production data, personal data, valid credentials, customer names or
customer secrets are present. Transfer IDs, participants, windows and amounts are
synthetic. The only names/currencies used are ISO 4217 codes and neutral synthetic
participant labels.

## Runtime dependencies

The image builds from `python@sha256:632b142d1919e68b62ff253ce73cec78dc0ea7ae7809f096f50e36311ac3d0b2`
(`python:3.12-slim-bookworm`). The base image is not redistributed in the
lightweight package; it is pulled by that immutable digest or preloaded by the
evaluation environment.

All Python dependencies are supplied as cp312 wheels under
`environment/wheelhouse/`. `docs/third_party_wheels.json` records package,
version, declared license, wheel filename, SHA-256 and extracted license files.
`docs/third_party/` contains the license texts. The base tieout runtime needs
click, defusedxml, pydantic, pydantic-core and PyYAML. pytest and hypothesis are
included so the verifier and the original tieout tests can run with no network.

## How to obtain and verify the base

```bash
git clone https://github.com/Vinay-K-Rajith/tieout.git tieout
cd tieout
git checkout d0d9d9b2d3eeea2469f3db427fb41b38ea6a4067
python -m venv .venv
. .venv/bin/activate
pip install -e . pytest hypothesis
pytest -q
```

The expected local result is 144 passed. The task snapshot was extracted from the
same commit; the verifier keeps an additional immutable copy of those 144 tests so
that deleting or editing the visible tests does not hide a regression.

## Disclosure boundary

This is an AI-produced public-project reproduction, not a desensitized private
client project and not a human senior-engineer-authored case study. The task text
and output are source-traceable and contain synthetic data only. The buyer must
make its own qualification decision if "senior engineer" or "real production
project" is a mandatory credential rather than a quality description.
