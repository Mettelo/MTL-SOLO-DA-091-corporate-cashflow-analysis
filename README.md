# Corporate Cash Flow and Liquidity Review

**Project:** MTL-SOLO-DA-091 · **Solo** · Finance · FP&A analyst · **Level:** beginner–intermediate · **Estimated effort:** 8–12 hours

## 1. The case study

You are the analyst commissioned by the **Finance Director**. An investment committee needs a comparable view of cash generation and short-term liquidity across two US retailers before deciding which company warrants a deeper treasury review. Reported profit alone is insufficient.

**Business decision:** Prioritise one company-year for deeper review and specify the cash-flow or liquidity signal to investigate.

This is a simulated business commission using real public data, not a claim of work commissioned by the data publisher. One participant owns all stages; no team, paid cloud service or advanced machine learning is required.

**Scope:** Walmart and Target; fiscal years 2023–2025 as named in annual filings; USD; annual consolidated figures only. Do not compare nominal quarter totals or forecast returns.

## 2. Get the data first

## Exact input files

| Local filename | Official source |
|---|---|
| `walmart.json` | [Open/download](https://data.sec.gov/api/xbrl/companyfacts/CIK0000104169.json) |
| `target.json` | [Open/download](https://data.sec.gov/api/xbrl/companyfacts/CIK0000027419.json) |

**Publisher page:** [Source and documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)

**Fallback:** [Publisher or documented alternative](https://www.sec.gov/edgar/search/)

**Expected size/scope:** Two company-facts JSON files, potentially several MB each; only six annual observations needed.

Open each direct URL, save the JSON (Ctrl+S). If SEC rejects the browser request, use EDGAR Search by company name, filter 10-K, and take the audited consolidated cash flow and balance sheet line items for the same fiscal years; save your transcribed values and filing accession/URL. Respect SEC fair access; no automated bulk collection.

**Required data fields:** entity name; us-gaap NetIncomeLoss (or documented equivalent), NetCashProvidedByUsedInOperatingActivities, PaymentsToAcquirePropertyPlantAndEquipment, AssetsCurrent, LiabilitiesCurrent; units USD; start/end, filed, form, accn, fp, fy.

**Licence and attribution:** SEC EDGAR public financial factual data; cite the issuer, filing accession and SEC. Do not reproduce entire issuer reports, branding or copyrighted narrative. https://www.sec.gov/about/privacy-information

**Data readiness (31 December 2026):** SOURCE ROUTE IDENTIFIED — official JSON response was observed; full original payload has not been saved or imported in this workspace. Before participant release, Mettelo should validate the download/import and optionally upload a fixed source pack.


Read [download guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md) before importing. If the file is unavailable, follow the fallback above and contact Mettelo only if both routes fail; do not invent the dataset. Raw data goes in `data/raw/`. For Excel, use Data > Get Data > From JSON, expand facts/us-gaap then units/USD; or enter six rows manually from audited statements with provenance. Excel-only is acceptable.

## 3. Questions to answer

Q1 — Which entity/year has the weakest FCF?

Q2 — Where does profit diverge from CFO?

Q3 — Which entity has the strongest or weakest current ratio?

Q4 — How have FCF and working capital changed across years?

Q5 — What should treasury investigate first and why?

## 4. How to complete the project

1. Identify the annual period end from each 10-K; filter USD, form 10-K, annual duration for flows; instant dates for balance sheet values.
2. Remove comparative duplicates by company, tag and period; pick the latest filing through 31 Dec 2026; confirm 6 rows against statements; treat capex as positive cash outflow.
3. Compute free cash flow = CFO − capex; working capital = current assets − current liabilities; current ratio = CA/CL; cash conversion = CFO/net income when net income > 0.
4. Compare year-on-year and between retailers; flag negative FCF, current ratio < 1 or CFO/net income < 1 as screening signals, not investment conclusions.
5. Chart CFO vs net income, FCF by year and current ratio; prioritise a follow-up with source-backed evidence.

**Illustrative calculation (fictional numbers):** If CFO is $120m and capex $30m, FCF = $90m; if current assets are $80m and liabilities $100m, current ratio = 0.8.

Recommended tools: Excel/LibreOffice for small CSVs, Power Query for JSON and workbooks, or Python/pandas or SQL. Choose one reproducible workflow; Power BI is optional for visuals, not a requirement.

## 5. Deliverables

| ID | Deliverable and exact submission location | Minimum acceptance |
|---|---|---|
| D1 | `docs/01-discovery/analysis_plan.md` + completed `data/source_manifest.csv` | Decision, Q1–Q5, scope, source URLs, actual download date and version, row counts, exclusions and data limitations. |
| D2 | `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql` plus import/run instructions; `data/processed/clean_data.csv` | Repeatable source-to-clean-to-output workflow; cleaned grain: one company × fiscal year; fields as specified below. |
| D3 | `outputs/summary.csv` + `outputs/report.pdf` (or `report.md`) + editable analysis file | All Q1–Q5 answered with correct values, counts, denominators; three relevant visuals: CFO versus income, FCF trend, current ratio comparison. |
| D4 | `docs/03-validation/test_results.csv` + `outputs/quality_log.csv` | T1–T5 passed or exception justified; at least five traced source checks; corrections/exclusions logged. |
| D5 | `outputs/recommendations.md` | 2–3 decision-ready actions, each with evidence, owner, timeframe, follow-up KPI and limitation. |
| D6 | `submission/FINAL_SUBMISSION.md` | Link to own repo/workspace; run instructions, file links, source credit and self-assessment; no raw restricted files. |

Clean CSV columns: `company,fy,period_end,net_income,cfo,capex,current_assets,current_liabilities,filing_accession`.

Summary CSV columns: `company,fy,cfo,free_cash_flow,working_capital,current_ratio,cash_conversion,review_flag`.

Quality log columns: `check_id,issue,affected_rows,action,evidence`.


## 6. Acceptance and success

T1 — Exactly six unique company-year rows; fiscal period documented.

T2 — Check two cash flow and two balance sheet values against the filings.

T3 — FCF equals CFO less positive capex; current ratio and conversion are null for invalid denominators.

T4 — No quarterly values or duplicate comparative filings included.

T5 — All dollar units and fiscal year-ends consistent; no unsupported investment recommendation.

Success means evidence is complete, traceable, repeatable and actionable. No target business improvement is assumed from historical data. Read [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [assessment rubric](project/ASSESSMENT_RUBRIC.md).

## 7. Where to work

- [Getting started](project/GETTING_STARTED.md) and [local build](project/LOCAL_BUILD_GUIDE.md)
- [Business context](project/BUSINESS_CONTEXT.md) and [project brief](project/PROJECT_BRIEF.md)
- [Data sources](data/DATA_SOURCES.md), [download guide](data/DOWNLOAD_GUIDE.md), [source register](data/SOURCE_REGISTER.md)
- [Deliverables](project/DELIVERABLES.md), [traceability](project/REQUIREMENTS_TRACEABILITY.md), [success metrics](project/SUCCESS_METRICS.md)
- [Analysis](analysis/README.md), [outputs](outputs/README.md), [tests](tests/README.md)

## 8. Submission

Use your own authorised workspace/repository; preserve the original Mettelo brief. Complete [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission](submission/FINAL_SUBMISSION.md). Do not share private data, raw restricted files or credentials. Credit Mettelo as the project brief and the original publisher as data source.
