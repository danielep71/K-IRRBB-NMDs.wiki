# 🗺️ Roadmap

The roadmap runs from the repository foundation (v0.1.0) to the first validated NMD application (v1.0.0). Each milestone answers one question and has a guide with its objective, scope, exit criteria, tracked issues, exclusions and release evidence. I approved the reference roadmap on 2026-10-09. The governing documents are [`docs/Milestones/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/README.md) and the guide of each milestone; GitHub issues hold current status. Where this page differs, the repository wins.

## Milestones

| Milestone | Question it answers | Main deliverable | Status | Due |
| --- | --- | --- | --- | --- |
| [v0.1.0 - Repository foundation](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.1.0.md) | What rules will guide development? | Architecture, baseline contracts, checks and governance | Closed on 2026-10-09; no release | — |
| [v0.2.0 - Workbook, data and Excel tests](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.2.0.md) | How do the workbook, data and tests become operational? | Reproducible Excel application foundation and controlled data import | Released as `v0.2.0` on 2026-12-10, tag on `ad04106` | — |
| [v0.3.0 - Decay model](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.3.0.md) | How do we describe aggregate balance runoff? | Decay engine verified against independent references | In progress; open issue [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36) | 2027-01-15 |
| [v0.4.0 - Interest-rate model](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.4.0.md) | How do customer rates respond to market rates? | Rates model with estimation, diagnostics and simulation | Planned; open issue [#33](https://github.com/danielep71/K-IRRBB-NMDs/issues/33) | 2027-01-29 |
| [v0.5.0 - Stable-amount model](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.5.0.md) | How much of the existing balance persists over time? | Stable model with consistent cohort aggregation | Planned; open issue [#34](https://github.com/danielep71/K-IRRBB-NMDs/issues/34) | 2027-02-26 |
| [v0.6.0 - Integrated calibration and backtesting](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.6.0.md) | How do the models work together? | Integrated, reproducible calibration and backtesting | Planned; open issue [#37](https://github.com/danielep71/K-IRRBB-NMDs/issues/37) | 2027-03-26 |
| [v0.7.0 - Scenarios and regulatory overlays](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.7.0.md) | How do we apply relevant scenarios and constraints? | Consistent scenarios and constraints traceable to their sources | Planned; open issues [#35](https://github.com/danielep71/K-IRRBB-NMDs/issues/35) and [#26](https://github.com/danielep71/K-IRRBB-NMDs/issues/26) | 2027-04-30 |
| [v0.8.0 - User workflow and ALM export](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.8.0.md) | How does a user operate the application and export results? | User workflow, persistence and ALM export | Planned; no issue open yet | No date |
| [v0.9.0 - Release candidate](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.9.0.md) | Is the complete application ready for release? | Frozen, qualified candidate with complete evidence | Planned; no issue open yet | No date |
| [v1.0.0 - First validated NMD application](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v1.0.0.md) | What product do we accept and release? | First stable NMD application within its stated limits | Planned; no issue open yet | No date |

Due dates are those of the GitHub milestones; the guides themselves do not set delivery dates. Closing a milestone does not by itself authorize an integration into `main`, a tag, a release, distribution or a visibility change.

## The current milestone: v0.3.0

The decay model merged into the release branch is a draft. v0.3.0 reviews and consolidates it: series preparation, estimation, the profile, the open decisions of #36, independent numerical cases, a repeatable worked example with its `DecayExample` sheet, and Windows 64-bit Excel evidence on the exact commit. Statistical outputs stay separate from regulatory constraints, which are verified and delivered in v0.7.0. See [Decay Model](Decay-Model).

## Delivery order and prerequisites

- v0.2.0 provides the data, the Excel host foundation and the test harness in which the cases of all three models run.
- Decay precedes Rates and Stable in the delivery sequence; this does not make Rates mathematically depend on the Decay formula.
- v0.6.0 requires all three models and an explicit composition contract (#37).
- v0.7.0 adds coordinated scenarios and applicable constraints; v0.8.0 completes the user workflow; v0.9.0 consolidates the evidence before v1.0.0 acceptance.
- The methodological amendments #32 to #37 must precede the implementations they affect. Umbrella issue #26 is assigned to v0.7.0, but that does not defer the earlier models' prerequisites.

## Common completion requirements

- **Synthetic data and provenance:** committed examples and evidence are reproducible and contain no confidential real data.
- **Independent references:** expected values never come from the model under test; sources, versions, seeds and tolerances are recorded.
- **Excel evidence:** compilation, tests and scenarios run on the agreed host and are tied to the exact commit. Static CI and LibreOffice do not replace these checks.
- **Errors and results:** an error never produces a `PASS`; outdated results never appear current; the primary and any cleanup error are both preserved.

## Scope of v1.0.0

The v1.0.0 scope is the behavioral application for non-maturity deposits. A full banking-book EVE/NII engine or a vendor-specific integration requires separately approved scope. "Validated" means the checks defined for this project, scope, source and documented environments; it is not regulatory approval and does not replace a bank's own internal validation.

**Related pages:** [Open Items and Limitations](Open-Items-and-Limitations) · [Decay Model](Decay-Model) · [Development Workflow](Development-Workflow) · [Behavioral Modeling](Behavioral-Modeling) · [Home](Home)
