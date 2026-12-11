# 🔀 Statistical vs Regulatory

K-IRRBB-NMDs keeps what the data say apart from what a regulation allows. The models estimate behavior from data; a separate regulatory overlay then constrains what may be used for regulatory repricing assumptions, citing each rule's source and verification status. The overlay never changes a fitted parameter, and both layers are always reported. A statistical decay horizon is never evidence that a repricing assumption is permitted.

> [!NOTE]
> This wiki is a guide, not policy. Where a page differs from the repository, the repository wins. The governing document for this page is the [model contracts, econometric fit vs regulatory overlay](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md#regulatory-overlay), with the [methodology roadmap](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/README.md#regulatory-overlay) and the [source register](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md).

## The principle

The model contracts end with the principle I follow:

> State the equation, the data it sees and the constraint it must meet; reject what fails, and keep what the data say apart from what a regulation allows.

In practice this means three separations:

1. **Fit versus overlay.** Estimated results and regulatory constraints are separate layers.
2. **Internal measurement assumptions versus standardized method assumptions.** The methodology roadmap requires them to be kept apart.
3. **Evidence of rules versus evidence of fit.** Regulatory rule versions and sources are attached to test evidence, not inferred from the econometric output.

## The two layers

| Layer | Content | Source |
| --- | --- | --- |
| **Fit** | Estimated parameters, profiles and bands from the data | The data and the methods cited (`ECO-*`) |
| **Overlay** | Constraints on what may be used for regulatory repricing assumptions | `REG-1`, `REG-2`, `REG-3` |

The overlay produces a **separate, constrained profile**, labeled with the source ID and verification status of each constraint applied. The contracts define four overlay steps:

| Step | Rule | Source | Status |
| --- | --- | --- | --- |
| 1 | Non-core amount in the overnight bucket, not month 1 | `REG-1` ¶114 | Verified |
| 2 | Core-share cap per segment: 90%, 70%, 50% | `REG-1` ¶113, Table 2 | Verified |
| 3 | Average-maturity cap on the core: 5, 4.5, 4 years | `REG-1` ¶115, Table 2 | Verified |
| 3 | EU 5-year cap on the weighted average repricing date of NMDs, whole portfolio per currency | `REG-2` ¶111 | Verified; portfolio-level, **not applied** by the per-segment overlay (#35) |
| 4 | Supervisory scenarios (six EVE, two NII) and post-shock floor | `REG-3` Art. 1(1)–(2), 3(7), 4(1) | Verified; shock sizes per currency **not yet verified** |

`REG-3` contains no cap on the average repricing maturity of NMDs (Articles 1–6 and Annex, verified). Steps 1–3 with the `REG-1` caps are built in the draft decay model; step 4 is specified, not built. Details: [Core Deposit Caps](Core-Deposit-Caps) and [EVE and NII Scenarios](EVE-and-NII-Scenarios).

## Why a decay horizon is not compliance evidence

The decay model answers a statistical question: how fast could this balance run off at a 99% confidence level? Its cutoff (120 months, decision 8), its core share $MPA(1)/B_{t_0}$ and its core mean life are properties of the data and the method.

Whether a bank may **assume** a given repricing profile is a different question, answered by a regulatory text, for a given framework, in a given scope. A long, well-fitted decay horizon does not answer it:

- The fit can exceed a cap. If the fitted core share is 95% for a retail transactional segment, the `REG-1` cap of 90% binds and the overlay scales the core down (step 2). The fitted 95% is still reported, unchanged.
- A cap can have a different scope from the model. The EU 5-year cap (`REG-2` ¶111) bounds the whole portfolio of retail, non-financial wholesale and operational deposits in each currency, core and non-core together, so a per-segment decay profile cannot show compliance with it on its own.
- Applicability is a separate decision. Which framework applies, and how regulatory categories map to data segments, must be known before a rule is applied. For example, `WHS_NFC` covers only the non-financial part of `REG-1` wholesale. Applicability decisions are tracked in [#35](https://github.com/danielep71/K-IRRBB-NMDs/issues/35) for the [v0.7.0 milestone](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.7.0.md).

## Rules the toolkit follows

- **The overlay never changes a fitted parameter.** It writes a new profile; the fit stays as estimated.
- **Both layers are always reported**, so the effect of each constraint is visible and the two profiles reconcile to the same notional.
- **Provisional means provisional.** An overlay resting on an unverified source is shown as provisional and may not be presented as compliant.
- **No implementation from unverified provisions.** A regulatory rule may be implemented only from a verified provision, recorded with its exact location and version.
- **Run settings are not regulation.** A customer-rate floor, if configured, and the default ±200 basis-point shocks of decision 10 are run settings, reported separately from the fit and not attributed to any source.
- **Constraints are rejected, not clipped, inside the fit.** In the rate model a candidate that breaks $0 \le \beta \le 1$ or $-1 < \lambda < 0$ is rejected. Those bounds are model constraints, not regulatory ones.

## Who decides compliance

Not the toolkit. Acceptance, regulatory compliance and model-risk sign-off happen outside it ([non-goals](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/REPOSITORY_STRUCTURE.md#non-goals)). The decay model, including its `REG-1` overlay, is a draft (`DECAY-1.0-draft`), not validated, and under review in [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36).

---

**Related pages:** [Core Deposit Caps](Core-Deposit-Caps) · [EVE and NII Scenarios](EVE-and-NII-Scenarios) · [Behavioral Modeling](Behavioral-Modeling) · [Regulatory Sources](Regulatory-Sources) · [Decay Model](Decay-Model) · [Open Items and Limitations](Open-Items-and-Limitations)
