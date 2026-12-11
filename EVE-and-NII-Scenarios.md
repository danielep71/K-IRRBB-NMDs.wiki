# 📈 EVE and NII Scenarios

The verified EU regulation `REG-3` (Delegated Regulation (EU) 2024/856) names six supervisory shock scenarios for the economic value of equity (EVE) and two for net interest income (NII), and sets a lower bound on post-shock rates. It is verified for those provisions, but not for the shock sizes per currency. Until those are verified, the toolkit's scenario runs use default shocks that I set. This page covers what the repository verifies and how the toolkit's own scenarios relate to it.

> [!NOTE]
> This wiki is a guide, not policy. Where a page differs from the repository, the repository wins. The governing documents for this page are the [model contracts, scenarios](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md#scenarios), the [regulatory overlay](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md#regulatory-overlay) and the [source register](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md).

## Supervisory scenarios (REG-3, verified)

`REG-3` Article 1(1)–(2), p. 2:

| Scenario | EVE | NII |
| --- | :---: | :---: |
| Parallel up | ✔ | ✔ |
| Parallel down | ✔ | ✔ |
| Steepener | ✔ | |
| Flattener | ✔ | |
| Short rates up | ✔ | |
| Short rates down | ✔ | |

`REG-3` is Commission Delegated Regulation (EU) 2024/856 of 1 December 2023, published in OJ L on 24.4.2024 and in force on the twentieth day after publication, 14 May 2024 (title, OJ header p. 1; Article 6, p. 5; verified).

## Post-shock floor (REG-3, verified)

`REG-3` Article 3(7), p. 4, extended to NII by Article 4(1), p. 5. After a shock, the rate at maturity $m$ (in years) may not fall below

$$F(m) = \min(-150 + 3m,\ 0) \ \text{basis points}$$

The bound starts at −150 basis points and rises by 3 basis points per year of maturity until it reaches 0. Where the observed rate is already lower than $F(m)$, the observed rate replaces the bound.

![Shocked yield curves and the post-shock floor: the six EUR scenarios on an illustrative base curve, with a close-up of the first three years where the floor binds](images/irrbb-shocked-curves-floor.png)

The chart applies the six scenarios to one base curve and shows where the floor binds. Three things in it come from outside the verified register, so read it as orientation:

- **The base curve is illustrative**, from 0.25% overnight to about 2.5% at 25 years. It is not market data.
- **The shocks** use the shapes in BCBS d368, Annex 2, and the EUR sizes in d368, Table 1 (parallel 200, short 250, long 100 basis points). I read both on bis.org on 2026-12-11; neither is in the register yet.
- **The floor** is the verified one above. On this curve it binds only for parallel down and short rates down, below about one year.

## What is not verified or not covered

| Item | Status in the repository |
| --- | --- |
| Shock sizes per currency | **Not yet verified**; supervisory shock runs stay provisional |
| Shape of each scenario across maturities | Not covered; the chart above follows BCBS d368, Annex 2, which is not yet in the register |
| Outlier-test thresholds, what constitutes a large decline | Not covered |
| Other common modeling and parametric assumptions | Not covered, apart from the floor and the absence of an NMD maturity cap |

Verification of the remaining provisions is tracked in [#35](https://github.com/danielep71/K-IRRBB-NMDs/issues/35).

## The toolkit's scenarios

A toolkit scenario is a market-rate path per currency, set relative to the market rate $r^m_{t_0}$ observed at the forecast origin, for months $k = 1, \dots, H$:

| Scenario | Path |
| --- | --- |
| Base | $r^m_{t_0}$, held flat |
| Parallel up / down | $r^m_{t_0} \pm \Delta$ from the first month, held |
| Ramp up / down | $r^m_{t_0} \pm \Delta \cdot \min(k, 12)/12$ |

The shock size $\Delta$ is a run setting, recorded with the results.

**Decision 10.** I decided on 2026-10-08, in issue #9, that the default scenario shocks are base, parallel and 12-month ramp, **±200 basis points**, until the `REG-3` shock sizes per currency are verified. The ±200 basis points is my default, not a figure taken from `REG-3`.

## How the two relate

- **The supervisory scenarios and floor are an overlay**, not part of the fit. They are applied in the regulatory overlay layer for scenario runs (model contracts, overlay step 4), labeled with source and status ([Statistical vs Regulatory](Statistical-vs-Regulatory)).
- **Rate scenarios reach the behavioral models only through the rate and stable-amount models.** The rate model iterates its fitted equation forward along the path; the stable-amount model lets its rate predictors follow the path.
- **The decay model has no rate input.** Rate scenarios cannot change a decay profile, and every decay result states this limitation.
- **The toolkit does not compute EVE or NII.** It produces behavioral assumptions that an IRRBB system consumes ([non-goals](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/REPOSITORY_STRUCTURE.md#non-goals)).

## Status

Scenario runs and the supervisory scenario overlay are **specified, not built**. The only model built so far is the draft decay model (`DECAY-1.0-draft`, not validated, [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36)), and it has no rate input. Scenarios and regulatory overlays are planned for the [v0.7.0 milestone](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.7.0.md).

---

**Related pages:** [IRRBB Overview](IRRBB-Overview) · [Regulatory Sources](Regulatory-Sources) · [Behavioral Modeling](Behavioral-Modeling) · [Statistical vs Regulatory](Statistical-vs-Regulatory) · [Roadmap](Roadmap) · [Open Items and Limitations](Open-Items-and-Limitations)
