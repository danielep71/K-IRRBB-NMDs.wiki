# 🪟 Excel Evidence

`python tools/check.py` and CI never compile VBA or run Excel. Only a record made by a person running Excel, bound to an exact commit, is Excel evidence. This page explains what such a record binds, the 13 stages it judges, the one-command session `tools/Certify-IRRBB.cmd` that runs them, the offline validator and its results, and the latest passing record. The governing document is [`docs/EXCEL_EVIDENCE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/EXCEL_EVIDENCE.md); where this page differs, it wins.

> [!IMPORTANT]
> LibreOffice is not a supported host. A LibreOffice run (`tools/devbuild/lo_smoke.py`) is an early warning only and is **never** Excel evidence. Excel evidence also shows only that the source compiles and behaves as tested; it validates no model.

## Latest record

| Item | Value |
| --- | --- |
| Candidate | `ad04106`, the `v0.2.0` release |
| Date | 2026-12-10 |
| Host | Windows 11 x64, Excel 16.0 build 20527, 64-bit |
| Result | All 13 stages passed |
| Harness | 22 `PASS`, 14 `NOT RUN` of 36 registered cases; 1405 of 1405 assertions |

No 32-bit host has run the session.

## What a record binds

| Item | Recorded |
| --- | --- |
| Candidate | Full 40-character commit SHA; the checkout was clean |
| Sources | Every imported component and the workbook template, all from that one commit |
| Host | Excel version and build, Office bitness, Windows edition, version and architecture |
| References | The entries in **Tools → References**: exactly the four defaults |
| Security context | Macro setting and *Trust access to the VBA project object model*, as found and not changed |
| Operator and time | Who ran it, start and finish time with UTC offset |
| Outcomes | One outcome per stage, with the copied output that supports it |

Any change to the source after the record invalidates it for the affected components. Evidence is never carried from one commit to another.

## Stage outcomes

| Outcome | Meaning | Counts as a pass? |
| --- | --- | :---: |
| `PASS` | The stage ran on the stated host and met every expectation | ✅ |
| `FAIL` | The stage ran and at least one expectation was not met | ❌ |
| `NOT_RUN` | The stage was not executed, with the reason stated | ❌ |
| `UNAVAILABLE` | No suitable host was available, with the reason stated | ❌ |

A skipped, interrupted or cleanup-failed run is not a pass. A later passing run never replaces an earlier failing one; both are kept.

## The 13 stages

The validator (`tools/excel_evidence.py`) judges these stages in this order.

| Stage | Log | What passes |
| --- | --- | --- |
| `template` | `template.log` | The template opens without repair, with the contract's sheets, CodeNames, names, fonts, validation, appearance, print titles and areas, and page setup |
| `build` | `build.log` | The development workbook is built from the candidate |
| `references` | `session.json` | Only the four default references |
| `compile` | `session.json` | **Debug → Compile VBAProject** with no error |
| `smoke` | `harness.log` | One clean harness run with the registry's expected counts; Excel state restored |
| `failure_path` | `failure.log` | Injected failures, a clean rerun, a write fault, and a final rerun |
| `import` | `import.log` | Every import scenario, each withdrawing the earlier result |
| `buttons` | `buttons.log` | Every button wired to a macro of the workbook; **Import data** and **Run tests** pressed |
| `timing` | `timing.log` | The large synthetic panel (about 47 MB) imported, with its time recorded |
| `cleanup` | `session.json` | The test workbook closed without saving |
| `synchronize` | `sync.log` | A workbook synchronized from the template compiles and passes the harness |
| `synchronize_failure` | `sync-failure.log` | The synchronizer fails on a workbook another Excel holds, changing nothing |
| `round_trip` | `roundtrip.log` | Export and comparison give `RESULT=PASS` with `binding=VERIFIED` |

A record is `PASS` only when every stage passes; a stage the validator cannot read is `FAIL`. The import stage covers an accepted import, control totals that match and that differ, a window date and an attestation pasted past the validation, an account file locked by another process (refused with error 70) and a rerun.

## One-command session

`tools/Certify-IRRBB.ps1`, or its launcher `tools\Certify-IRRBB.cmd`, runs all 13 stages for the checked-out commit on Windows desktop Excel. It needs Python 3.11 or later and *Trust access to the VBA project object model* already on; it never turns that setting on or off.

```powershell
git fetch origin
git switch --detach FULL_SHA
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\Certify-IRRBB.ps1
```

- It refuses a working tree with changes.
- It creates the bundle folder `irrbb-evidence-SHORTSHA` next to the checkout (`-BundleDir` names another; a non-empty folder is refused).
- Each stage writes its own log, whose first line is `CANDIDATE=` and the SHA.
- The two workbooks it builds open with macros enabled for that Excel session only (`AutomationSecurity` low); the Trust Center setting is recorded as found and not changed.
- Excel's calculation, events, screen updating and alerts are recorded before and after every run.
- Leave Excel alone until the run ends.

At the end the script writes `session.json` and runs `tools/write_excel_evidence.py`, which judges every stage, writes `host.json` and validates the bundle. `host.json` binds the candidate, the environment, the SHA-256 of every source, log and `session.json`, and each stage's outcome.

## Offline validator

```powershell
python tools/check_excel_evidence.py --bundle ..\irrbb-evidence-SHORTSHA --candidate-sha FULL_SHA
```

The validator never runs Excel. It judges the stages again from the logs, with expected values read from the candidate commit (the harness registry, the template generator and the data-contract fixtures), and compares everything with `host.json`.

| Result | When | Exit code |
| --- | --- | ---: |
| `RESULT=PASS` | Every stage passed in 64-bit Excel | 0 |
| `RESULT=BEST_EFFORT` | Every stage passed in a 32-bit or unidentified Office | 3 |
| `RESULT=FAIL` | A log changed after the record, a missing log, a stage that did not pass, or a record naming another commit | 1 |

Only 64-bit Excel certifies. Keep a failing bundle as it is, and attach `host.json` and the validator's output to the issue or pull request.

## Bitness

| Host | Stages required | When no host is available |
| --- | --- | --- |
| Windows, 64-bit | All 13 | The candidate cannot be released; record `UNAVAILABLE` and stop |
| Windows, 32-bit (best effort) | All 13 in the one-command session; clean build and compile by hand | Record `NOT_RUN` with the reason; the change may proceed |

## Manual procedure

When the script cannot be used, a person runs the core six stages by hand: clean build, compile, smoke run, failure path, cleanup and source round trip. The scripted-only stages (template, import, buttons, timing, synchronize, synchronize failure) are `NOT_RUN` by hand. Record the host and security context without changing them, except Trust access for the round trip, enabled for that stage only and turned off after it, with both recorded. Do not fill in a host, stage or result that was not observed.

## When evidence is required

- A VBA change may be merged into the release branch before Excel evidence exists, with what was not run in Excel stated plainly.
- **Nothing is released until verified in Excel**: a release needs the 13 stages on its candidate ([Development Workflow](Development-Workflow)).
- Evidence uses synthetic data only; no screenshots, workbooks or logs with client data.

## History

| Candidate | Date | Host | Result |
| --- | --- | --- | --- |
| `4f58a2f` | 2026-11-12 | Windows 11 x64, Excel 16.0 build 20430, 64-bit | All 13 stages passed; `RESULT=PASS` |
| `ad04106` (`v0.2.0`) | 2026-12-10 | Windows 11 x64, Excel 16.0 build 20527, 64-bit | All 13 stages passed |

**Related pages:** [Getting Started](Getting-Started) · [Test Catalogue](Test-Catalogue) · [Workbook Guide](Workbook-Guide) · [Development Workflow](Development-Workflow) · [Open Items and Limitations](Open-Items-and-Limitations)
