# 🏦 Non-Maturity Deposits

Non-maturity deposits (NMDs) are deposits without a contractual maturity, such as current and savings accounts. For IRRBB they have to be given a behavioral profile: how much of the balance stays, for how long, and how its rate moves. This page follows [IRRBB Overview](IRRBB-Overview) and narrows it to NMDs: why they need assumptions, what K-IRRBB-NMDs covers, how the verified source `REG-1` segments them, how the repository maps that segmentation to its data, and what "core", "non-core" and "stable" mean in the toolkit. The first model built, the decay model, has its own page: [Decay Model](Decay-Model).

> [!NOTE]
> This wiki is a guide, not policy. Where a page differs from the repository, the repository wins. The governing documents for this page are the [source register](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md), the [data contract, segmentation](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/DATA_CONTRACT.md#segmentation) and the [model contracts, regulatory overlay](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md#regulatory-overlay).

## Why NMDs need behavioral assumptions

NMDs have, as the name says, no contractual maturity, and the customer rate on the non-indexed accounts is administered by the bank rather than set by a formula. An IRRBB system still has to place these balances in time and know how their rate responds to the market. That takes behavioral assumptions:

- **How much stays, and for how long:** the stable-amount and decay models ([Behavioral Modeling](Behavioral-Modeling), [Decay Model](Decay-Model)).
- **How the customer rate follows the market rate:** the rate pass-through model.
- **What regulation allows to be assumed:** the core-deposit caps of `REG-1` ([Core Deposit Caps](Core-Deposit-Caps)).

The repository keeps the last point apart from the first two. A statistical decay horizon is not evidence that a repricing assumption is permitted ([Statistical vs Regulatory](Statistical-vs-Regulatory)).

## What K-IRRBB-NMDs covers

| In scope | Out of scope |
| --- | --- |
| Behavioral models for NMDs: rate pass-through, stable amount, decay | Full EVE, NII and outlier-test computation, repricing gaps |
| A regulatory overlay kept separate from the fit | Model approval and regulatory sign-off |
| Independent numerical tests | Other behavioral assumptions, such as loan prepayment |

Only the decay model is built, as the draft `DECAY-1.0-draft`. It is not validated and is under review in [#36](https://github.com/danielep71/K-IRRBB-NMDs/issues/36). The rate and stable-amount models are specified, not built.

## Segmentation in REG-1

`REG-1` ¶111, pp. 25–26 (SRP31.108), verified:

- NMDs are segmented into **retail** and **wholesale**.
- The categories are *Retail/transactional*, *Retail/non-transactional* and *Wholesale*.
- **Retail** covers individuals, plus small businesses managed as retail with aggregate liabilities below EUR 1 million.
- **Transactional** accounts have regular transactions or bear no interest.
- **Wholesale** covers legal entities, sole proprietorships and partnerships.

## Segments in the toolkit

The data contract defines three segment codes. The model contracts map them to the `REG-1` categories:

| Code | Segment | `REG-1` category |
| --- | --- | --- |
| `RET_TX` | Retail, transactional | Retail/transactional |
| `RET_NTX` | Retail, non-transactional | Retail/non-transactional |
| `WHS_NFC` | Wholesale, non-financial corporate | Wholesale (non-financial part only) |

Points to keep in mind:

- **`WHS_NFC` is narrower than `REG-1` wholesale.** It covers only the non-financial part. The repository has no segment for financial wholesale deposits.
- **The segment is supplied, not inferred.** Each data row carries its segment and the toolkit never re-segments an account. The data owner therefore applies the `REG-1` rule that qualifying small businesses (managed as retail, below EUR 1 million) count as retail.
- **Migration.** An account whose segment changes between months raises warning `W03`. Each month counts in the segment stated for that month; in the stable-amount model a transition counts in the segment of its starting month (decision 5).
- **Per segment and currency.** Every model is estimated separately for each segment and currency. Balances in different currencies are never pooled.

## Core and non-core

`REG-1` sets caps per category on the **proportion** of core deposits (¶113, Table 2) and on their **average maturity** (¶115, Table 2), and places **non-core** deposits in the overnight bucket (¶114). All three provisions are verified. The figures are on [Core Deposit Caps](Core-Deposit-Caps).

The repository's verified record of `REG-1` does not include the regulation's own definition of how core deposits are identified. The toolkit's operational definition comes from the decay model, with $B_{t_0}$ the balance at the forecast origin and $MPA(h)$ the minimum probable amount after $h$ months:

| Term | Toolkit definition (decay model) |
| --- | --- |
| Core amount | $MPA(1)$ |
| Non-core share | $1 - MPA(1) / B_{t_0}$, the part expected to leave in the first month |
| Core share | $MPA(1) / B_{t_0}$, compared with the `REG-1` cap in the overlay |

This is a statistical definition. The [regulatory overlay](Statistical-vs-Regulatory) then constrains it to the `REG-1` caps in a separate profile.

## Stable and non-stable

The verified sources in the repository do not define a regulatory split between stable and non-stable deposits, and the repository does not cover one. I do not describe it here.

In the toolkit, "stable" has a statistical meaning only:

- The **stable-amount model** asks what share of an existing balance is still there one month later. Its one-month survival share for account $i$ is

  $$s_{i,t} = \frac{\min(B_{i,t+1},\, B_{i,t})}{B_{i,t}} \in [0, 1]$$

  and the stable amount over $H$ months is $SA(H) = B_{t_0} \prod_{k=1}^{H} \bar s_k$.
- The **decay model** describes how the stable component could run off at a prudential confidence level.

Neither is a regulatory classification. The stable-amount model is specified, not built; see [Behavioral Modeling](Behavioral-Modeling).

## Indexed accounts

Accounts whose rate follows a contractual formula carry the `indexed` flag. They are outside the rate pass-through model, which uses only non-indexed accounts, and the flag is a candidate predictor in the stable-amount model.

---

← **Previous:** [IRRBB Overview](IRRBB-Overview) · **Next:** [Decay Model](Decay-Model) →

**Related pages:** [Core Deposit Caps](Core-Deposit-Caps) · [Behavioral Modeling](Behavioral-Modeling) · [Statistical vs Regulatory](Statistical-vs-Regulatory) · [Data Import](Data-Import)
