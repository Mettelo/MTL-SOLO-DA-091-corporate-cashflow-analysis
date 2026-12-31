# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Create an Excel table with the six period ends and columns from clean_header.csv. Filter SEC JSON by fact tag, period end, USD and 10-K; use actual end date, not SEC fy metadata alone. For balance-sheet instant facts use only end; for flows verify start/end annual duration.
2. Record the selected tag and accession for each metric; if net income is not available under NetIncomeLoss use a documented matching consolidated net-income tag and prove the statement value. Review SEC 10-Ks: Walmart https://www.sec.gov/Archives/edgar/data/104169/000010416925000021/wmt-20250131.htm and Target https://www.sec.gov/Archives/edgar/data/27419/000002741925000091/a2024_annualxreportxfinal.pdf .
3. Calculate in Excel: =[@cfo]-[@capex], =[@current_assets]-[@current_liabilities], =IF([@current_liabilities]>0,[@current_assets]/[@current_liabilities],NA()), =IF([@net_income]>0,[@cfo]/[@net_income],NA()); export unavailable values blank. Use previous row within company only for YoY.
4. Plot CFO and income grouped by company and comparison_year; FCF trend and current ratio trend; note periods, USD and Target 53-week year.

**Scope**: Walmart FY2023, FY2024, FY2025 (31 Jan 2023/2024/2025) and Target FY2022, FY2023, FY2024 (28 Jan 2023, 3 Feb 2024, 1 Feb 2025), matched by calendar year of period end (2023–2025). Target's 2023 fiscal year has 53 weeks. USD consolidated annual only, filings dated no later than 31 Dec 2026; no investment advice.

**Illustrative calculation:** If CFO is $120m and capex $30m, FCF = $90m; if current assets are $80m and liabilities $100m, current ratio = 0.8.

**Output contract:** [analysis specification](ANALYSIS_SPECIFICATION.md) and [deliverables](DELIVERABLES.md). Export exact required CSVs, not just screenshots. Record excluded rows, preserve source and rerun workflow.