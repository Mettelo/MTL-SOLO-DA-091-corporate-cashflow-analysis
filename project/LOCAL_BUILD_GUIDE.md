# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Identify the annual period end from each 10-K; filter USD, form 10-K, annual duration for flows; instant dates for balance sheet values.
2. Remove comparative duplicates by company, tag and period; pick the latest filing through 31 Dec 2026; confirm 6 rows against statements; treat capex as positive cash outflow.
3. Compute free cash flow = CFO − capex; working capital = current assets − current liabilities; current ratio = CA/CL; cash conversion = CFO/net income when net income > 0.
4. Compare year-on-year and between retailers; flag negative FCF, current ratio < 1 or CFO/net income < 1 as screening signals, not investment conclusions.
5. Chart CFO vs net income, FCF by year and current ratio; prioritise a follow-up with source-backed evidence.

For Excel, use Data > Get Data > From JSON, expand facts/us-gaap then units/USD; or enter six rows manually from audited statements with provenance. Excel-only is acceptable.

**Expected cleaned grain:** one company × fiscal year. **Columns:** `company,fy,period_end,net_income,cfo,capex,current_assets,current_liabilities,filing_accession`. Save to `data/processed/clean_data.csv`.

**Output columns:** `company,fy,cfo,free_cash_flow,working_capital,current_ratio,cash_conversion,review_flag`. Save to `outputs/summary.csv`.

**Worked example — not source data:** If CFO is $120m and capex $30m, FCF = $90m; if current assets are $80m and liabilities $100m, current ratio = 0.8.

Use source documentation for definitions. Do not quietly drop rows: record exclusions and reasons. Avoid putting raw external data into your public repository unless redistribution is permitted.
