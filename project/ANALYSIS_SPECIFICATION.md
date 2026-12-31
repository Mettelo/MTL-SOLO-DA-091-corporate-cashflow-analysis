# Analysis specification — Corporate Cash Flow and Liquidity Review

## Decision
Flag negative free cash flow, current ratio below 1, and cash conversion below 1 when net income is positive. Rank by number of flags, then lower current ratio and lower cash conversion; nulls cannot count as flags. If none flagged, choose the largest documented deterioration in a ratio. Prioritise one company-period, explain why and request two financial line-item reconciliations. Flags are illustrative internal screening rules, not financial-health determinations.

## Walkthrough
1. Create an Excel table with the six period ends and columns from clean_header.csv. Filter SEC JSON by fact tag, period end, USD and 10-K; use actual end date, not SEC fy metadata alone. For balance-sheet instant facts use only end; for flows verify start/end annual duration.
2. Record the selected tag and accession for each metric; if net income is not available under NetIncomeLoss use a documented matching consolidated net-income tag and prove the statement value. Review SEC 10-Ks: Walmart https://www.sec.gov/Archives/edgar/data/104169/000010416925000021/wmt-20250131.htm and Target https://www.sec.gov/Archives/edgar/data/27419/000002741925000091/a2024_annualxreportxfinal.pdf .
3. Calculate in Excel: =[@cfo]-[@capex], =[@current_assets]-[@current_liabilities], =IF([@current_liabilities]>0,[@current_assets]/[@current_liabilities],NA()), =IF([@net_income]>0,[@cfo]/[@net_income],NA()); export unavailable values blank. Use previous row within company only for YoY.
4. Plot CFO and income grouped by company and comparison_year; FCF trend and current ratio trend; note periods, USD and Target 53-week year.

**Illustrative calculation (fictional):** If CFO is $120m and capex $30m, FCF = $90m; if current assets are $80m and liabilities $100m, current ratio = 0.8.

## Output contract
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

## Questions
Q1. Which company-period reports the lowest FCF and how does size affect cross-company comparison?

Q2. Where is the largest CFO minus net income gap and what is the cash conversion ratio?

Q3. Which periods are below the 1.0 current-ratio screening threshold?

Q4. What are the annual FCF and working-capital changes for each issuer?

Q5. Which company-period should treasury investigate, and which two statement line items need explanation?

## Validation
See [acceptance criteria](ACCEPTANCE_CRITERIA.md).