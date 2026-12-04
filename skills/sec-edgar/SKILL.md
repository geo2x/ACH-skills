---
name: sec-edgar
description: >-
  Pull and read SEC filings from EDGAR for fundamental/financial research. Resolve
  a ticker to a CIK, fetch filings (10-K, 10-Q, 8-K, 13F, Form 4, S-1), read the
  structured XBRL financial facts via the official data APIs, and extract specific
  statements or disclosures. Use for company research, financial analysis, filing
  monitoring, or building a dataset from EDGAR. US-only, public data.
---

# SEC EDGAR filings

EDGAR is the SEC's public filing system. Everything here is free public data. Use
the official `data.sec.gov` / `www.sec.gov` JSON APIs: no key needed, but the SEC
**requires a descriptive User-Agent** with contact info or it returns 403. Use a
generic one (e.g. `research-tool contact@example.com`); do **not** put the user's
real name or email in it unless they ask.

Rate limit: 10 requests/second max. Be polite; cache responses.

## Core endpoints

```bash
UA='autohound-research admin@example.com'   # generic; required by SEC

# Ticker -> CIK map (one file, all tickers)
curl -s -H "User-Agent: $UA" https://www.sec.gov/files/company_tickers.json

# All filings metadata for a company (CIK zero-padded to 10 digits)
curl -s -H "User-Agent: $UA" https://data.sec.gov/submissions/CIK0000320193.json

# One XBRL concept across all filings (e.g. Apple revenue)
curl -s -H "User-Agent: $UA" \
  https://data.sec.gov/api/xbrl/concept/CIK0000320193/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json

# Every reported XBRL fact for a company
curl -s -H "User-Agent: $UA" https://data.sec.gov/api/xbrl/companyfacts/CIK0000320193.json

# Same concept across ALL companies for one period (peer comparison)
curl -s -H "User-Agent: $UA" \
  https://data.sec.gov/api/xbrl/frames/us-gaap/Assets/USD/CY2025Q4I.json
```

The `submissions` JSON lists recent filings with `accessionNumber`, `form`,
`filingDate`, and `primaryDocument`. Build the document URL:
`https://www.sec.gov/Archives/edgar/data/{cik}/{accession-no-dashes}/{primaryDocument}`.

## Form types worth knowing

| Form | What it is |
|---|---|
| 10-K / 10-Q | Annual / quarterly report (financials, MD&A, risk factors) |
| 8-K | Material event (earnings, M&A, exec change, bankruptcy) |
| S-1 / 424B | IPO registration / prospectus |
| 13F-HR | Institutional holdings (>$100M managers), quarterly |
| SC 13D/13G | >5% beneficial ownership |
| Form 3/4/5 | Insider transactions (4 = change, filed within 2 business days) |
| DEF 14A | Proxy (exec comp, board, shareholder votes) |

## Python with the `requests`-free stdlib or `sec-edgar`-style flow

```python
import json, urllib.request
UA = {"User-Agent": "autohound-research admin@example.com"}
def get(url):
    return json.load(urllib.request.urlopen(urllib.request.Request(url, headers=UA)))

tickers = get("https://www.sec.gov/files/company_tickers.json")
cik = next(v["cik_str"] for v in tickers.values() if v["ticker"] == "AAPL")
subs = get(f"https://data.sec.gov/submissions/CIK{cik:010d}.json")
# Most recent 10-K:
r = subs["filings"]["recent"]
idx = r["form"].index("10-K")
print(r["accessionNumber"][idx], r["filingDate"][idx], r["primaryDocument"][idx])
```

## Reading XBRL facts

`companyfacts` gives `facts["us-gaap"][concept]["units"]["USD"]` as a list of
`{start, end, val, fy, fp, form, accn}`. Filter by `form` (`10-K` for annual) and
`fp` (`FY`, `Q1`…) and dedupe by `accn`: the same fact is restated across filings,
so take the latest `accn` for a given period. Common concepts: `Revenues` /
`RevenueFromContractWithCustomerExcludingAssessedTax`, `NetIncomeLoss`, `Assets`,
`Liabilities`, `StockholdersEquity`, `CashAndCashEquivalentsAtCarryingValue`,
`OperatingIncomeLoss`, `EarningsPerShareDiluted`.

## Analysis handoff

Once you have the facts, `financial-modeling` covers ratios, valuation, and
building the spreadsheet. For monitoring, poll the `submissions` feed on a schedule
and diff `accessionNumber` lists to catch new filings (8-K / Form 4 for events).

## Honesty

XBRL tagging quality varies by filer; a missing concept means it was tagged under a
different element or filed as a custom extension, not that the number does not
exist. Fall back to reading the primary document. State when a figure came from
narrative text rather than structured XBRL.
