# ⚖️ IRRBB Overview

In plain terms, Interest Rate Risk in the Banking Book (IRRBB) is the risk to a bank from changes in interest rates acting on its banking book. It is looked at through two lenses: the economic value of equity (EVE) and net interest income (NII). K-IRRBB-NMDs does not compute either measure. It builds the behavioral assumptions for non-maturity deposits (NMDs) that an IRRBB system consumes. This page sets out that context and marks where the repository's sources stop.

> [!NOTE]
> This wiki is a guide, not policy. Where a page differs from the repository, the repository wins. The governing documents for this page are the [source register](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md), the [model contracts](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md) and the [intentional non-goals](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/REPOSITORY_STRUCTURE.md#non-goals).

## Two measures: EVE and NII

In plain terms, and as orientation rather than a regulatory definition:

| Measure | Looks at | What a rate shock changes |
| --- | --- | --- |
| **EVE** (economic value of equity) | The value of banking-book positions | The value of future cash flows |
| **NII** (net interest income) | Earnings | The interest earned and paid over a period |

The verified EU source `REG-3` (Commission Delegated Regulation (EU) 2024/856) defines supervisory shock scenarios for both measures: six for EVE and two for NII (Article 1(1)–(2), verified). See [EVE and NII Scenarios](EVE-and-NII-Scenarios).

The repository does not record verified regulatory definitions of EVE or NII, their horizons, discounting or the components they include. Those details are outside its verified sources.

## Supervisory framework

The repository's sources place IRRBB in these texts (details and status on [Regulatory Sources](Regulatory-Sources)):

| ID | Text | Status |
| --- | --- | --- |
| `REG-1` | BCBS, *Interest rate risk in the banking book*, Standards, April 2016 (BCBS d368); Basel Framework SRP31 | Verified for the listed provisions |
| `REG-2` | EBA, *Guidelines on IRRBB and CSRBB*, EBA/GL/2022/14 | **Not yet verified** |
| `REG-3` | Commission Delegated Regulation (EU) 2024/856, supplementing Directive 2013/36/EU | Verified for the listed provisions |

**Pillar 2.** The repository does not document where IRRBB sits in the Pillar framework or what supervisory review applies. I do not describe it here.

## Outlier tests

`REG-3`'s title covers regulatory technical standards specifying "the supervisory shock scenarios, the common modelling and parametric assumptions and what constitutes a large decline" (title, verified). The repository's changelog refers to its scenarios and floor as the outlier-test scenarios.

What the repository verifies from `REG-3` is:

- the scenario set: six EVE and two NII scenarios (Article 1(1)–(2));
- the post-shock lower bound on rates (Article 3(7), extended to NII by Article 4(1));
- that it sets **no** cap on the average repricing maturity of NMDs (Articles 1–6 and Annex).

It does **not** cover:

- how an outlier test is computed, its thresholds, or what counts as a large decline;
- the shock sizes per currency (explicitly **not yet verified** in `SOURCES.md`);
- the other common modeling and parametric assumptions.

The toolkit deliberately does not compute EVE, NII or the supervisory outlier test ([non-goals](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/REPOSITORY_STRUCTURE.md#non-goals)).

## Why NMDs matter

Non-maturity deposits, such as current and savings accounts, have, as the name says, no contractual maturity, and the customer rate on the non-indexed accounts is administered by the bank rather than set by a formula. An IRRBB system still needs to place these balances in time and to know how their rate responds to the market. That takes behavioral assumptions:

- **How much stays, and for how long:** the stable-amount and decay models ([Behavioral Modeling](Behavioral-Modeling)).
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

---

**Related pages:** [Regulatory Sources](Regulatory-Sources) · [Non-Maturity Deposits](Non-Maturity-Deposits) · [Core Deposit Caps](Core-Deposit-Caps) · [EVE and NII Scenarios](EVE-and-NII-Scenarios) · [Behavioral Modeling](Behavioral-Modeling) · [Statistical vs Regulatory](Statistical-vs-Regulatory) · [Home](Home)
