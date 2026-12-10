# 🧾 Data Import

The data import reads an account panel and a market-rate file, and optionally a control-totals file, validates them line by line against the data contract, and either accepts the whole dataset or rejects it. An accepted import yields totals per date, segment and currency, per-period transition outcomes, warnings and a lineage record with a SHA-256 fingerprint of each file. The governing documents are [`docs/methodology/DATA_CONTRACT.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/methodology/DATA_CONTRACT.md) and [`src/README.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/src/README.md); where this page differs, they win.

I accepted the data contract on 2026-10-08 in [#4](https://github.com/danielep71/K-IRRBB-NMDs/issues/4); the point-in-time, closure and censoring amendment on 2026-10-09 in [#32](https://github.com/danielep71/K-IRRBB-NMDs/issues/32); the import time zone on 2026-10-13 and the counting of masked accounts on 2026-11-11 in [#71](https://github.com/danielep71/K-IRRBB-NMDs/issues/71); the control totals on 2026-11-11 in [#202](https://github.com/danielep71/K-IRRBB-NMDs/issues/202). Only synthetic data is ever committed or attached; real data is loaded locally and never enters Git, issues or pull requests.

## Where the code lives

| Component | Role |
| --- | --- |
| `CORE_Parse` | Locale-independent dates, decimals and rates of the data files |
| `CORE_Codes` | Segment codes, the currency allowlist and identifiers |
| `CORE_Sha256` | SHA-256 data fingerprint |
| `CORE_Import` | Line-by-line validation, warnings, totals, missing extracts, control-totals reconciliation, transition outcomes and the point-in-time view |
| `IRRBB_Import` | Public facade: reads the files (read only) and returns totals, outcomes, findings, warnings and lineage as tables |
| `WB_Import` | Workbook adapter: runs the import from `Config` into `DataSummary` |

## Running it

In the workbook, fill `Config` (account file, rate file, data window, rate series, closure attestation, optional control-totals file), select segments on `Segments`, and click **Import data**; see [Workbook Guide](Workbook-Guide). The import refuses settings with no `Yes` attestation, a missing file, no segment selected, an unknown rate series, no commit stamp in `Readme!B5`, or a window date with a time of day.

From VBA, the facade is `IRRBB_ImportData(accountsPath, ratesPath, firstMonthEnd, lastMonthEnd, rateSeries, includedSegments, closuresAttested, toolkitCommit, [controlTotalsPath])`, followed by `IRRBB_ImportTotals`, `IRRBB_ImportOutcomes`, `IRRBB_ImportFindings`, `IRRBB_ImportWarnings` and `IRRBB_ImportLineage`.

## Files and columns

| Dataset | Granularity |
| --- | --- |
| **Account panel** | One row per account per month end at which the account exists |
| **Market rates** | One row per rate series per month end |
| **Control totals** (optional) | One row per date, segment and currency you want checked |

Customer-rate averages, segment balances, cash-outs and log balance changes are **derived** from these inputs, never supplied.

### File format

- ASCII text, LF or CRLF line endings, no byte-order mark.
- Comma separator, no quoting, no embedded commas or line breaks.
- The first line is the exact header, fields in the listed order.
- Dates as `YYYY-MM-DD`, year 1900 to 9999; decimals with `.`, no thousands separator or exponent, at least one digit on each side of the `.`.
- An empty field means *missing*; no sentinel values (`0`, `-999`, `N/A`).
- Parsing never uses Excel's locale-dependent conversions, so the same file gives the same result on every host.

### Account panel

Header: `as_of_date,account_id,segment,currency,balance,customer_rate,indexed,open_date,close_date`

| Field | Format | Required | Rules |
| --- | --- | :---: | --- |
| `as_of_date` | ISO date | ✅ | Calendar month end |
| `account_id` | 1–32 characters `A–Z a–z 0–9 _ -` | ✅ | Opaque pseudonymous key |
| `segment` | Code | ✅ | One of the segment codes |
| `currency` | ISO 4217, 3 upper-case letters | ✅ | Constant for an account; in the run allowlist |
| `balance` | Decimal, up to 4 places | ✅ | End-of-month stock, ≥ 0 |
| `customer_rate` | Decimal, up to 8 places | — | Decimal per annum, −0.05 to 0.25 |
| `indexed` | `0` or `1` | ✅ | `1` = contractually indexed to a market rate |
| `open_date` | ISO date | — | Not after `as_of_date` |
| `close_date` | ISO date | — | Not before `open_date`; no row dated on or after it |

The key is (`as_of_date`, `account_id`).

### Market rates

Header: `as_of_date,rate_id,currency,tenor_months,rate`

| Field | Format | Required | Rules |
| --- | --- | :---: | --- |
| `as_of_date` | ISO date | ✅ | Calendar month end |
| `rate_id` | 1–32 characters `A–Z a–z 0–9 _ -` | ✅ | Series identifier, such as `EUR_1M` |
| `currency` | ISO 4217 | ✅ | Constant for a series |
| `tenor_months` | Positive integer | ✅ | Constant for a series |
| `rate` | Decimal, up to 8 places | ✅ | Decimal per annum, −0.05 to 0.25 |

The key is (`as_of_date`, `rate_id`). Currency validation uses a versioned, explicit run allowlist; the synthetic reference checker uses `EUR` and `USD`.

### Control totals

Header: `as_of_date,segment,currency,accounts,balance`

| Field | Format | Required | Rules |
| --- | --- | :---: | --- |
| `as_of_date` | ISO date | ✅ | Calendar month end |
| `segment` | Code | ✅ | One of the segment codes |
| `currency` | ISO 4217 | ✅ | In the run allowlist |
| `accounts` | Positive integer, no sign or leading zero | ✅ | At least 1 |
| `balance` | Decimal, up to 4 places | ✅ | ≥ 0 and below 1E+11 |

## Segmentation

| Code | Segment |
| --- | --- |
| `RET_TX` | Retail, transactional |
| `RET_NTX` | Retail, non-transactional |
| `WHS_NFC` | Wholesale, non-financial corporate |

Segment assignment is supplied with each row, never inferred; the toolkit never re-segments an account. A segment change between months is a **migration** (`W03`): each month counts in the segment stated for that month. The run's segment selection applies when a model builds its sample; the import still validates and totals every segment.

## Validation

**The import is all-or-nothing.** Any error rejects the whole dataset: no partial dataset is kept and earlier results stay withdrawn. Warnings do not stop the import; they are reported and recorded in the lineage. Each row reports its **first** failing rule, in this order:

| Code | Error |
| --- | --- |
| `E01` | Header or number of fields does not match, or a non-ASCII character |
| `E03` | A required field is empty |
| `E02` | Invalid ISO date, or `as_of_date` not a month end |
| `E04` | A value cannot be parsed or is out of range |
| `E06` | Unknown segment code |
| `E07` | Invalid currency code |
| `E09` | Negative balance |
| `E11` | Inconsistent known history dates, `open_date` after `as_of_date`, or `close_date` before `open_date` |
| `E10` | Row dated on or after the account's `close_date` |
| `E05` | Duplicate key (second and later occurrences) |
| `E08` | Account currency, or market-series currency/tenor, differs from earlier rows |
| `E12` | **Missing extract**: a month end inside the window has no account rows |
| `E13` | **Control total differs** |

| Code | Warning |
| --- | --- |
| `W01` | **Gap**: account missing in a month between its first and last observation |
| `W02` | Zero balance (dormant account) |
| `W03` | **Migration**: segment differs from the previous observation |
| `W04` | **Outlier candidate**: balance more than 10× or less than 1/10 of the previous month, both positive |
| `W05` | **Censored disappearance**: account stops before the window end without a closure recorded in the following month |
| `W06` | Row outside the data window; excluded and counted |

The import never alters, removes or winsorizes a value.

## Control totals

After an accepted import, the toolkit reports accounts and total balance per (`as_of_date`, `segment`, `currency`); balances in different currencies are never added together. When a control-totals file is given, every row must match an import total with exactly the same number of accounts and a balance within **0.005 currency units**, compared in ten-thousandths. A row with no import total, a different count or a larger difference is `E13` and **rejects the whole import**. Totals the file does not list are not checked. Without a file, nothing is checked and the lineage says `none`.

## Point-in-time rules and censoring

A transition runs from an observed month end $t$ to $t+1$. Its outcome is the first that applies:

| Outcome | Condition | In estimation |
| --- | --- | --- |
| **End of sample** | $t$ is the last month end of the window | No outcome: right-censored |
| **Observed** | The account has a row at $t+1$ | Transition with the observed balance |
| **Verified closure** | No row at $t+1$, and `close_date` lies in $(t, t+1]$ | Full cash-out: balance $0$ at $t+1$ |
| **Gap** (`W01`) | No row at $t+1$, but a later row exists | Excluded; never filled |
| **Censored disappearance** (`W05`) | No row at $t+1$, no later row, no closure in $(t, t+1]$ | No outcome: right-censored |

- Only a recorded `close_date` is a verified closure. Disappearance alone is never cash-out.
- A missing extract is a data-delivery fault, not a mass closure: the import is rejected (`E12`).
- **Point-in-time view at origin $t$:** only accepted rows inside the window with `as_of_date` $\le t$; a `close_date` later than $t$ is **masked**. Changing any information learned after $t$ cannot change a predictor at $t$.
- **Timely closure reporting:** the contract assumes a closure is known at the month end of the month in which it occurs. The import cannot check this, so you attest it for each import (`Config_ClosureAttested`), and the attestation is part of the lineage. A source that reports closures later must not be loaded as-is.

## Lineage and fingerprints

| Item | Content |
| --- | --- |
| Source | File name (no directory path), size in bytes, SHA-256 of the file bytes; for control totals also the rows read, or `none` |
| Counts | Rows read, accepted, excluded by window; accounts; warnings by code |
| Outcomes | Per month end, segment and currency: transitions by outcome, censored last balances and masked closure dates |
| Settings | Data window, segment list, rate series selected |
| Attestation | Closure dates reported by the month end of the closure |
| Code | Toolkit commit SHA |
| Time | Import timestamp in the host's local time, without UTC offset |

The same file, settings and commit give the same dataset, the same findings in the same order and the same fingerprint on any supported host. The SHA-256 is computed by the toolkit itself (`CORE_Sha256`), tested against published FIPS 180-2 vectors in `DATA-SHA-01`.

## Dataset size

The account panel is streamed line by line from the CSV file by VBA's own file input; worksheets hold only summaries, never the raw panel. Nothing about performance is claimed: the evidence session times a synthetic panel of about 47 MB and records the time without judging it.

## Tests

`DATA-VALID-01`, `DATA-INVALID-01`, `DATA-PIT-01`, `DATA-PIT-02`, `DATA-IMPORT-01`, `DATA-RECON-01`, `DATA-SHA-01`, `DATA-PARSE-01`, `DATA-PARSE-02` and `DATA-CODES-01` cover the contract, on the synthetic fixtures in `tests/fixtures/data_contract/` with hand-computed expectations in `tests/expected/data_contract/`. See [Test Catalogue](Test-Catalogue).

**Related pages:** [Workbook Guide](Workbook-Guide) · [Decay Model](Decay-Model) · [Test Catalogue](Test-Catalogue) · [Repository Map](Repository-Map) · [Non-Maturity Deposits](Non-Maturity-Deposits)
