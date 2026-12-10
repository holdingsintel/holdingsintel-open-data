# Q4 2025 13F edition

What 619 reconciled funds reported holding at the end of Q4 2025 (December 31, 2025), from their SEC 13F filings.

- 619 funds reporting $57.2T in US-listed equities
- The 1,000 largest operating stocks by reported value, 96.8% of total operating-stock value reported by tracked funds
- Each fund's 10 largest holdings with equity-only portfolio weights
- 1 named filers with zero or unreconciled quarter-end equity AUM were excluded from `funds.csv` and `fund_top_holdings.csv`.

Read the [Q4 2025 Smart Money Report](https://www.holdingsintel.com/reports/2025-Q4) for the quarter's biggest moves.

## Files

### stocks.csv (1,000 rows)

One row per operating issuer (common dual-class shares merged under `grain = issuer_level_merged`; preferred and unmapped rows at `grain = cusip`), largest reported value first.

| Column | Meaning |
| --- | --- |
| `quarter` | Calendar quarter of the 13F filings, e.g. 2026-Q3. |
| `period_end` | Quarter-end date the holdings are reported as of. |
| `grain` | issuer_level_merged when common equity share classes share an SEC issuer CIK, or cusip for standalone preferred or unmapped securities. |
| `issuer_cik` | SEC issuer Central Index Key used for common-equity share-class rollups, where known. |
| `cusip` | Primary CUSIP of the security (largest share class by reported value when merged). |
| `included_cusips` | Pipe-delimited sorted list of constituent CUSIPs rolled into this row. |
| `ticker` | Primary ticker for the security, where known. |
| `issuer` | Operating company name. |
| `all_funds_holding` | Distinct tracked funds with reconciled equity totals holding the stock at quarter end. |
| `all_funds_opened` | Distinct tracked funds opening a position this quarter (blank when flows are withheld). |
| `all_funds_added` | Distinct tracked funds adding shares this quarter (blank when flows are withheld). |
| `all_funds_trimmed` | Distinct tracked funds trimming shares this quarter (blank when flows are withheld). |
| `all_funds_exited` | Distinct tracked funds exiting completely this quarter (blank when flows are withheld). |
| `active_funds_holding` | Distinct active smart-money funds holding unhedged equity at quarter end (excludes index custodians, banks/wealth aggregators, market makers, pensions/sovereigns, and options-hedged longs). |
| `active_funds_opened` | Distinct active smart-money funds opening an unhedged position (blank when flows are withheld). |
| `active_funds_added` | Distinct active smart-money funds adding to an unhedged position (blank when flows are withheld). |
| `active_funds_trimmed` | Distinct active smart-money funds trimming an unhedged position (blank when flows are withheld). |
| `active_funds_exited` | Distinct active smart-money funds exiting an unhedged position (blank when flows are withheld). |
| `flows_withheld` | split, cusip_change, or debut when corporate actions or a new listing make share comparisons invalid; all flow columns are then blank. |
| `reported_value_usd` | Sum of tracked reconciled funds' reported equity values across included CUSIPs, in US dollars. |
| `sec_insider_net_buyers` | Distinct individual insiders with net open-market non-disputed Form 4 stock purchases exceeding sales during the quarter. |
| `sec_initial_13d_count` | Distinct non-structural initial Schedule 13D activist filings disclosed during the quarter. |
| `sec_multi_source_overlap` | Count (0 to 3) of SEC EDGAR sources showing net buying or new activist stakes in the quarter: active 13F net buyers, open-market Form 4 net buyers, and initial Schedule 13D filings. |
| `holdingsintel_url` | The stock's page on HoldingsIntel. |

### funds.csv (619 rows)

One row per reconciled fund, largest equity reported value first.

| Column | Meaning |
| --- | --- |
| `quarter` | Calendar quarter of the 13F filing. |
| `period_end` | Quarter-end date the holdings are reported as of. |
| `cik` | The fund's SEC Central Index Key. |
| `fund` | Fund name as filed with the SEC. |
| `filer_class` | Deterministic manager classification separating active discretionary funds from index custodians, wealth aggregators, market makers, and public pensions. |
| `filer_classification_version` | Version stamp of the CIK-keyed filer classification taxonomy. |
| `reported_value_usd` | Reported value of the fund's US equity holdings (options excluded), in US dollars. |
| `positions` | Number of equity positions reported. |
| `filed_date` | Date the 13F filing used here was filed. |
| `accession_number` | SEC accession number of that filing. |
| `sec_filing_url` | The filing on SEC EDGAR. |
| `holdingsintel_url` | The fund's page on HoldingsIntel. |

### fund_top_holdings.csv (6,080 rows)

Each fund's 10 largest CUSIP-level holdings with equity-only weights and options-hedge flags.

| Column | Meaning |
| --- | --- |
| `quarter` | Calendar quarter of the 13F filing. |
| `period_end` | Quarter-end date the holding is reported as of. |
| `cik` | The fund's SEC Central Index Key. |
| `fund` | Fund name as filed with the SEC. |
| `rank` | 1 is the fund's largest equity holding by reported value. |
| `cusip` | CUSIP of the security, as filed. |
| `issuer_cik` | SEC issuer CIK when resolved, enabling reconciliation with issuer-merged stocks.csv. |
| `ticker` | Ticker, where one is known. |
| `issuer` | Issuer name. |
| `instrument_type` | Security type (equity, adr, reit, preferred, etf, unit, etc.). |
| `reported_value_usd` | Reported value of the equity holding, in US dollars. |
| `portfolio_weight_pct` | Equity-only share of the fund's reported equity value (value_usd / total_aum_usd * 100), in percent. |
| `is_options_hedged` | true when the same filer also holds active PUT options >= 25% of equity shares or simultaneous active CALL and PUT options on this CUSIP. |
| `sec_filing_url` | The fund's 13F filing on SEC EDGAR. |
| `holdingsintel_url` | The stock's page on HoldingsIntel. |

## Method

- SEC EDGAR sources only: Form 13F-HR and 13F-HR/A holdings (latest filing per fund per quarter, equity positions only; put and call options excluded from reported values and weights), plus quarterly SEC-only overlap counts from open-market person Form 4 purchases (disputed-price outliers excluded) and non-structural initial Schedule 13D filings.
- `fund_top_holdings.csv` computes equity-only portfolio weights (`value_usd / total_aum_usd * 100`) and flags `is_options_hedged` when a fund pairs a long equity position with active option hedges while preserving 1-to-1 top-10 CUSIP filing parity.
- `stocks.csv` covers operating companies only (`equity`, `adr`, `reit`, `preferred`); ETFs, units, mutual funds, trusts, debt, and derivatives are excluded from stock rankings.
- Common-equity dual-class share classes (`equity`, `adr`, `reit`) sharing an SEC issuer CIK are merged at issuer level (`grain = issuer_level_merged`, with `included_cusips` listing all merged classes); preferred shares and securities without an issuer CIK stay CUSIP-level (`grain = cusip`). Live pages at holdingsintel.com/stocks/<ticker> show ticker-scoped views.
- `stocks.csv` reports all-tracked 13F counts (`all_funds_*`) separately from active-manager counts (`active_funds_*`), excluding passive index custodians, bank wealth custodians, market makers, pensions/sovereigns, options-hedged longs/unwinds, and non-standard cadence filers under versioned CIK classification `2026-Q3-v1`.
- Flow counts compare each fund's reported shares with its own prior quarter. Stock splits, CUSIP changes, and IPO/spinoff debuts blank flow columns and record the reason in `flows_withheld` (`split`, `cusip_change`, or `debut`) while keeping holder counts and reported value exact.
- 12 stocks in this edition have `flows_withheld` set for a split, CUSIP change, or listing debut.

## Cite

HoldingsIntel (2026). *HoldingsIntel Smart Money Open Data*, edition 13f-2025-Q4. https://github.com/holdingsintel/holdingsintel-open-data. https://doi.org/10.5281/zenodo.23606240. CC BY 4.0.

Track stocks and funds on [HoldingsIntel Watchlist](https://www.holdingsintel.com/watchlist), query the live dataset inside AI assistants via [HoldingsIntel MCP](https://www.holdingsintel.com/mcp), or explore every fund and stock at [holdingsintel.com](https://www.holdingsintel.com).
