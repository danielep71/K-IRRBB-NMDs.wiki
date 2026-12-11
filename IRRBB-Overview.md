# ⚖️ IRRBB Overview

In plain terms, Interest Rate Risk in the Banking Book (IRRBB) is the risk to a bank's capital and earnings from changes in interest rates acting on its banking book. This page is about IRRBB as a whole: a one-page poster, the two measures it is read through, where the risk comes from, the supervisory shock scenarios and how a bank gets from its balance sheet to a result. It marks where the repository's verified sources stop. Non-maturity deposits, the part K-IRRBB-NMDs works on, have their own page: [Non-Maturity Deposits](Non-Maturity-Deposits).

> [!NOTE]
> This wiki is a guide, not policy. Where a page differs from the repository, the repository wins. The governing documents for this page are the [source register](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md), the [model contracts](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/MODEL_CONTRACTS.md) and the [intentional non-goals](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/REPOSITORY_STRUCTURE.md#non-goals).

> [!IMPORTANT]
> The diagrams on this page are orientation. Each one states in its footer what is verified in the source register and what is not. Where a diagram shows a convention that is not yet verified, such as an NII horizon or the shape of a scenario across maturities, it describes common practice, not a provision the repository has checked.

## IRRBB at a glance

[![IRRBB at a glance: the EU framework, the two lenses, the shock scenarios, the supervisory outlier tests, behavioral modeling, the standardized approaches, Basel and EU side by side, and what changed in 2025–2026](images/irrbb-at-a-glance.png)](https://raw.githubusercontent.com/wiki/danielep71/K-IRRBB-NMDs/files/IRRBB_at_a_glance_EU_A1.pdf)

A one-page A1 poster with the state of play on 10 December 2026: the EU framework compared with the Basel standard, with a checklist for an EU bank. Download: [PDF](https://raw.githubusercontent.com/wiki/danielep71/K-IRRBB-NMDs/files/IRRBB_at_a_glance_EU_A1.pdf) · [PowerPoint](https://raw.githubusercontent.com/wiki/danielep71/K-IRRBB-NMDs/files/IRRBB_at_a_glance_EU_A1.pptx).

> [!CAUTION]
> The poster goes further than the repository's verified register, and the register governs the toolkit. It cites texts the register does not yet hold (CRD Articles 84, 98, 104 and 104a; CRR Articles 25, 430 and 448; Delegated Regulation (EU) 2024/857; Implementing Regulation (EU) 2024/855; EBA/GL/2026/06; the Basel Framework SRP98 and DIS70; BCBS d578) and figures the register lists as not yet verified, such as the EUR shock sizes.
>
> **The EU five-year cap on non-maturity deposits.** The poster and the register agree: the cap is in paragraph 111 of the EBA Guidelines EBA/GL/2022/14 (`REG-2`, verified on the EBA's own text), not in Delegated Regulation (EU) 2024/856 (`REG-3`). It bounds the weighted average repricing date of retail, non-financial wholesale and operational deposits, on the whole portfolio per currency, core and non-core together. The toolkit's per-segment overlay does not apply it; [#35](https://github.com/danielep71/K-IRRBB-NMDs/issues/35) decides how it is reported ([Core Deposit Caps](Core-Deposit-Caps)).

## Two measures: EVE and NII

![Two lenses on one interest rate shock: ΔEVE as the change in present value, ΔNII as the change in 12-month net interest income](images/irrbb-two-lenses.png)

The same rate shock is read twice:

| Measure | Looks at | What a rate shock changes |
| --- | --- | --- |
| **EVE** (economic value of equity) | The value of banking-book positions | The present value of future cash flows |
| **NII** (net interest income) | Earnings | The interest earned and paid over a period |

The verified EU source `REG-3` (Commission Delegated Regulation (EU) 2024/856) defines supervisory shock scenarios for both measures: six for EVE and two for NII (Article 1(1)–(2), verified).

The repository does not record verified regulatory definitions of EVE or NII, their horizons, discounting or the components they include. The rows of the diagram on balance sheet, horizon and drivers describe common practice.

## Where the risk comes from

![Where interest rate risk in the banking book comes from: gap risk, basis risk, and automatic and behavioral option risk](images/irrbb-risk-sources.png)

The usual breakdown has three sources:

| Source | In plain terms |
| --- | --- |
| **Gap risk** | Positions reprice at different times, so a shift or a twist of the curve changes value and earnings |
| **Basis risk** | Positions that reprice at the same time follow different reference rates, which do not move one for one |
| **Option risk** | Automatic: options written in the contract, such as caps and floors. Behavioral: customers change the timing of cash flows, for example by prepaying a loan or withdrawing a deposit |

This breakdown follows BCBS d368 (`REG-1`). The repository has verified `REG-1` only for its provisions on non-maturity deposits, so **the paragraphs on risk sources are not yet in the verified register**.

## Supervisory shock scenarios

![EUR supervisory shocks by maturity: parallel, short rates, steepener and flattener in basis points from 0 to 25 years, 2016 calibration against the 2024 recalibration](images/irrbb-shocks-eur-by-maturity.png)

What the repository verifies from `REG-3`:

- **The scenario set** (Article 1(1)–(2)): parallel up and parallel down for EVE and NII; steepener, flattener, short rates up and short rates down for EVE only.
- **The post-shock floor** (Article 3(7), extended to NII by Article 4(1)): after a shock, the rate at maturity $m$ in years may not fall below

  $$F(m) = \min(-150 + 3m,\ 0) \ \text{basis points}$$

  so the bound starts at −150 basis points and reaches 0 at 50 years. Where the observed rate is already lower, the observed rate replaces the bound.

**Not yet in the verified register:** the shock sizes per currency, and the shape of each scenario across maturities. The chart draws them from the Basel texts, which I read on bis.org on 2026-12-11 but have not yet added to the register:

- the shapes from BCBS d368, Annex 2: the short-rate shock fades with maturity as $e^{-t/4}$, the long-rate shock grows as $1-e^{-t/4}$, and steepener and flattener combine the two;
- the EUR sizes from d368, Table 1 (parallel 200, short 250, long 100 basis points) and from the 2024 recalibration, BCBS d578, Table 2 (225, 350 and 200 basis points), which the Basel Committee asks banks to implement by 1 January 2026.

I have not verified on EUR-Lex which sizes the EU applies. Treat the chart as orientation, not as legal text. Details, and the scenarios on a yield curve with the floor, on [EVE and NII Scenarios](EVE-and-NII-Scenarios).

## From the balance sheet to ΔEVE and ΔNII

![From the balance sheet to ΔEVE and ΔNII: positions, repricing cash flows, time buckets and measures](images/irrbb-measurement-chain.png)

In outline, an IRRBB system:

1. takes the banking-book positions;
2. turns each one into principal and interest flows at its repricing dates, using contractual terms and behavioral assumptions;
3. places the flows in time buckets from overnight to the longest maturity;
4. values them on the base curve and on each shocked curve (ΔEVE), and projects earnings on the base and shocked curves (ΔNII).

The chain describes common practice; its steps are not yet in the verified register. Behavioral assumptions enter at step 2, and that is where K-IRRBB-NMDs fits: it supplies the assumptions for non-maturity deposits. It does not compute ΔEVE, ΔNII or the supervisory outlier test ([non-goals](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/REPOSITORY_STRUCTURE.md#non-goals)).

## Supervisory framework

The repository's sources place IRRBB in these texts (details and status on [Regulatory Sources](Regulatory-Sources)):

| ID | Text | Status |
| --- | --- | --- |
| `REG-1` | BCBS, *Interest rate risk in the banking book*, Standards, April 2016 (BCBS d368); Basel Framework SRP31 | Verified for the listed provisions |
| `REG-2` | EBA, *Guidelines on the management of interest rate risk and credit spread risk arising from non-trading book activities*, EBA/GL/2022/14 | Verified for the listed provisions |
| `REG-3` | Commission Delegated Regulation (EU) 2024/856, supplementing Directive 2013/36/EU | Verified for the listed provisions |

**Pillar 2.** The repository does not document where IRRBB sits in the Pillar framework or what supervisory review applies. I do not describe it here.

## Outlier tests

`REG-3`'s title covers regulatory technical standards specifying "the supervisory shock scenarios, the common modelling and parametric assumptions and what constitutes a large decline" (title, verified). The repository's changelog refers to its scenarios and floor as the outlier-test scenarios.

The repository does **not** cover:

- how an outlier test is computed, its thresholds, or what counts as a large decline;
- the shock sizes per currency (explicitly **not yet verified** in `SOURCES.md`);
- the other common modeling and parametric assumptions.

---

**Next:** [Non-Maturity Deposits](Non-Maturity-Deposits) →

**Related pages:** [Regulatory Sources](Regulatory-Sources) · [EVE and NII Scenarios](EVE-and-NII-Scenarios) · [Behavioral Modeling](Behavioral-Modeling) · [Home](Home)
