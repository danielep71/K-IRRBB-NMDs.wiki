# 🚀 Getting Started

This page takes you from a clean Windows machine to a built development workbook, a harness run and a one-command Excel evidence session for one commit. It follows [`INSTALLATION.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/INSTALLATION.md), [`tools/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/tools/README.md) and [`docs/EXCEL_EVIDENCE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/EXCEL_EVIDENCE.md); where this page and those documents differ, the repository wins.

> [!IMPORTANT]
> There is **no validated model**. The repository holds the data import, the workbook template, the regression harness, the tooling and the draft decay model under review in [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36). VBA executes with your Office permissions: review the exact source, follow your organization's macro policy and never enable macros in an untrusted workbook.

## Prerequisites

| Tool | Needed for |
| --- | --- |
| Git | Cloning and all repository work |
| Python 3.11 or later | `python tools/check.py`, the development-workbook builder and the evidence validator; standard library only, no packages |
| Node.js 20 or later | Optional: local label-catalog checks |
| Microsoft Excel for Windows, 64-bit | VBA compile, the regression harness, the data import and the evidence session; not needed for the static checks |

### Supported hosts

I decided the host support on 2026-10-08 in [#3](https://github.com/danielep71/K-IRRBB-NMDs/issues/3).

| Host | Support level |
| --- | --- |
| Microsoft 365 or Excel 2016 and later, Windows, 64-bit | Supported target |
| Same versions, Windows, 32-bit | Best effort: kept compiling, not certified |
| Excel for Mac, Excel for the web, Excel 2013 and earlier | Not supported |

**VBA references:** only the four defaults of a new workbook: *Visual Basic For Applications*, *Microsoft Excel 16.0 Object Library*, *OLE Automation* and *Microsoft Office 16.0 Object Library*. The workbook has no runtime dependency beyond Excel and VBA.

### Trust access to the VBA project object model

| Route | Needs Trust access? |
| --- | --- |
| Development-workbook builder (`tools/devbuild/build_dev_workbook.py`) | No |
| Synchronizer (`tools/Sync-IRRBB-VBA.cmd`, `Sync-IRRBB-VBA.ps1`) | Yes |
| Source export (`tools/Export-IRRBB-VBA.ps1`) | Yes |
| One-command evidence session (`tools/Certify-IRRBB.cmd`, `Certify-IRRBB.ps1`) | Yes, already on for the whole session; the script reads it and never changes it |

The setting lets any code with access to Excel's object model read and change VBA projects. Enable it only while running these scripts, on a machine you control, and turn it off afterwards ([`SECURITY.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/SECURITY.md)). The workbook's VBA project must not be password-locked.

## Get the source

Use a Git clone and switch to the active release branch, which [`RELEASING.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/RELEASING.md#current-status) names (at present `release/v0.3.0`):

```powershell
git clone https://github.com/danielep71/K-IRRBB-NMDs.git
cd K-IRRBB-NMDs
git switch release/v0.3.0
```

- Do not use **Code → Download ZIP**: `.gitattributes` excludes repository plumbing from GitHub archives, so a ZIP is not a complete checkout and the checks will not behave as documented.
- Do not download single modules through GitHub's **Raw** view: it serves the LF form stored in Git, while a clone checks VBA files out with the CRLF line endings the VBE expects.

## Run the static checks

```powershell
python tools/check.py
python tools/check.py --ci                     # also requires a clean working tree
python tools/check.py --ci --base <base-sha>   # a pull request's full range
```

All gates must pass. They are static: they never compile VBA, run Excel or validate a model. Passing them is **not** evidence of correct IRRBB calculations.

## Build the development workbook

```powershell
python tools/devbuild/build_dev_workbook.py   # writes build/IRRBB_Dev.xlsm
```

The builder takes the macro-free template and adds the VBA project from the checkout: every `.bas` under `src/core/`, `src/modules/`, `src/workbook/`, `tests/modules/` and `examples/modules/`, unchanged, with the document modules. It stamps the commit on the `Readme` sheet; a tracked change, or an untracked file in those folders, stamps the build as not evidence-grade. It needs neither Excel automation nor Trust access. Built workbooks are never committed.

Then, in Excel:

1. Open `build/IRRBB_Dev.xlsm` and enable macros.
2. Run **Debug → Compile VBAProject**; it must complete with no error.
3. On the `Checks` sheet, click **Run tests**.

If Excel rejects or strips the embedded project, fall back to the manual import order in [`INSTALLATION.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/INSTALLATION.md#manual-import) on `src/workbook/IRRBB_Template.xlsx`, and report the failure in an issue.

## Run the harness

**Run tests** runs `TEST_Harness.RunTests`, which executes every case of the register in order and writes one row per case and one per assertion to `Checks`. A case is `PASS` only when it made at least one assertion and all passed; a registered case without a VBA implementation is `NOT RUN`, never `PASS`. On the `v0.2.0` release commit `ad04106` the run gave 22 `PASS` and 14 `NOT RUN` of 36 registered cases, with 1405 of 1405 assertions passing. See [Test Catalogue](Test-Catalogue).

## Import data

On `Config`, fill the account and rate file paths (or use **Choose account file** and **Choose rate file**, and optionally **Choose control totals file**), the data window and the rate series, select the segments on `Segments`, set the closure attestation to `Yes` and click **Import data**. The result appears on `DataSummary`. The import refuses to run without the source commit in `Readme!B5`, which the builder writes. See [Data Import](Data-Import) and [Workbook Guide](Workbook-Guide).

## Update an existing workbook

To bring a workbook saved from the template (or an earlier build) up to the checkout, close it and drag it onto `tools/Sync-IRRBB-VBA.cmd`, or run:

```powershell
tools\Sync-IRRBB-VBA.cmd "C:\path\to\IRRBB.xlsm"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\Sync-IRRBB-VBA.ps1 -WorkbookPath "C:\path\to\IRRBB.xlsm"
```

The synchronizer asks whether the workbook is a production or a development workbook (or takes `-Mode Production` / `-Mode Development`) and replaces the VBA components without touching sheets or data. A change to a sheet layout does not reach an existing workbook; such a workbook is rebuilt from the current template. Afterwards run **Debug → Compile VBAProject**.

## Run the one-command Excel session

`tools/Certify-IRRBB.ps1` runs all 13 required stages of [`docs/EXCEL_EVIDENCE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/EXCEL_EVIDENCE.md#one-command-session) for the checked-out commit and writes a bundle of logs next to the checkout. It needs Python 3.11 or later and Trust access already on, and refuses a working tree with changes. Check out the candidate in a clean tree and double-click `tools\Certify-IRRBB.cmd`, or run:

```powershell
git fetch origin
git switch --detach FULL_SHA
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\Certify-IRRBB.ps1
```

Leave Excel alone until the run ends: a click in a sheet during a run can change the state it records. Validate the bundle offline:

```powershell
python tools/check_excel_evidence.py --bundle ..\irrbb-evidence-SHORTSHA --candidate-sha <sha>
```

The exit code is 0 only for `PASS`. See [Excel Evidence](Excel-Evidence).

## Optional: LibreOffice early warning

```powershell
python tools/devbuild/lo_smoke.py
```

It runs the harness in headless LibreOffice. LibreOffice is not a supported host and this run is **never** Excel evidence.

## Troubleshooting

| Symptom | Check first |
| --- | --- |
| `tools/check.py` fails on a clean clone | Python 3.11+ is on `PATH`, and the checkout is a Git clone, not a ZIP |
| `tools/check.py --ci` fails locally | The working tree is clean and every change is committed |
| `tools/check.py` reports CRLF in Git | Renormalize with `git add --renormalize .` and commit the result separately |
| Compile error or missing procedure | All components come from one commit, and the required references are set |
| Ambiguous name | Remove duplicate or older copies of a component |
| Security warning | Verify the source origin and organizational macro settings |

**Related pages:** [Repository Map](Repository-Map) · [Workbook Guide](Workbook-Guide) · [Data Import](Data-Import) · [Test Catalogue](Test-Catalogue) · [Excel Evidence](Excel-Evidence) · [Development Workflow](Development-Workflow)
