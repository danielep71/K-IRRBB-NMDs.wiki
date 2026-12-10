# 📏 Core Deposit Caps

The verified Basel standard `REG-1` caps, per NMD category, both the share of deposits that may be treated as core and the average maturity of that core; non-core deposits go to the overnight bucket. The verified EU regulation `REG-3` sets no cap on the average repricing maturity of NMDs. An EU 5-year cap is attributed to the EBA guidelines `REG-2`, which are **not yet verified**, so the toolkit does not apply it. This page sets out the caps and how the decay model's overlay applies them.

> [!NOTE]
> This wiki is a guide, not policy. Where a page differs from the repository, the repository wins. The governing documents for this page are the [model contracts, regulatory overlay](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md#regulatory-overlay), the [source register](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md) and the overlay code [`src/core/CORE_Overlay.bas`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/src/core/CORE_Overlay.bas).

## The REG-1 caps (verified)

| `REG-1` category | Toolkit segment | Cap on core share | Cap on average maturity of core |
| --- | --- | ---: | ---: |
| Retail/transactional | `RET_TX` | 90% | 5 years (60 months) |
| Retail/non-transactional | `RET_NTX` | 70% | 4.5 years (54 months) |
| Wholesale | `WHS_NFC` | 50% | 4 years (48 months) |

Sources, all verified:

- Core-share caps: `REG-1` ¶113, Table 2, p. 26; SRP31.110–31.112, Table 4.
- Average-maturity caps: `REG-1` ¶115, Table 2, p. 26; SRP31.111–31.112, Table 4.
- Non-core deposits in the overnight bucket: `REG-1` ¶114.

The month values are the toolkit's conversion, used because the decay profile runs in months. `WHS_NFC` covers only the non-financial part of `REG-1` wholesale ([Non-Maturity Deposits](Non-Maturity-Deposits)).

## EU texts

| Source | Finding | Status |
| --- | --- | --- |
| `REG-3`, Delegated Regulation (EU) 2024/856 | **No** cap on the average repricing maturity of NMDs (Articles 1–6 and Annex, pp. 2–7) | Verified |
| `REG-2`, EBA/GL/2022/14 | An EU 5-year cap on the average repricing maturity of NMDs, as reported by secondary sources; its scope is unknown | **Not yet verified** |

Because `REG-2` is not verified, the 5-year EU cap is **provisional**. The overlay does not apply it and says so in its label. Its verification is part of [#35](https://github.com/danielep71/K-IRRBB-NMDs/issues/35).

## How the toolkit applies the caps

The caps live in the **overlay**, a separate layer that never changes a fitted parameter. The decay model produces the statistical profile; the overlay produces a second, constrained profile. Both are reported. Notation: $B_0$ is the balance at the forecast origin, $MPA(h)$ the fitted minimum probable amount after $h$ months, $H$ the cutoff (120 months, decision 8), $k$ the core-share cap and $M$ the average-maturity cap.

### Step 1: non-core overnight

The non-core amount $B_0 - MPA(1)$ goes to the overnight bucket, not to month 1 (`REG-1` ¶114).

### Step 2: core-share cap

If the fitted core share exceeds the cap, the whole core path is scaled down:

$$f = \min\left(1,\ \frac{k\,B_0}{MPA(1)}\right), \qquad C(h) = f \cdot MPA(h), \quad h \ge 1$$

So $f < 1$ exactly when $MPA(1)/B_0 > k$, and then the core share becomes $C(1)/B_0 = k$.

The scaled-away amount joins the overnight bucket. The profile stays non-increasing and still sums to $B_0$ (`REG-1` ¶113, Table 2).

### Step 3: average-maturity cap

The core mean life, in months, uses the contract's formula on the core path $C$ up to a cutoff $H'$:

$$L_{\text{core}}(H') = \frac{\sum_{h=2}^{H'} h\,\bigl(C(h-1) - C(h)\bigr) + H' \cdot C(H')}{C(1)}$$

If $L_{\text{core}}(H) > M$, the cutoff is reduced to the largest $H' \le H$ with $L_{\text{core}}(H') \le M$, and the remainder $C(H')$ is placed at $H'$ (`REG-1` ¶115, Table 2).

**Decision 9.** I decided on 2026-10-08, in issue #9, that the average-maturity cap is met by **reducing the cutoff until the cap is met**. The shape of the core path is kept; only its tail is cut and the remainder moved to $H'$.

### The overlay profile

| Bucket | Amount |
| --- | --- |
| Overnight | $B_0 - C(1)$: non-core plus any amount scaled away in step 2 |
| Month 1 | 0 |
| Month $h$, $2 \le h \le H'$ | $C(h-1) - C(h)$ |
| Month $H'$ | also the remainder $C(H')$ |
| Months after $H'$ | 0 |

The profile conserves the notional: its buckets sum to $B_0$. The code checks this and raises an error otherwise.

### The label

Every overlay result carries a label with the source ID and verification status of each step, and whether the step was binding. For example, the label states the `REG-1` ¶114, ¶113 and ¶115 steps as verified, each "applied" or "not binding", and ends with the EU 5-year cap marked `REG-2`, unverified, provisional, not applied.

## Status

- The overlay is part of the draft decay model `DECAY-1.0-draft`, which is **not validated** and is under review in [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36).
- Test case `DEC-CAP-01` checks the core-share scaling and the cutoff reduction against a direct implementation of the rules with the `REG-1` Table 2 caps, for all three segments, to an absolute tolerance of $10^{-8}$ ([Test Catalogue](Test-Catalogue)).
- The [v0.7.0 milestone](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.7.0.md) will review this `REG-1` overlay against the full regulatory overlay layer, with explicit framework selection and applicability decisions.
- Applying a cap does not make a profile compliant. Acceptance and regulatory sign-off happen outside the toolkit ([Statistical vs Regulatory](Statistical-vs-Regulatory)).

---

**Related pages:** [Regulatory Sources](Regulatory-Sources) · [Non-Maturity Deposits](Non-Maturity-Deposits) · [Statistical vs Regulatory](Statistical-vs-Regulatory) · [Decay Model](Decay-Model) · [Test Catalogue](Test-Catalogue) · [Open Items and Limitations](Open-Items-and-Limitations)
