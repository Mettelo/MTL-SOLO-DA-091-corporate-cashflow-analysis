# Analysis workspace

Create analysis.xlsx, analysis.ipynb or analysis.sql here; include instructions to reproduce all outputs. Follow [local build guide](../project/LOCAL_BUILD_GUIDE.md).

1. Identify the annual period end from each 10-K; filter USD, form 10-K, annual duration for flows; instant dates for balance sheet values.
2. Remove comparative duplicates by company, tag and period; pick the latest filing through 31 Dec 2026; confirm 6 rows against statements; treat capex as positive cash outflow.
3. Compute free cash flow = CFO − capex; working capital = current assets − current liabilities; current ratio = CA/CL; cash conversion = CFO/net income when net income > 0.
4. Compare year-on-year and between retailers; flag negative FCF, current ratio < 1 or CFO/net income < 1 as screening signals, not investment conclusions.
5. Chart CFO vs net income, FCF by year and current ratio; prioritise a follow-up with source-backed evidence.
