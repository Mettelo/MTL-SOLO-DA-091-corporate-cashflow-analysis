# Project brief — Corporate Cash Flow and Liquidity Review

Commissioner: Finance Director. An investment committee needs a comparable view of cash generation and short-term liquidity across two US retailers before deciding which company warrants a deeper treasury review. Reported profit alone is insufficient.

## Decision
Prioritise one company-year for deeper review and specify the cash-flow or liquidity signal to investigate.

## Scope and boundaries
Walmart and Target; fiscal years 2023–2025 as named in annual filings; USD; annual consolidated figures only. Do not compare nominal quarter totals or forecast returns.

## Requirements
Q1 — Which entity/year has the weakest FCF?

Q2 — Where does profit diverge from CFO?

Q3 — Which entity has the strongest or weakest current ratio?

Q4 — How have FCF and working capital changed across years?

Q5 — What should treasury investigate first and why?

## Required method
1. Identify the annual period end from each 10-K; filter USD, form 10-K, annual duration for flows; instant dates for balance sheet values.
2. Remove comparative duplicates by company, tag and period; pick the latest filing through 31 Dec 2026; confirm 6 rows against statements; treat capex as positive cash outflow.
3. Compute free cash flow = CFO − capex; working capital = current assets − current liabilities; current ratio = CA/CL; cash conversion = CFO/net income when net income > 0.
4. Compare year-on-year and between retailers; flag negative FCF, current ratio < 1 or CFO/net income < 1 as screening signals, not investment conclusions.
5. Chart CFO vs net income, FCF by year and current ratio; prioritise a follow-up with source-backed evidence.

## Acceptance
See [criteria](ACCEPTANCE_CRITERIA.md) and [deliverables](DELIVERABLES.md).
