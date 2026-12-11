# 📉 Decay Model

This page follows [Non-Maturity Deposits](Non-Maturity-Deposits) and focuses on the first model K-IRRBB-NMDs builds. The decay model answers one question: how fast could a segment's aggregate balance run off, at a prudential confidence level? It fits the drift and volatility of monthly log balance changes, builds a minimum-probable-amount (MPA) profile, splits it into core and non-core, computes mean lives and scores the profile out of sample. The implementation is the draft **`DECAY-1.0-draft`**: it is **not validated** and is under review in [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36) (milestone v0.3.0). The governing documents are the decay section of [`docs/methodology/MODEL_CONTRACTS.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md#decay-model), [`src/core/CORE_Decay.bas`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/src/core/CORE_Decay.bas) and [`src/modules/IRRBB_Decay.bas`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/src/modules/IRRBB_Decay.bas); where this page differs, they win.

> [!WARNING]
> The decay harness cases pass in Excel; that does not validate the model. I have not yet reviewed the expected values in `tests/expected/decay/`. Nothing yet builds the aggregate series from an accepted import: the caller supplies the series.

## Status

| Item | State |
| --- | --- |
| Model version | `DECAY-1.0-draft` (`IRRBB_DECAY_MODEL_VERSION`) |
| Contract | Accepted on 2026-10-08 in [#9](https://github.com/danielep71/K-IRRBB-NMDs/issues/9); decisions 11–15 added on 2026-12-10 ([#303](https://github.com/danielep71/K-IRRBB-NMDs/pull/303)) |
| Code | `CORE_Math`, `CORE_Decay`, `CORE_Overlay` (core); `IRRBB_Decay` (facade); `EX_DecayExample` (example) |
| Review | Open in [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36), milestone v0.3.0 |
| Validation | None. Harness cases passed in Windows Excel 64-bit on `ad04106` (`v0.2.0`) |

## Specification

Notation: $t$ is a month end, $B$ a balance in currency units, $h$ a horizon in whole months. The model runs per **segment × currency**; the minimum sample is 36 consecutive monthly log changes.

**1. Balance unit.** The aggregate balance $B_t = \sum_i B_{i,t}$ of the segment and currency, including new accounts. Censored disappearances (`W05`) reduce this total as supplied, so the estimate counts them as outflows (decision 11); their balance is reported in the lineage per month end. The contract also asks for a **censoring sensitivity** with every run: with $W_{t-1}$ the last balances of the accounts whose censored disappearance the lineage records at month end $t-1$, the log changes become $g^{\text{adj}}_t = \ln B_t - \ln(B_{t-1} - W_{t-1})$, and the MPA, the non-core share and the mean lives are recomputed from them, labeled as a sensitivity. **The sensitivity is specified, not yet built** ([#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36)). In production the series is the Balance column of `IRRBB_ImportTotals`; tests and examples pass synthetic series.

**2. Log changes** for consecutive month ends with $B > 0$:

$$g_t = \ln B_t - \ln B_{t-1}$$

**3. Structural breaks.** The caller of `IRRBB_DecayFit` declares the break dates. A break dated $D$ applies to the log change from the previous month end to $D$ (decision 12); every break applies to the segment and currency of the call, and the caller records its reason with the run. Each break enters as an impulse dummy $D_{k,t}$, estimated by OLS:

$$g_t = \mu + \sum_{k=1}^{K} \kappa_k D_{k,t} + e_t$$

$\hat\sigma$ is the residual standard deviation with $n - 1 - K$ degrees of freedom.

**4. Prudential drift.** Balance growth is never credited:

$$\mu^{*} = \min(\hat\mu, 0)$$

**5. Minimum probable amount** at confidence $c$ (contract value $c = 0.99$), with $z = \Phi^{-1}(1 - c)$:

$$MPA(h) = B_{t_0} \exp\!\left(\mu^{*} h + z\, \hat\sigma \sqrt{h}\right), \qquad h = 0, 1, \dots, H$$

Because $\mu^{*} \le 0$ and $z < 0$, $MPA(h)$ is non-increasing in $h$; the code still checks it.

The **median path** $B_{t_0} \exp(\mu^{*} h)$ is reported alongside: the same prudential drift with $z = 0$ (decision 13). It is labeled a **prudential** median because it never credits growth, so it is not the statistical median of the fitted model when $\hat\mu > 0$.

### Profile, core and mean life

With cutoff $H$ (contract value 120 months):

$$o_h = MPA(h-1) - MPA(h), \quad h = 1, \dots, H, \qquad \text{remainder } MPA(H) \text{ placed at month } H$$

so that $\sum_{h=1}^{H} o_h + MPA(H) = B_{t_0}$ (notional conserved).

| Measure | Definition |
| --- | --- |
| Non-core share | $1 - MPA(1) / B_{t_0}$ |
| Core amount | $MPA(1)$ |
| Mean life (months) | $L = \dfrac{\sum_{h=1}^{H} h\, o_h + H \cdot MPA(H)}{B_{t_0}}$ |
| Mean life of the core (months) | $L_{core} = \dfrac{\sum_{h=2}^{H} h\, o_h + H \cdot MPA(H)}{MPA(1)}$ |

### Diagnostics

$\hat\mu$, $\hat\sigma$, break coefficients, residual autocorrelation and normality tests, and the empirical $(1-c)$ quantile of the residuals next to the normal one. A normality rejection is reported; the normal quantile remains the contract until I decide otherwise. The conventions (decision 14):

| Diagnostic or boundary | Convention |
| --- | --- |
| Residual autocorrelation | Ljung–Box $Q$ with 12 lags, $\chi^2(12)$ |
| Normality | Jarque–Bera with population moments, $\chi^2(2)$ |
| Empirical quantile | Hyndman–Fan type 7 of $e_t / \hat\sigma$ at $1 - c$ |
| Confidence | $0.5 < c < 1$; any other value is a domain error |
| Cutoff | $H \ge 2$ months; a smaller cutoff is an input error |
| Volatility | $\hat\sigma = 0$ is rejected: no profile is produced |

### Backtest

Coefficients are estimated once on the estimation window $[T_s, T_e]$ and frozen. Each month end $u$ in the test window $(T_e, T_f]$ is a forecast origin. A pair (origin $u$, horizon $h$) with $u + h$ still in the window is an **exceedance** when

$$B_{u+h} < B_u \exp\!\left(\mu^{*} h + z\, \hat\sigma \sqrt{h}\right)$$

The **exceedance rate** is compared with the stated tail probability $1 - c$. The standard score uses horizons $h = 1, \dots, 12$ months (decision 15). The entry point accepts longer horizons, up to 120 months, for additional analyses, which are labeled as such and do not replace the standard score. A zero balance at a forecast origin is rejected; zero is accepted only as the last realized balance.

### Scope limits

- The decay model has **no rate input**: rate scenarios reach the behavioral profile only through the stable-amount and rate models. This limitation is stated with every decay result.
- The band leaves out parameter uncertainty in $\mu$ and $\sigma$.
- The `REG-1` overlay (`IRRBB_DecayOverlay`) is a separate, constrained profile and never changes a fitted parameter: non-core in the overnight bucket, the core-share cap (90 %, 70 %, 50 %) and the average-maturity cap (5, 4.5, 4 years) by cutoff reduction. The EU 5-year cap (`REG-2` ¶111, verified) is not applied: it bounds the whole portfolio per currency, which a per-segment overlay cannot test (#35). See [Core Deposit Caps](Core-Deposit-Caps).

## Implementation

`CORE_Decay` implements the specification above; `IRRBB_Decay` validates at the public boundary and delegates.

| Entry point | What it does |
| --- | --- |
| `IRRBB_DecayFit` | Fits the model on the estimation window; returns the fit vector, `mpa(0..H)`, `runoff(1..H)`, `median(0..H)`, `kappa()`, `resid()` and `diag()` |
| `IRRBB_DecayOverlay` | `REG-1` constrained profile from a fitted MPA path; bucket 0 is overnight; the label names each applied constraint with its source ID and verification status |
| `IRRBB_DecayBacktest` | Exceedance score of frozen fit parameters on the test window, horizons 1 to `maxHorizon` |
| `IRRBB_DecayVersion` | Returns `DECAY-1.0-draft` |

| Output vector | Fields |
| --- | --- |
| Fit (`IRRBB_DecayFitField`) | $\hat\mu$, $\mu^{*}$, $\hat\sigma$, $z$, confidence, $n$, $K$, origin, $B_{t_0}$, core, non-core share, mean life, core mean life, cutoff, first date |
| Diagnostics (`IRRBB_DecayDiagField`) | Ljung–Box lags, $Q$ and p-value; Jarque–Bera statistic and p-value; skewness; kurtosis; empirical quantile; normal quantile |
| Backtest summary (`IRRBB_DecayBacktestField`) | Origins, pairs, exceedances, rate, tail, maximum horizon |

### Input checks

Input is rejected with a controlled error (`CORE_ERR_INPUT`, `_DOMAIN`, `_SAMPLE`) below 36 log changes, on non-month-end dates, gaps, non-positive balances in the window, unknown segments, currencies outside the run allowlist, a confidence outside $(0.5, 1)$, a cutoff outside 2 to 1200 months, a break date that does not end a log change inside the estimation window or is not a `Date`, a duplicate break date and a zero residual standard deviation. A broken model invariant (monotonicity, notional conservation within relative $10^{-9}$) raises `CORE_ERR_INVARIANT`. Outputs are undefined after an error and must be discarded. The backtest facade accepts `maxHorizon` from 1 to 120.

## Contract decisions 11–15

On 2026-12-10 I took these decisions in [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36) and wrote them into [`MODEL_CONTRACTS.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md#decisions) ([#303](https://github.com/danielep71/K-IRRBB-NMDs/pull/303)). The header of `CORE_Decay.bas` now cites them as conventions fixed by the contract.

| # | Topic | Decision | In the code |
| --- | --- | --- | --- |
| 11 | Censored disappearances (`W05`) | As supplied, so they count as outflows; a censoring sensitivity is reported with every run | Series as supplied: yes. Sensitivity: **not yet built** |
| 12 | Break dates | A break dated $D$ applies to the log change that ends at $D$ | Yes |
| 13 | Median path | $B_{t_0}\exp(\mu^{*} h)$, labeled a prudential median | Yes |
| 14 | Diagnostics and boundaries | Ljung–Box with 12 lags; Jarque–Bera; Hyndman–Fan type 7 quantile; $0.5 < c < 1$; $H \ge 2$; $\hat\sigma = 0$ rejected | Yes |
| 15 | Backtest horizons | 1 to 12 months as the standard score; longer horizons only as labeled additional analyses | Yes; the facade accepts up to 120 |

## Remaining work in #36

| Step | What it adds |
| --- | --- |
| Censoring sensitivity | Decision 11 in VBA, with a Python reference and a test case |
| Worked example | A `DecayExample` sheet in the workbook contract and the template, so `EX_DecayExample` runs in the development workbook |
| Verification | One hand-worked case, plus a standard-library second reading of every decay case, for my review |
| Evidence | A Certify run in Excel on the head of `release/v0.3.0` |

## Tests

| Case | Checks |
| --- | --- |
| `DEC-LOG-01` | Log changes, $\hat\mu$, $\hat\sigma$ with and without break dummies |
| `DEC-MPA-01` | $MPA(h)$ for $h = 0, \dots, 120$, and $z$ |
| `DEC-PROF-01` | Runoff, remainder, notional conservation, monotonicity |
| `DEC-LIFE-01` | Mean life of the profile and of the core |
| `DEC-CAP-01` | Overlay: core-share scaling and cutoff reduction |
| `DEC-E2E-01` | Full fit with a break dummy on a 168-month generated series, diagnostics, overlay and 12-horizon backtest |
| `DEC-ERR-01` | Rejected input raises the documented error |
| `OOS-FREEZE-01`, `OOS-LEAK-01`, `OOS-SCORE-01` | Frozen coefficients, no leakage, exceedance rate (decay parts) |

Expected values come from numpy and scipy, produced by `tests/expected/decay/make_expected.py` with provenance in each file. See [Test Catalogue](Test-Catalogue).

## Example

`EX_DecayExample` fits the model, applies the `REG-1` overlay and scores the test window through `IRRBB_Decay` only, on a synthetic series read from a `DecayExample` sheet. The template does not have that sheet yet.

---

← **Previous:** [Non-Maturity Deposits](Non-Maturity-Deposits)

**Related pages:** [Behavioral Modeling](Behavioral-Modeling) · [Statistical vs Regulatory](Statistical-vs-Regulatory) · [Core Deposit Caps](Core-Deposit-Caps) · [Data Import](Data-Import) · [Test Catalogue](Test-Catalogue) · [Open Items and Limitations](Open-Items-and-Limitations)
