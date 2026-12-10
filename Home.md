<div align="center">

# 🏦 K-IRRBB-NMDs Wiki

**Non-maturity deposit behavioral models for IRRBB in Excel VBA**

[![Scope](https://img.shields.io/badge/Scope-Non--maturity_deposits-2DE3A7?style=flat-square)](Non-Maturity-Deposits)
[![Excel](https://img.shields.io/badge/Excel-Windows_64--bit-217346?style=flat-square)](Excel-Evidence)
[![Release](https://img.shields.io/badge/Release-0.2.0-2ea44f?style=flat-square)](https://github.com/danielep71/K-IRRBB-NMDs/releases/tag/v0.2.0)
[![Harness](https://img.shields.io/badge/Harness-22_PASS_·_1405_checks-0969da?style=flat-square)](Test-Catalogue)
[![Next](https://img.shields.io/badge/In_progress-v0.3.0_Decay_model-6e7781?style=flat-square)](Roadmap)
[![License](https://img.shields.io/badge/License-MPL_2.0-3f4551?style=flat-square)](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/LICENSE)

</div>

> 📌 **Guide, not policy.** The versioned documents in the
> [repository](https://github.com/danielep71/K-IRRBB-NMDs) govern: the
> [README](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/README.md), the
> [methodology](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/README.md)
> and [INSTALLATION.md](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/INSTALLATION.md).
> Where a wiki page differs from them, the repository wins.

K-IRRBB-NMDs builds transparent, independently tested behavioral models for
**non-maturity deposits** (current and savings accounts) as they enter
Interest Rate Risk in the Banking Book (IRRBB): how much of a deposit balance
is stable, how fast it runs off, and how its customer rate follows market
rates. It is an Excel workbook built from reviewed, exported VBA source: no
add-in, no DLL, no installer, and only synthetic data in the repository.
Other IRRBB behavioral assumptions, such as loan prepayment, are out of scope.

**Status: version 0.2.0 released on 2026-12-10** (tag `v0.2.0`). It delivers
the macro-free workbook template, the CSV data import with validation,
reconciliation and lineage, and the VBA regression harness, certified in
Windows Excel 64-bit on the release commit: all 13 stages of the one-command
evidence session passed, with 22 cases PASS and 1405 of 1405 assertions. The
decay model is present as a **draft, not validated**; milestone **v0.3.0 -
Decay model** (due 2027-01-15) validates it in
[#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36). The rate
pass-through and stable-amount models are specified, not built. See
[Roadmap](Roadmap) and [Open Items and Limitations](Open-Items-and-Limitations).

---

## ⚖️ Regulation

What the rules and the literature say about IRRBB and non-maturity deposits,
with the verification status of every source. Read the first three pages in
order: IRRBB as a whole, then non-maturity deposits, then the decay model.

| Page | What it covers |
| --- | --- |
| [IRRBB Overview](IRRBB-Overview) | IRRBB as a whole: the at-a-glance poster, EVE and NII, sources of risk, shock scenarios, from balance sheet to result |
| [Non-Maturity Deposits](Non-Maturity-Deposits) | Why NMDs need assumptions, what K-IRRBB-NMDs covers, segments, core and non-core |
| [Decay Model](Decay-Model) | The first model: specification, contract decisions, implementation and status |
| [Regulatory Sources](Regulatory-Sources) | The source register and which sources are verified |
| [Core-Deposit Caps](Core-Deposit-Caps) | The standardized caps on core share and average maturity |
| [EVE and NII Scenarios](EVE-and-NII-Scenarios) | Shock scenarios and the post-shock floor |
| [Behavioral Modeling](Behavioral-Modeling) | Rate pass-through, stable amount and decay as concepts |
| [Statistical vs Regulatory](Statistical-vs-Regulatory) | What the data say versus what a regulation allows |

## 🗂️ Repository

How the workbook, the data import, the models and the evidence work, and how
the project is developed.

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Prerequisites, building the workbook, running the tests |
| [Repository Map](Repository-Map) | Directories, source layers and the public API |
| [Workbook Guide](Workbook-Guide) | The template, its sheets, names and statuses |
| [Data Import](Data-Import) | The CSV data contract, validation, reconciliation and lineage |
| [Test Catalogue](Test-Catalogue) | Registered and built test cases, provenance and tolerances |
| [Excel Evidence](Excel-Evidence) | The 13-stage Excel session and the latest record |
| [Development Workflow](Development-Workflow) | Branches, pull requests, reviews, integration and releases |
| [Roadmap](Roadmap) | Milestones v0.1.0 to v1.0.0 |
| [Open Items and Limitations](Open-Items-and-Limitations) | Open issues and known limits |
