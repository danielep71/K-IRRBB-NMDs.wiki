# 🧮 Behavioral Modeling

K-IRRBB-NMDs specifies three behavioral model families for non-maturity deposits: rate pass-through, stable amount and decay. Each answers a different question, uses a different technique and needs different data. All three produce **statistical** results from the data; regulatory constraints are applied afterwards, in a separate overlay. Only the decay model is built, as a draft; the rate and stable-amount models are specified, not built.

> [!NOTE]
> This wiki is a guide, not policy. Where a page differs from the repository, the repository wins. The governing documents for this page are the [model contracts](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md), the [methodology roadmap](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/README.md) and the [validation plan](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/VALIDATION_PLAN.md).

## At a glance

| | Rate pass-through | Stable amount | Decay |
| --- | --- | --- | --- |
| **Question** | How does the administered customer rate respond to the market rate? | What share of an existing balance is still there one month later, and how does that depend on observable drivers? | How fast could the segment's balance run off, at a prudential confidence level? |
| **Technique** | Long-run OLS relation, cointegration test, error-correction model | Balance-weighted fractional-response logit | Log balance changes, prudential drift, minimum probable amount |
| **Unit** | Segment average customer rate | Account transitions | Aggregate segment balance |
| **Minimum sample** | 60 consecutive monthly observations | 1,000 account transitions from at least 30 accounts | 36 consecutive monthly log changes |
| **Rate scenarios** | Iterate the fitted equation along the path | Rate predictors follow the path | No rate input |
| **Sources** | `ECO-1`, `ECO-2`, `ECO-3`, `ECO-4` | `ECO-5` | None cited |
| **Status** | Specified, not built | Specified, not built | Draft `DECAY-1.0-draft`, not validated ([#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36)) |

Every model runs per **segment × currency** (decision 1). Notation: $t$ is a month end, $B$ a balance, $r$ a rate as a decimal per annum, $h$ a horizon in whole months.

> [!WARNING]
> The `ECO-*` sources are registered in [`SOURCES.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md) but **not verified** against the published papers ([Regulatory Sources](Regulatory-Sources)).

## Rate pass-through

**Data.** The balance-weighted average customer rate $r^c_t$ of the **non-indexed** accounts in the segment and currency, and the market-rate series $r^m_t$ chosen for the run. Indexed accounts follow their contractual formula and are outside this model.

**Technique.**

1. Augmented Dickey–Fuller unit-root tests on both series, in levels and first differences (`ECO-2`).
2. Long-run relation by OLS: $r^c_t = \alpha + \beta\, r^m_t + u_t$.
3. Cointegration: an ADF test on the residuals $\hat u_t$, without a constant, against Engle–Granger critical values (`ECO-1`, `ECO-3`).
4. Short-run dynamics by OLS, as an error-correction model when cointegration is found:

   $$\Delta r^c_t = \sum_{i=0}^{p} \delta_i \Delta r^m_{t-i} + \sum_{j=1}^{q} \phi_j \Delta r^c_{t-j} + \lambda \hat u_{t-1} + \varepsilon_t$$

   with an asymmetric variant (separate up and down coefficients) only if a Wald test rejects symmetry at 5%, and a differences-only form when there is no cointegration.
5. Lags $p, q \le 3$, chosen by BIC among valid candidates (decision 3). Standard errors are HAC (`ECO-4`).

**Key assumptions and constraints.** $0 \le \beta \le 1$ and $-1 < \lambda < 0$. A candidate that violates a constraint is rejected, never clipped. $\beta = 1$ is used only if estimated, never imposed. If no candidate is valid, the model is not estimated and the run says so.

**Open before building.** Full dynamic-stability rules, tie-breaking and HAC settings ([#33](https://github.com/danielep71/K-IRRBB-NMDs/issues/33), v0.4.0).

## Stable amount

**Data.** Account-level balances at consecutive month ends, plus the predictors below, all known at the forecast date $t$ (point-in-time view).

**Technique.** For each account transition $t \to t+1$ with $B_{i,t} > 0$, the one-month survival share is

$$s_{i,t} = \frac{\min(B_{i,t+1},\, B_{i,t})}{B_{i,t}} \in [0, 1]$$

Its expectation is modeled as a fractional-response logit (`ECO-5`), $\mathbb{E}[s_{i,t} \mid x_{i,t}] = \Lambda(x_{i,t}'\theta)$, estimated by Bernoulli quasi-maximum likelihood with weights $B_{i,t}$, so the fit reproduces balance survival rather than account counts. The stable amount over $H$ months is

$$SA(H) = B_{t_0} \prod_{k=1}^{H} \bar s_k$$

**Predictors** (decision 4): rate spread, market-rate change, account age, size ($\ln B$), indexed flag, with backward elimination at 5% using robust Wald tests.

**Key assumptions.** Growth in an existing balance is not survival; new accounts enter only from their second month. Gaps and censored disappearances give no cash-out label. A migrating account counts in the segment of its starting month (decision 5). Non-convergence or separation is an error, never a result. The sign of the spread effect is reported, not imposed.

**Open before building.** Cohort versus aggregate compounding and fractional-logit conventions ([#34](https://github.com/danielep71/K-IRRBB-NMDs/issues/34), v0.5.0); the Stable-Decay integration that avoids counting runoff twice ([#37](https://github.com/danielep71/K-IRRBB-NMDs/issues/37)).

## Decay

**Data.** The aggregate balance $B_t = \sum_i B_{i,t}$ of the segment and currency, including new accounts, at consecutive month ends, plus any structural breaks the caller declares.

**Technique.**

$$g_t = \ln B_t - \ln B_{t-1}, \qquad g_t = \mu + \sum_k \kappa_k D_{k,t} + e_t$$

with impulse dummies $D_{k,t}$ for declared breaks. The drift is made prudential, $\mu^{*} = \min(\hat\mu, 0)$ (decision 7), and the minimum probable amount at confidence $c = 0.99$ (decision 6), with $z = \Phi^{-1}(1-c)$, is

$$MPA(h) = B_{t_0} \exp\!\left(\mu^{*} h + z\, \hat\sigma \sqrt{h}\right), \qquad h = 0, \dots, H$$

with cutoff $H = 120$ months (decision 8). The profile's monthly runoffs plus the remainder at $H$ sum to $B_{t_0}$. Core amount, non-core share and mean lives follow from this profile.

**Key assumptions.** Balance growth is never credited. The normal quantile is the contract even when a normality test rejects; the rejection and the empirical quantile are reported. The model has no rate input. Whether the series adjusts for censored disappearances is decided in #36.

More detail: [Decay Model](Decay-Model).

## Statistical results versus regulatory overlays

| | Statistical result | Regulatory overlay |
| --- | --- | --- |
| **What** | Parameters, profiles and bands estimated from the data | Constraints on what may be used for regulatory repricing assumptions |
| **Based on** | The data and the methods cited (`ECO-*`) | `REG-1`, `REG-2`, `REG-3`, each with its verification status |
| **Example** | The decay profile's core share $MPA(1)/B_{t_0}$ and core mean life | The `REG-1` caps on core share and average maturity of core |
| **Changes the fit?** | — | Never; it produces a separate, labeled profile |

Both layers are always reported. A model result, however good its fit, says nothing about whether a repricing assumption is allowed ([Statistical vs Regulatory](Statistical-vs-Regulatory)).

## Validation

No model validates itself. Each is tested against reference values the toolkit did not produce, and backtested with coefficients frozen on an estimation window and scored on a later test window: bias, MAE and RMSE for horizons 1 to 12 months for the rate and stable-amount models, and the exceedance rate against the stated tail probability for decay. Green CI and code review are necessary but are not evidence of econometric correctness ([validation plan](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/VALIDATION_PLAN.md), [Test Catalogue](Test-Catalogue)).

---

**Related pages:** [Non-Maturity Deposits](Non-Maturity-Deposits) · [Decay Model](Decay-Model) · [Statistical vs Regulatory](Statistical-vs-Regulatory) · [EVE and NII Scenarios](EVE-and-NII-Scenarios) · [Regulatory Sources](Regulatory-Sources) · [Test Catalogue](Test-Catalogue) · [Roadmap](Roadmap)
