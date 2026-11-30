# DCF Valuation Model

> 🚧 **Work in progress.** This model is unfinished and still being built out. Some sheets (such as *Source of Info*) are incomplete, and the numbers and assumptions are subject to change.

## About this project

I plan to switch to a finance degree next year. This model is my practice in applying valuation methods to a real company's financials, so that I'm ready to use them in real-world work.

## Overview

An Excel discounted cash flow (DCF) model of Costco Wholesale (COST), built from its FY2019–FY2021 10-K financial statements and projected through FY2026.

**File:** [`model/DCF_Model.xlsx`](model/DCF_Model.xlsx)

## Result

| Metric | Value |
|---|---|
| WACC | 6.25% |
| Terminal growth rate | 3.0% |
| Enterprise value | $93.9B |
| Equity value | $97.1B |
| **Implied share price** | **$218.62** |

The `DCF complete` sheet also has a sensitivity table of implied share price across WACC (5.24%–7.24%) and terminal growth (2.0%–4.0%).

## Workbook structure

| Sheet | Contents |
|---|---|
| Definitions | Key concepts and formulas: DCF, valuation, cost of equity (CAPM), compound interest, cost of debt |
| DCF Model | Step-by-step walkthrough of the method: FCF, WACC, CAPM, terminal value (perpetuity growth and exit multiple), discounting, equity value |
| Income Statement | Consolidated statements of income, FY2019–FY2021 |
| Balance Sheet | Consolidated balance sheets, FY2018–FY2021 |
| Cash Flow Statement | Consolidated statements of cash flows, FY2019–FY2021 |
| Forecasting FCF | Unlevered free cash flow build and 5-year forecast (FY2022–FY2026) |
| Fixed Assets | PP&E schedule: D&A and CapEx |
| Net Working Capital | Working-capital schedule driven by days receivable/inventory/payable |
| WACC | Capital structure, CAPM cost of equity (Rf 3.1%, beta 0.70, MRP 4.7%), after-tax cost of debt |
| DCF complete | PV of FCF, terminal value, enterprise-to-equity bridge, implied share price, sensitivity table |

## Key assumptions

- Risk-free rate: 3.1% (10-year Treasury)
- Expected market return: 7.8%
- Levered beta: 0.70
- Tax rate: 21%
- Diluted shares outstanding: 444.3M

## Status / to do

- [ ] Fill in the *Source of Info* sheet with data sources
- [ ] Review and refine forecast assumptions
- [x] Fix "Capital Expenditures" typo
- [ ] Clean up formatting and labels
