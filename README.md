# HoldingsIntel Smart Money Open Data

Quarterly SEC EDGAR 13F holdings, active-manager flows, and SEC-only multi-source overlap as clean, filing-verified CSV files. A new verified 13F edition publishes every quarter after the SEC filing deadline. Every row links to its SEC filing or canonical HoldingsIntel page.

Latest 13F edition: [Q3 2026](data/13f/2026-Q3/README.md). The [Q3 2026 Smart Money Report](https://www.holdingsintel.com/reports/2026-Q3) highlights the quarter's active-manager moves.

## What's inside

| Folder | Edition | Files |
| --- | --- | --- |
| `data/13f/<quarter>/` | Every complete 13F quarter (`2025-Q1` onward) | `stocks.csv`, `funds.csv`, `fund_top_holdings.csv`, `README.md` |

Root `MANIFEST.json` records per-file SHA-256 checksums and the deterministic `bundle_sha256` verification digest. Each quarter folder has a README detailing columns, row counts, grain (`issuer_level_merged` vs `cusip`), and method.

## Quick start

```python
from datasets import load_dataset

# Every verified 13F quarter in one table; also 13f_funds and 13f_fund_top_holdings.
stocks = load_dataset("holdingsintel/smart-money-sec-filings", "13f_stocks", split="train").to_pandas()
latest = stocks[stocks["quarter"] == stocks["quarter"].max()]
latest.nlargest(10, "active_funds_opened")[["ticker", "issuer", "active_funds_opened", "active_funds_holding", "all_funds_holding"]]
```

Or read one quarter directly from GitHub with pandas: `pd.read_csv("https://raw.githubusercontent.com/holdingsintel/holdingsintel-open-data/main/data/13f/2026-Q3/stocks.csv")`.

## Sources and scope

- **SEC Form 13F-HR and 13F-HR/A**: quarterly US-listed equity holdings for reconciled tracked funds, with equity-only weights, versioned CIK filer classifications (`filer_class`), and active-vs-all flow separation.
- **Quarterly SEC overlap (`stocks.csv`)**: open-market person Form 4 net buyers (disputed-price outliers excluded) and non-structural initial Schedule 13D activist filings aggregated at quarter scope.
- Live daily Form 4 insider trades and Schedule 13D activist filings stay on [holdingsintel.com](https://www.holdingsintel.com) rather than static weekly CSV dumps.

## Erratum

This cumulative quarterly series supersedes the prior October and November 2026 Zenodo version DOIs under concept DOI [doi:10.5281/zenodo.23606240](https://doi.org/10.5281/zenodo.23606240). It fixes options-polluted portfolio weights in `fund_top_holdings.csv`, withholds IPO/spinoff debuts from opening-flow rankings, removes ETFs and options-hedged longs from active-manager stock rankings, separates active managers from passive custodians and market makers via CIK classification, merges common dual-class shares at issuer level, and permanently retires legacy weekly raw dumps.

## Cite

HoldingsIntel. *HoldingsIntel Smart Money Open Data*. https://github.com/holdingsintel/holdingsintel-open-data. https://doi.org/10.5281/zenodo.23606240. CC BY 4.0.

The concept DOI covers every verified quarterly edition. Each cumulative release carries its own version DOI on [Zenodo](https://doi.org/10.5281/zenodo.23606240); cite the edition you used.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use, share, and build on the data with credit to HoldingsIntel and a link to [holdingsintel.com](https://www.holdingsintel.com).

Follow stocks and funds with [HoldingsIntel Watchlist](https://www.holdingsintel.com/watchlist), query the live filings inside Claude or ChatGPT via [HoldingsIntel MCP](https://www.holdingsintel.com/mcp), or explore every fund and stock at [holdingsintel.com](https://www.holdingsintel.com).
