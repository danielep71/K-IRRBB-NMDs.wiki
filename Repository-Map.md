# 🗂️ Repository Map

K-IRRBB-NMDs uses the `application` profile: the Excel workbook is the deliverable, built from exported VBA source in the repository and never edited as the source of truth. This page shows where each artifact lives, what each directory owns, the dependency direction between the model core, the public facade and the Excel host, and the supported public API. The governing documents are [`docs/REPOSITORY_STRUCTURE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/REPOSITORY_STRUCTURE.md) and [`docs/PUBLIC_API.txt`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/PUBLIC_API.txt); where this page differs, they win.

I accepted this structure on 2026-10-08 in [#2](https://github.com/danielep71/K-IRRBB-NMDs/issues/2) as the architecture decision: the `application` profile, the intended workflow, the canonical units and the parameter-set fields.

## Top-level layout

```text
src/        production VBA source: the only input to the workbook
tests/      regression modules, synthetic fixtures and expected results
examples/   runnable examples of the supported API
docs/       contracts, architecture and methodology
tools/      static checks, the template and workbook builders, and the
            synchronizer and export scripts for an existing workbook
.github/    workflows, label catalog and scripts
```

| Directory | Owns | Must not own |
| --- | --- | --- |
| `src/` | Production components that go into the workbook, and the workbook template | Tests, examples, built workbooks |
| `tests/` | Test modules, synthetic fixtures, reviewed expected values | Production entry points, run output, real data |
| `examples/` | Examples that use only the public API | Tests, real data |
| `docs/` | Contracts, architecture, methodology, images and presentations | Copies of root documents |
| `tools/` | Deterministic checks, build and evidence scripts | Model or calculation logic |

## Production source: `src/`

| Location | Holds | Visibility | Current content |
| --- | --- | --- | --- |
| `src/core/` | Model engines and numerics: estimation, transformations, diagnostics, profiles, data validation | In-project only; every standard module declares `Option Private Module` (enforced) | `CORE_Parse` (dates, decimals, rates), `CORE_Codes` (segments, currency allowlist, identifiers), `CORE_Sha256` (data fingerprint), `CORE_Import` (validation, totals, outcomes, point-in-time view); draft decay: `CORE_Math`, `CORE_Decay`, `CORE_Overlay` |
| `src/modules/` | Public facade: supported `IRRBB_*` entry points, constants and enums | Supported API, listed in `PUBLIC_API.txt` (enforced) | `IRRBB_Import`, `IRRBB_Decay` |
| `src/workbook/` | Document modules, sheet adapters, export adapters, the macro-free template | Host glue only; no model logic | `WB_Import`, `ThisWorkbook.cls`, one `sh<Sheet>.cls` per template sheet, `IRRBB_Template.xlsx` |
| `src/classes/` | Class modules, such as parameter-set or run-state objects | Status stated in each class header | None yet |
| `src/forms/` | UserForms, `.frm` beside its `.frx`, only if a form is needed | — | None yet |

See [`src/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/src/README.md).

### `src/core` versus `src/modules` versus `src/workbook`

- **`src/core` depends on nothing outside `src/core`.** It takes arrays, scalars and dates and returns results or raises errors. It never reads or writes a workbook, sheet or range, never shows UI and never reads `Application` state. `tools/check_source.py` rejects Excel object-model and UI identifiers and COM activation (`CreateObject`, `GetObject`) in `src/core/` code; comments and strings are ignored.
- **`src/modules` validates at the public boundary** (units, ranges, array shape, ordering, missing values) and delegates to the core. It holds no model formulas of its own.
- **`src/workbook` adapts:** it reads sheets into arrays, calls the facade and writes results. It does not compute, and never silently transforms a statistical or regulatory assumption.

```text
Excel sheets / buttons / workbook events
          │
          ▼
src/workbook  ──▶  src/modules (facade)  ──▶  src/core
                         │                       ▲
src/classes  ◀───────────┘                       │
tests/       ────────────────────────────────────┘ (may test core directly)
examples/    ──▶  src/modules only
```

## Tests and examples

| Location | Holds |
| --- | --- |
| `tests/modules/` | The regression harness `TEST_Harness` and the case modules `TEST_CoreCases`, `TEST_WorkbookCases`, `TEST_HashCases`, `TEST_ImportCases`, `TEST_DataCases`, `TEST_DecayCases`; the generated modules `TEST_Fixtures` and `TEST_DecayData` (never edited by hand) |
| `tests/fixtures/` | Synthetic data-contract panels, rate series and control totals (`data_contract/`); decay fixtures and their generator (`decay/`) |
| `tests/expected/` | Hand-computed data-contract expectations (`data_contract/`); independent decay expected values with provenance and their generator `make_expected.py` (`decay/`) |
| `examples/modules/` | `EX_DecayExample`, which calls only the `IRRBB_Decay` facade on a `DecayExample` sheet the template does not have yet ([#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36)) |

See [`tests/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/tests/README.md) and [`examples/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/examples/README.md).

## Tools

| Path | Purpose |
| --- | --- |
| `tools/check.py` | Gate runner for every static check |
| `tools/workbook/build_template.py` | Generates the macro-free template `src/workbook/IRRBB_Template.xlsx` |
| `tools/devbuild/build_dev_workbook.py` | Builds the development workbook `build/IRRBB_Dev.xlsm` |
| `tools/devbuild/fixture_module.py` | Writes `tests/modules/TEST_Fixtures.bas` |
| `tools/devbuild/make_large_panel.py` | Writes the large synthetic panel for timing the import |
| `tools/devbuild/lo_smoke.py` | Optional LibreOffice early warning; never Excel evidence |
| `tools/Sync-IRRBB-VBA.ps1` (`.cmd`, `-Downloads.cmd`) | Synchronizes source into an existing `.xlsm` |
| `tools/Export-IRRBB-VBA.ps1`, `tools/compare_vba_export.py` | Source round trip of a workbook against one commit |
| `tools/Certify-IRRBB.ps1` (`.cmd`) | One-command Excel evidence session |
| `tools/write_excel_evidence.py`, `tools/check_excel_evidence.py`, `tools/excel_evidence.py` | Write and validate the evidence bundle offline |
| `tools/vba-projects.json` | The production and development component sets |
| `tools/setup_repository.py` | Compares the repository settings with `docs/repository-settings.json` |
| `tools/check_issues.py` | Audits open issues against the triage rules |

See [`tools/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/tools/README.md).

## Docs

| Document | Authoritative for |
| --- | --- |
| [`docs/REPOSITORY_STRUCTURE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/REPOSITORY_STRUCTURE.md) | Profile, placement, dependency direction, units boundary |
| [`docs/WORKBOOK_CONTRACT.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/WORKBOOK_CONTRACT.md) | Sheets, CodeNames, named areas, result status |
| [`docs/EXCEL_EVIDENCE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/EXCEL_EVIDENCE.md) | The Excel evidence record |
| [`docs/GOVERNANCE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/GOVERNANCE.md) | Branches, pull requests, issue triage, definition of done |
| [`docs/VBA_HOUSE_STYLE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/VBA_HOUSE_STYLE.md) | How VBA is written |
| [`docs/methodology/DATA_CONTRACT.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/DATA_CONTRACT.md) | Input data, validation, segmentation, lineage |
| [`docs/methodology/MODEL_CONTRACTS.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md) | Model specifications and the regulatory overlay |
| [`docs/methodology/TEST_CASES.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/TEST_CASES.md) | Registered numerical cases, provenance and tolerances |
| [`docs/methodology/SOURCES.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md) | Source register and verification status |
| [`docs/Milestones/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/README.md) | Milestone guides v0.1.0 to v1.0.0 |

Root documents: [`INSTALLATION.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/INSTALLATION.md) (setup and import), [`CONTRIBUTING.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/CONTRIBUTING.md) (contribution workflow), [`RELEASING.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/RELEASING.md) (integration and release), [`SECURITY.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/SECURITY.md) and [`CHANGELOG.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/CHANGELOG.md).

## Placement rules

1. VBA components live only in `src/core/`, `src/modules/`, `src/classes/`, `src/workbook/`, `src/forms/`, `tests/` or `examples/` (enforced).
2. Standard modules carry their role prefix: `CORE_`, `IRRBB_`, `WB_`, `TEST_`, `EX_` (enforced).
3. A Public name is declared in one standard module only (enforced by `tools/check_vba_public_api.py`).
4. Test and example modules never go into the production import set.
5. Fixtures are synthetic; real balances, rates, accounts or segments are never committed.
6. Workbooks are built from source and never committed; the one exception is the template `src/workbook/IRRBB_Template.xlsx`, which may contain no VBA project and no document properties (enforced).
7. Every VBA component lies in a directory the synchronizer reads and is listed in `tools/vba-projects.json`; every template sheet and the workbook itself have a document module `src/workbook/<CodeName>.cls` (enforced).

## Public API

A VBA `Public` declaration is not automatically supported API. **Supported** means a declaration in `src/modules/` listed in `PUBLIC_API.txt`; changing one is a contract change. Everything in `src/core/` is in-project only; test and example modules are never supported.

### `IRRBB_Import`

| Kind | Name | Returns |
| --- | --- | --- |
| Function | `IRRBB_ImportData(accountsPath, ratesPath, firstMonthEnd, lastMonthEnd, rateSeries, includedSegments, closuresAttested, toolkitCommit, [controlTotalsPath])` | `Long` |
| Function | `IRRBB_ImportTotals()` | `Variant` |
| Function | `IRRBB_ImportOutcomes()` | `Variant` |
| Function | `IRRBB_ImportFindings()` | `Variant` |
| Function | `IRRBB_ImportWarnings()` | `Variant` |
| Function | `IRRBB_ImportLineage()` | `Variant` |

### `IRRBB_Decay`

| Kind | Name |
| --- | --- |
| Const | `IRRBB_DECAY_MODEL_VERSION = "DECAY-1.0-draft"` |
| Function | `IRRBB_DecayVersion() As String` |
| Sub | `IRRBB_DecayFit(segment, currencyCode, dates(), balances(), estStart, estEnd, breakDates, confidence, cutoff, fit(), mpa(), runoff(), median(), kappa(), resid(), diag())` |
| Sub | `IRRBB_DecayOverlay(segment, mpa(), overlay(), ovInfo(), ovLabel)` |
| Sub | `IRRBB_DecayBacktest(dates(), balances(), fit(), testEnd, maxHorizon, pairs(), exceed(), summary())` |
| Enum | `IRRBB_DecayFitField`, `IRRBB_DecayDiagField`, `IRRBB_DecayOverlayField`, `IRRBB_DecayBacktestField` (index layouts of the output vectors) |

The exact normalized signatures are in `PUBLIC_API.txt`; `python tools/check.py` compares the explicit public declarations with it.

## Units at the facade

| Quantity | Canonical form |
| --- | --- |
| Interest rates and spreads | Decimal per annum (`0.0125` = 1.25 %) |
| Rate shocks | Decimal, signed: positive = rates up |
| Dates | VBA `Date` values, observation dates at month end |
| Balances | Currency units as `Double`, with the ISO currency code carried alongside; no FX conversion in the core |
| Shares and probabilities | Decimal in `[0, 1]` |
| Horizons and maturities | Whole months |
| Arrays | One observation per element, ascending date order, stated lower bound |

A value that crosses the facade in any other unit is a defect, not a convention.

**Related pages:** [Getting Started](Getting-Started) · [Workbook Guide](Workbook-Guide) · [Data Import](Data-Import) · [Decay Model](Decay-Model) · [Test Catalogue](Test-Catalogue) · [Development Workflow](Development-Workflow)
