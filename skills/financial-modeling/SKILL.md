---
name: financial-modeling
description: >-
  Build financial models and analysis: valuation (DCF, comps, multiples), the
  three-statement model, ratio analysis, returns and risk metrics (CAGR, Sharpe,
  volatility, max drawdown, VaR), and write clean XLSX workbooks with openpyxl.
  Use for equity/fundamental analysis, valuing a company, modeling scenarios, or
  turning EDGAR data into a workbook. Educational/analytical; not investment advice.
---

# Financial modeling & analysis

Analytical tooling for fundamental and quantitative work. Pairs with `sec-edgar`
for the raw financials. This is analysis, not personalized investment advice.
state assumptions and label outputs as estimates.

## Valuation

**DCF (discounted cash flow)**: value = sum of projected free cash flows
discounted at WACC, plus a terminal value.

```
FCF   = EBIT*(1-tax) + D&A - CapEx - ΔNWC
WACC  = (E/V)*Re + (D/V)*Rd*(1-tax)          # Re via CAPM: Rf + β*(Rm-Rf)
TV    = FCF_n*(1+g) / (WACC - g)             # Gordon growth, g < WACC
EV    = Σ FCF_t/(1+WACC)^t  +  TV/(1+WACC)^n
Equity value = EV - net debt ;  per share = / diluted shares
```
Terminal value usually dominates, so always show a sensitivity table over WACC × g.

**Comps / multiples**: value off peers: EV/EBITDA, EV/Sales, P/E, P/B, PEG.
Pull the peer set's multiples (EDGAR `frames` API gives cross-company facts), take
median, apply to the target's metric, adjust for growth/margin differences. Faster
than a DCF and market-anchored, but inherits whatever mispricing is in the comps.

## Three-statement model

Income statement, then balance sheet, then cash flow, all linked: net income flows to retained
earnings and to the CF statement's starting line; the CF ending cash feeds the BS
cash line; the BS must balance (assets = liabilities + equity) every period. A
non-zero balance check is the model's smoke alarm. Drive it off revenue growth and
margin/working-capital assumptions on a clearly separated **assumptions** block.

## Ratios (from EDGAR facts)

Liquidity: current = CA/CL, quick = (CA-inv)/CL. Leverage: debt/equity,
interest coverage = EBIT/interest. Profitability: gross/operating/net margin, ROE =
NI/equity, ROA, ROIC. Efficiency: asset turnover, DSO, inventory days. Valuation:
P/E, EV/EBITDA, FCF yield. Always trend them over 3 to 5 years and against peers; a
ratio alone says little.

## Returns & risk (price series)

```
CAGR          = (end/begin)^(1/years) - 1
period return = p_t/p_{t-1} - 1
volatility    = stdev(returns) * sqrt(periods_per_year)      # annualized
Sharpe        = (mean_return - rf) / stdev_return            # annualize consistently
Sortino       = (mean - rf) / downside_stdev
max drawdown  = min over t of (p_t / running_max_t - 1)
VaR (hist)    = percentile(returns, 5%)     # 95% 1-period VaR
beta          = cov(asset, market) / var(market)
```

```python
import statistics, math
def sharpe(returns, rf=0.0, ppy=252):
    ex = [r - rf/ppy for r in returns]
    sd = statistics.pstdev(ex)
    return (statistics.mean(ex)/sd)*math.sqrt(ppy) if sd else float('nan')
def max_drawdown(prices):
    peak, mdd = prices[0], 0.0
    for p in prices:
        peak = max(peak, p); mdd = min(mdd, p/peak - 1)
    return mdd
```

## Writing XLSX (openpyxl)

```python
from openpyxl import Workbook
from openpyxl.styles import Font, numbers
wb = Workbook(); ws = wb.active; ws.title = "DCF"
ws["A1"] = "Free Cash Flow Model"; ws["A1"].font = Font(bold=True, size=14)
ws.append(["Year", "FCF", "Discount factor", "PV"])
# Use real formulas so the model stays live, not hardcoded values:
for i, yr in enumerate(range(2026, 2031), start=3):
    ws.cell(i, 1, yr)
    ws.cell(i, 4, f"=B{i}/(1+$B$1)^{i-2}")      # PV = FCF / (1+WACC)^t
for cell in ws["B"][2:]:
    cell.number_format = '#,##0'
wb.save("model.xlsx")
```
Conventions: inputs in one colored block, formulas reference inputs (never
hardcode a number inside a formula), one sheet per statement, a visible balance
check cell. If an `xlsx` skill from the Anthropic set is installed, prefer it for
heavy formatting; this covers the modeling logic either way.

## Honesty

Label every projection an estimate and show the assumptions that drive it. Garbage
assumptions make a precise-looking model worthless. Never present model output as a
price target or a recommendation to buy or sell.
