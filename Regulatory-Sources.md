# 📚 Regulatory Sources

K-IRRBB-NMDs relies on a short register of external sources: three regulatory texts (`REG-1` to `REG-3`) and five econometric papers (`ECO-1` to `ECO-5`). Each has an ID that the model contracts cite, and each is marked verified or not. `REG-1`, `REG-2` and `REG-3` are verified, and only for the provisions listed below. A regulatory rule may be implemented only from a verified provision, recorded with its exact location and version.

> [!NOTE]
> This wiki is a guide, not policy. Where a page differs from the repository, the repository wins. The governing document for this page is the [source register, `SOURCES.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/SOURCES.md). The register cites sources by reference only; their text is never copied into the repository.

## Status at a glance

| ID | Source | Status |
| --- | --- | :---: |
| `REG-1` | BCBS d368 / Basel Framework SRP31 | ☑ Verified (listed provisions) |
| `REG-2` | EBA/GL/2022/14 | ☑ Verified (listed provisions) |
| `REG-3` | Delegated Regulation (EU) 2024/856 | ☑ Verified (listed provisions) |
| `ECO-1` | Engle and Granger (1987) | ☐ Not verified |
| `ECO-2` | Dickey and Fuller (1979) | ☐ Not verified |
| `ECO-3` | MacKinnon (2010) | ☐ Not verified |
| `ECO-4` | Newey and West (1987) | ☐ Not verified |
| `ECO-5` | Papke and Wooldridge (1996) | ☐ Not verified |

## Regulatory and supervisory

| ID | Source | Relied on for | Verified |
| --- | --- | --- | :---: |
| `REG-1` | Basel Committee on Banking Supervision, *Interest rate risk in the banking book*, Standards, April 2016 (BCBS d368); consolidated in the Basel Framework, SRP31 (version effective 1 January 2026, published 16 July 2024) | NMD categories; the standardized framework's caps on the proportion and average maturity of core deposits per category; non-core deposits in the overnight bucket | ☑ |
| `REG-2` | European Banking Authority, *Final report: Guidelines on the management of interest rate risk and credit spread risk arising from non-trading book activities*, EBA/GL/2022/14, 20 October 2022, issued under Article 84(6) of Directive 2013/36/EU | Which NMDs from financial customers may be modeled behaviorally; the EU 5-year cap on the weighted average repricing date of NMDs | ☑ |
| `REG-3` | Commission Delegated Regulation (EU) 2024/856 of 1 December 2023 supplementing Directive 2013/36/EU with regard to regulatory technical standards specifying the supervisory shock scenarios, the common modelling and parametric assumptions and what constitutes a large decline. OJ L, 2024/856, 24.4.2024 | Supervisory shock scenarios for EVE and NII; the post-shock interest-rate floor | ☑ |

## Econometric and statistical

None of these is verified. The model contracts cite them for methods, not for rules.

| ID | Source | Relied on for |
| --- | --- | --- |
| `ECO-1` | Engle, R. F. and Granger, C. W. J. (1987), "Co-integration and error correction: representation, estimation, and testing", *Econometrica* 55(2), 251–276 | Two-step estimation of the long-run relation and the error-correction model |
| `ECO-2` | Dickey, D. A. and Fuller, W. A. (1979), "Distribution of the estimators for autoregressive time series with a unit root", *Journal of the American Statistical Association* 74, 427–431 | Unit-root tests on the rate series |
| `ECO-3` | MacKinnon, J. G. (2010), "Critical values for cointegration tests", Queen's Economics Department Working Paper 1227 | Critical values for the residual-based cointegration test |
| `ECO-4` | Newey, W. K. and West, K. D. (1987), "A simple, positive semi-definite, heteroskedasticity and autocorrelation consistent covariance matrix", *Econometrica* 55(3), 703–708 | Standard errors robust to autocorrelation |
| `ECO-5` | Papke, L. E. and Wooldridge, J. M. (1996), "Econometric methods for fractional response variables with an application to 401(k) plan participation rates", *Journal of Applied Econometrics* 11(6), 619–632 | Fractional-response logit for monthly survival shares |

## Verification record

I verified `REG-1` and `REG-3` on 2026-10-08 against the publishers' own websites (bis.org, eur-lex.europa.eu); that record rests on my research and has not been re-checked independently inside the repository. `REG-2` was verified on 2026-12-10 against the English PDF published on eba.europa.eu (91 pages, last modified 28 February 2023), in [#305](https://github.com/danielep71/K-IRRBB-NMDs/pull/305). Page numbers are printed pages.

| Source | Provision | Verified content |
| --- | --- | --- |
| `REG-1` | ¶111, pp. 25–26; SRP31.108 | NMDs are segmented into retail and wholesale; categories *Retail/transactional*, *Retail/non-transactional*, *Wholesale*. Retail covers individuals, plus small businesses managed as retail with aggregate liabilities below EUR 1 million; transactional accounts have regular transactions or bear no interest; wholesale covers legal entities, sole proprietorships and partnerships |
| `REG-1` | ¶113, Table 2, p. 26; SRP31.110–31.112, Table 4 | Cap on the proportion of core deposits: 90%, 70%, 50% |
| `REG-1` | ¶114 | Non-core deposits are placed in the overnight bucket |
| `REG-1` | ¶115, Table 2, p. 26; SRP31.111–31.112, Table 4 | Cap on the average maturity of core deposits: 5, 4.5 and 4 years |
| `REG-3` | Title, OJ header p. 1; Article 6, p. 5 | Number 2024/856, adopted 1 December 2023, OJ L 24.4.2024; in force on the twentieth day after publication (14 May 2024) |
| `REG-3` | Article 1(1)–(2), p. 2 | EVE scenarios: parallel up, parallel down, steepener, flattener, short rates up, short rates down; NII scenarios: parallel up, parallel down |
| `REG-3` | Article 3(7), p. 4; Article 4(1), p. 5 | Post-shock lower bound $\min(-150 + 3m,\ 0)$ basis points at maturity $m$ in years, replaced by the observed rate where lower; extended to NII by Article 4(1) |
| `REG-3` | Articles 1–6 and Annex, pp. 2–7 | **No** cap on the average repricing maturity of NMDs |
| `REG-2` | Cover, p. 1 | EBA/GL/2022/14, final report dated 20 October 2022, issued on the basis of Article 84(6) of Directive 2013/36/EU |
| `REG-2` | ¶8–9, p. 16 | The guidelines apply from 30 June 2023, sections 4.5 and 4.6 (credit spread risk) from 31 December 2023; they repeal EBA/GL/2018/02 from the same date |
| `REG-2` | ¶110, p. 39 (section 4.3.5) | NMDs from financial customers are not modeled behaviorally, except operational deposits as defined in Article 27(1)(a) of the LCR Delegated Regulation |
| `REG-2` | ¶111, p. 39 (section 4.3.5) | The 5-year cap: the weighted average repricing date of retail deposits, wholesale deposits from non-financial customers and operational deposits from financial customers is capped at 5 years, on the full amount, core and non-core, of the aggregate portfolio, separately for each currency; regulated savings (CRR Art. 428f(2)(a)) and deposits with material economic or fiscal constraints on withdrawal are excepted |
| `REG-2` | Section 5.2, pp. 63–64 | The EBA states that the cap applies to the modeling of the repricing maturity under internal systems |

## Not yet verified

| Item | Consequence in the toolkit |
| --- | --- |
| The rest of `REG-2`, including how the 5-year cap relates to the supervisory outlier tests | Anything resting on it stays provisional |
| `REG-3` shock sizes per currency | Supervisory shock runs stay provisional; the default shocks of decision 10 apply ([EVE and NII Scenarios](EVE-and-NII-Scenarios)) |
| `ECO-1` to `ECO-5` | Not verified against the published papers |

Completing the official-source verification and the applicability decisions is tracked in [#35](https://github.com/danielep71/K-IRRBB-NMDs/issues/35), planned for the [v0.7.0 milestone](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/Milestones/v0.7.0.md).

## How an entry becomes verified

1. Obtain the official text from its publisher.
2. Record the exact title, version or publication date, and the article, paragraph or table relied on.
3. Check every figure or rule the contracts attribute to it.
4. Mark the entry verified in a reviewed change that names the reviewer, and correct the contracts where they differ.

A source that cannot be obtained stays unverified, and anything resting on it stays provisional.

## A note on teaching material

The lecture deck in [`docs/presentations/`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/presentations/README.md) is teaching material. It does not replace the methodology, and its regulatory statements are not entries in this register: they have not been verified through the steps above. Only `SOURCES.md` decides what the toolkit relies on, and this wiki takes no regulatory facts from the deck.

---

**Related pages:** [IRRBB Overview](IRRBB-Overview) · [Core Deposit Caps](Core-Deposit-Caps) · [EVE and NII Scenarios](EVE-and-NII-Scenarios) · [Behavioral Modeling](Behavioral-Modeling) · [Statistical vs Regulatory](Statistical-vs-Regulatory) · [Open Items and Limitations](Open-Items-and-Limitations)
