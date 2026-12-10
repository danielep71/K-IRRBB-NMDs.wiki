# 🧮 Test Catalogue

Every numerical case that tests the toolkit is registered with what it checks, where its expected values come from and how closely the toolkit must match them. The VBA harness runs the register in order inside Excel and reports each case as `PASS`, `FAIL`, `ERROR` or `NOT RUN`. The governing documents are [`docs/methodology/TEST_CASES.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/TEST_CASES.md) and [`tests/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/tests/README.md); where this page differs, they win.

## Current result

| Item | Value |
| --- | --- |
| Registered cases | 36 |
| Built (VBA implementation) | 22 |
| Registered, not built | 14 (Rates and Stable) |
| Latest Excel run | `ad04106`, the `v0.2.0` release, Windows Excel 64-bit |
| Outcome | 22 `PASS`, 14 `NOT RUN`; 1405 of 1405 assertions passed |

No numerical model is claimed as validated by this result.

## Families

| Family | Cases | Status |
| --- | --- | --- |
| Harness | `HARN-OUT-01` | Built (VBA) |
| Workbook | `WB-LAYOUT-01` | Built (VBA) |
| Data contract | `DATA-VALID-01`, `DATA-INVALID-01`, `DATA-PIT-01`, `DATA-PIT-02`, `DATA-IMPORT-01`, `DATA-RECON-01`, `DATA-SHA-01`, `DATA-PARSE-01`, `DATA-PARSE-02`, `DATA-CODES-01` | Built (VBA; five also in Python) |
| Rate pass-through | `RATE-OLS-01`, `RATE-ADF-01`, `RATE-EG-01`, `RATE-ECM-01`, `RATE-ASYM-01`, `RATE-HAC-01`, `RATE-CONS-01`, `RATE-SIM-01` | Registered |
| Stable amount | `STAB-CASH-01`, `STAB-LOGIT-01`, `STAB-ROBUST-01`, `STAB-SEP-01`, `STAB-CONV-01`, `STAB-LEAK-01` | Registered |
| Decay | `DEC-LOG-01`, `DEC-MPA-01`, `DEC-PROF-01`, `DEC-LIFE-01`, `DEC-CAP-01`, `DEC-E2E-01`, `DEC-ERR-01` | Built (VBA), pending review in [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36) |
| Common | `OOS-FREEZE-01`, `OOS-LEAK-01`, `OOS-SCORE-01` | Built (VBA) for decay; rate and stable parts registered |

**Built** means the fixture and expected file are committed with their provenance; *Built (VBA)* means a VBA implementation runs in the harness. **Registered** means the case is defined but has no implementation yet, and the harness reports it `NOT RUN`.

## Selected cases

| ID | Checks | Reference | Tolerance |
| --- | --- | --- | --- |
| `HARN-OUT-01` | Case outcome rules, the tolerance kinds and the cut of a table at its named area | Rules of the register, re-derived by `tools/test_vba_harness.py` | `exact` |
| `WB-LAYOUT-01` | Sheet order, names, CodeNames and defined names | `WORKBOOK_CONTRACT.md` and `build_template.py` | `exact` |
| `DATA-VALID-01` | Totals per date, segment and currency; warnings `W01`–`W05` | Hand computation, `accounts_summary.json` | `abs 0.005` balances; `exact` counts |
| `DATA-PIT-02` | Leakage: information learned after an origin leaves every predictor at that origin unchanged | Property test with an unmasked negative control | `exact` |
| `DATA-RECON-01` | Reconciliation against control-totals files, `E13` | Hand assignment, `control_totals_findings.json` | `exact` |
| `DATA-SHA-01` | SHA-256 fingerprint | FIPS 180-2 examples; digests re-derived with Python `hashlib` | `exact` |
| `DEC-MPA-01` | $MPA(h)$ for $h = 0, \dots, 120$, and $z$ | scipy `norm.ppf`, offline | `rel 1e-10` |
| `DEC-E2E-01` | Full decay fit on a 168-month generated series | numpy and scipy | `rel 1e-9` |
| `RATE-OLS-01` | Long-run OLS on a 60-month synthetic pair | Independent OLS routine, offline | `rel 1e-9` |
| `STAB-LOGIT-01` | Weighted fractional-logit coefficients | Independent GLM routine, offline | `rel 1e-6` |

The full register, with every reference and tolerance, is in `TEST_CASES.md`.

## Provenance rules

- Expected values are produced **outside the toolkit**: by hand, from a published worked example, or by an independent package run offline.
- Each expected file records the producing tool and version, the script or steps, the date and the producer. A script that produces reference values is committed next to the expected file.
- Fixtures are synthetic; a generated fixture records its process, parameters and seed.
- An expected value is never copied from toolkit output. A disagreement is investigated; the reference is not edited.

## Tolerances

| Kind | Rule |
| --- | --- |
| `exact` | Identical after the stated rounding; counts, codes and hand-constructed identities |
| `abs ε` | $\lvert x - x_{ref} \rvert \le \varepsilon$ |
| `rel ε` | $\lvert x - x_{ref} \rvert \le \varepsilon \cdot \max(1, \lvert x_{ref} \rvert)$ |

Tolerances reflect numerical method differences only, never sampling error.

## How the harness reports

`TEST_Harness.RunTests` (the **Run tests** button on `Checks`) runs every case of the register in register order and writes one row per case to `Checks_Cases` and one per assertion to `Checks_Assertions`.

| Case outcome | Rule |
| --- | --- |
| `PASS` | The case made at least one assertion and all passed |
| `FAIL` | An assertion failed, or the case made no assertion |
| `ERROR` | An unexpected error was raised |
| `NOT RUN` | A registered case without a VBA implementation; never `PASS` |

| Run status (`Checks!B3`) | Meaning |
| --- | --- |
| `COMPLETE - ALL EXECUTED CASES PASSED` | Every executed case passed |
| `COMPLETE - FAILURES` | The run finished and found failures |
| `FAILED` | Writing the results failed; the primary and cleanup errors are shown in `Checks!B10:B11` |

Earlier results are cleared before a run starts. Two extra entry points prove that a run can fail:

- `TEST_Harness.TEST_RunTestsWithInjectedFailures` adds a failing assertion to `HARN-OUT-01` and an unexpected error in `DATA-CODES-01`; the run must end `COMPLETE - FAILURES` with those cases `FAIL` and `ERROR`, and the next `RunTests` must withdraw them.
- `TEST_Harness.TEST_RunTestsWithWriteFault` forces the `FAILED` path with empty result tables.

## Checks without Excel

`tools/test_vba_harness.py`, run by `python tools/check.py`, keeps the harness registry equal to the register, re-derives the literal expectations of the core, workbook, data and hash cases, and requires the generated modules `TEST_Fixtures.bas` and `TEST_DecayData.bas` to match their generators byte for byte. It reads VBA; it does not run it. `tools/test_data_contract.py` re-reads the data-contract fixtures with an independent Python reading of the contract.

## Adding a case

1. Register the ID, what it checks, its reference and tolerance in `TEST_CASES.md`.
2. Commit the synthetic fixture under `tests/fixtures/` and the expected file under `tests/expected/`, with provenance.
3. Mark the case *built* in the same pull request.

**Related pages:** [Excel Evidence](Excel-Evidence) · [Decay Model](Decay-Model) · [Data Import](Data-Import) · [Workbook Guide](Workbook-Guide) · [Open Items and Limitations](Open-Items-and-Limitations)
