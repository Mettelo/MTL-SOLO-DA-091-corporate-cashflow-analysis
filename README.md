# Corporate Cash Flow and Liquidity Review

**Project:** MTL-SOLO-DA-091 · **Solo** · Finance · FP&A analyst · **Level:** beginner–intermediate · **Estimated effort:** 8–12 hours

## 1. The problem you will solve
You are a solo analyst reporting to the **Finance Director** in a simulated commission using real published data.

The Finance Director can fund one targeted treasury review this quarter. The consolidated annual statements of two retailers show profits but do not establish which period has cash conversion, capital spending or short-term liquidity concerns. Build a like-for-like three-period diagnostic, distinguish absolute dollar scale from ratio signals, and identify the one company-period whose underlying accounts need review.

**Decision and success outcome:** Flag negative free cash flow, current ratio below 1, and cash conversion below 1 when net income is positive. Rank by number of flags, then lower current ratio and lower cash conversion; nulls cannot count as flags. If none flagged, choose the largest documented deterioration in a ratio. Prioritise one company-period, explain why and request two financial line-item reconciliations. Flags are illustrative internal screening rules, not financial-health determinations.

**Scope:** Walmart FY2023, FY2024, FY2025 (31 Jan 2023/2024/2025) and Target FY2022, FY2023, FY2024 (28 Jan 2023, 3 Feb 2024, 1 Feb 2025), matched by calendar year of period end (2023–2025). Target's 2023 fiscal year has 53 weeks. USD consolidated annual only, filings dated no later than 31 Dec 2026; no investment advice.

## 2. Get your data before analysis


## Exact input files

| Local filename | Official source |
|---|---|
| `walmart.json` | [Open/download](https://data.sec.gov/api/xbrl/companyfacts/CIK0000104169.json) |
| `target.json` | [Open/download](https://data.sec.gov/api/xbrl/companyfacts/CIK0000027419.json) |

**Publisher page:** [Source and documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)

**Fallback:** [Publisher or documented alternative](https://www.sec.gov/edgar/search/)

**Expected size/scope:** Two company-facts JSON files, potentially several MB each; only six annual observations needed. Match period end year, not issuer fiscal-year label; see project brief.

Open each direct URL, save the JSON (Ctrl+S). If SEC rejects the browser request, use EDGAR Search by company name, filter 10-K, and take the audited consolidated cash flow and balance sheet line items for the exact comparable period-end dates specified in the project brief (Walmart FY2023–25; Target FY2022–24); save your transcribed values and filing accession/URL. Respect SEC fair access; no automated bulk collection.

**Required data fields:** entity name; us-gaap NetIncomeLoss (or documented equivalent), NetCashProvidedByUsedInOperatingActivities, PaymentsToAcquirePropertyPlantAndEquipment, AssetsCurrent, LiabilitiesCurrent; units USD; start/end, filed, form, accn, fp, fy.

**Licence and attribution:** SEC EDGAR public financial factual data; cite the issuer, filing accession and SEC. Do not reproduce entire issuer reports, branding or copyrighted narrative. https://www.sec.gov/about/privacy-information

**Data readiness (31 December 2026):** SOURCE ROUTE IDENTIFIED — official JSON response was observed; full original payload has not been saved or imported in this workspace. Before participant release, Mettelo should validate the download/import and optionally upload a fixed source pack.




Follow [exact download and access guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md). Open approved files, inspect five source rows/cells, record provenance and source fields, then start analysis. Do not use an unapproved substitute. 

## 3. Business questions
Q1. Which company-period reports the lowest FCF and how does size affect cross-company comparison?

Q2. Where is the largest CFO minus net income gap and what is the cash conversion ratio?

Q3. Which periods are below the 1.0 current-ratio screening threshold?

Q4. What are the annual FCF and working-capital changes for each issuer?

Q5. Which company-period should treasury investigate, and which two statement line items need explanation?

## 4. How to complete it
1. Create an Excel table with the six period ends and columns from clean_header.csv. Filter SEC JSON by fact tag, period end, USD and 10-K; use actual end date, not SEC fy metadata alone. For balance-sheet instant facts use only end; for flows verify start/end annual duration.
2. Record the selected tag and accession for each metric; if net income is not available under NetIncomeLoss use a documented matching consolidated net-income tag and prove the statement value. Review SEC 10-Ks: Walmart https://www.sec.gov/Archives/edgar/data/104169/000010416925000021/wmt-20250131.htm and Target https://www.sec.gov/Archives/edgar/data/27419/000002741925000091/a2024_annualxreportxfinal.pdf .
3. Calculate in Excel: =[@cfo]-[@capex], =[@current_assets]-[@current_liabilities], =IF([@current_liabilities]>0,[@current_assets]/[@current_liabilities],NA()), =IF([@net_income]>0,[@cfo]/[@net_income],NA()); export unavailable values blank. Use previous row within company only for YoY.
4. Plot CFO and income grouped by company and comparison_year; FCF trend and current ratio trend; note periods, USD and Target 53-week year.

Illustrative example (fictional numbers): If CFO is $120m and capex $30m, FCF = $90m; if current assets are $80m and liabilities $100m, current ratio = 0.8.

Tools: Excel/Power Query, Python or SQL; one reproducible approach is sufficient. Power BI optional. [Detailed analysis/output specification](project/ANALYSIS_SPECIFICATION.md) and [local build guide](project/LOCAL_BUILD_GUIDE.md).

## 5. Deliverables
| ID | Required files | Specific acceptance evidence |
|---|---|---|
| D1 | `docs/01-discovery/requirements.md`, `data/metadata/SOURCE_MANIFEST.md`, `data/source_manifest.csv` | Stakeholder, decision, Q1–Q5, scope/field mapping; filenames, source/version, retrieval date, size/hash, row counts, five source checks and licence/portal access. |
| D2 | Editable `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql`; `data/processed/clean_data.csv`; `docs/02-implementation/method_log.md` | Reproducible from approved source, grain one company × fiscal year; all filters/formulas/exclusion logic documented. |
| D3 | `outputs/summary.csv`, `outputs/source_fact_trace.csv`, `outputs/review_priority.csv`, `outputs/data_quality.csv`, `outputs/quality_log.csv`, `outputs/report.pdf` or `outputs/report.md` | Exactly specified headers/rows and all five questions answered quantitatively. Three required visuals (below) and source/period/units/denominators labelled. |
| D4 | `docs/03-validation/test_results.csv`, `docs/03-validation/source_spot_checks.csv` | T1–T5 expected, actual, evidence, pass/fail/blocked and disposition; ≥5 independent checks, no unresolved material issue. |
| D5 | `docs/04-handover/recommendation.md` | Apply stated prioritisation rule; actual value, comparator, linked evidence, owner, next step, due date or timeframe, follow-up metric and limitation for each proposed review. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Assigned delivery repository under Mettelo, exact final commit SHA/tag, artifact links, source/AI disclosure and repeatability instructions. |

### Exact CSV outputs

| Path | Columns in order | Grain/required coverage |
|---|---|---|
| `data/processed/clean_data.csv` | `company,fy,period_end,net_income,cfo,capex,current_assets,current_liabilities,filing_accession` | one company × fiscal year |
| `outputs/summary.csv` | `company,fy,period_end,comparison_year,net_income,cfo,capex,free_cash_flow,working_capital,current_ratio,cash_conversion,cfo_minus_net_income,fcf_yoy_change,working_capital_yoy_change,flag_count,review_flag` | six comparable company-periods |
| `outputs/source_fact_trace.csv` | `company,fy,period_end,metric,tag,value_usd,accession,filing_url,filed_date,statement_location` | 30 metric rows (5 × 6 periods), with each fact's actual accession; separate filings may supply facts. |
| `outputs/review_priority.csv` | `company,comparison_year,flag_count,current_ratio,cash_conversion,review_reason,required_evidence` | Six scored periods; one selected priority in recommendation. |
| `outputs/data_quality.csv` | `check_id,input_count,retained_count,excluded_count,missing_count,reason,unit` | One row per meaningful filter or quality check; don't add overlapping counts. |
| `outputs/quality_log.csv` | `check_id,issue,affected_rows,action,evidence` | One row per material issue or empty header if none. |
| `docs/03-validation/source_spot_checks.csv` | `check_id,source_file,source_locator,metric,expected,actual,status,evidence` | At least five independent checks. |

Use blank CSV cells for not available, not zero. Record units: percentages as proportions unless header says pct/pp; `*_pp` is percentage-point number, `*_pct` is percentage number. Do not round before calculation; display in suitable units, with rounding noted.

### Decision pack
- One-page decision summary, followed by methods, data quality and limitations (2–4 pages total or equivalent Markdown).
- Chart 1: Clustered CFO vs net income (six periods, USD m).
- Chart 2: FCF and YoY trend by issuer (USD m).
- Chart 3: Current ratio and cash conversion by comparable period (ratios, 1 reference line).
- Each conclusion links to a relevant table/chart and numerical result, with scope/denominator.
- Provide editable source, not screenshot-only. Supporting tables must be exports of the analysis or traceable calculations.

## 6. Acceptance criteria
- T1: Exactly 6 unique company-periods; end dates match scope and comparison_year = year(period_end) (Target labels differ).
- T2: Exactly five financial inputs per period, 30 traced facts; filter annual durations (52/53 weeks or fiscal year), instant values at correct date; no duplicate selected tags.
- T3: Recompute FCF, working capital, ratio, conversion and CFO−income; absolute monetary tolerance $1 at source scale (or documented rounding); ratios within 0.0001; zero/negative unsuitable denominators null.
- T4: Four within-company YoY results for each change metric; first period null; ratio-based flags recompute exactly.
- T5: Five independently traced statement values including both firms and both statement types; no unqualified dollar-scale comparison or investment conclusion.

Use [full acceptance criteria](project/ACCEPTANCE_CRITERIA.md), [assessment rubric](project/ASSESSMENT_RUBRIC.md) and validation log. Data ready, all D1–D6, correct checks, traceability and own Mettelo delivery repository are mandatory. Material errors block sign-off.

## 7. Submit your work
Create/use your assigned **private repository under the Mettelo GitHub organisation** (recommended naming pattern `MTL-SOLO-DA-091-<github-username>`, unless assigned another name). Never commit your solution to this master challenge. Accept invitation, select owner Mettelo, upload authored files, commit and tag `v1.0-mettelo-submission`. If organisation permission is missing, request provisioning. Submit exact URL, tag and final SHA using the designated Mettelo submission channel. Full [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission template](submission/FINAL_SUBMISSION.md).

## 8. Project navigation
[Getting started](project/GETTING_STARTED.md) · [Project brief](project/PROJECT_BRIEF.md) · [Data download](data/DOWNLOAD_GUIDE.md) · [Analysis specification](project/ANALYSIS_SPECIFICATION.md) · [Deliverables](project/DELIVERABLES.md) · [Acceptance](project/ACCEPTANCE_CRITERIA.md) · [Submission](submission/SUBMISSION_GUIDE.md)
