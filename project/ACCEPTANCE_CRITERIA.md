# Acceptance criteria — Corporate Cash Flow and Liquidity Review

## Data readiness (mandatory)
Open every approved input and inspect ≥5 rows/cells; confirm exact schema, period and grain, correct source and reuse terms, source size/hash, download date, row counts and scope. Save evidence in D1. If download fails, use documented equivalent route or obtain Mettelo approval; no made-up rows or alternate dataset. Pending source packs must not be marked ready.

## Scenario-specific validation

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Exactly 6 unique company-periods; end dates match scope and comparison_year = year(period_end) (Target labels differ). | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T2 | Exactly five financial inputs per period, 30 traced facts; filter annual durations (52/53 weeks or fiscal year), instant values at correct date; no duplicate selected tags. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T3 | Recompute FCF, working capital, ratio, conversion and CFO−income; absolute monetary tolerance $1 at source scale (or documented rounding); ratios within 0.0001; zero/negative unsuitable denominators null. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T4 | Four within-company YoY results for each change metric; first period null; ratio-based flags recompute exactly. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T5 | Five independently traced statement values including both firms and both statement types; no unqualified dollar-scale comparison or investment conclusion. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |

## Sign-off gates
| Gate | Pass condition |
|---|---|
| A1 | D1 actual approved data opened and provenance complete; Q1–Q5 and scope recorded. |
| A2 | D2 same results when rerun from approved inputs; correct grain, filters, missing values and exclusions; no hidden manual steps. |
| A3 | D3 CSV header/order, row coverage and calculations meet [deliverables](DELIVERABLES.md), including `outputs/source_fact_trace.csv`, `outputs/review_priority.csv`; report quantitatively answers all Q1–Q5. |
| A4 | All three charts labelled with units, dates, cohort and source; figures trace to summary; T1–T5 executed, five source checks recorded; no unresolved material discrepancy. |
| A5 | D5 follows the decision rule below with evidence, comparator, practical owner/timeframe/KPI and limitations. |
| A6 | D6 repository is the participant's assigned delivery repository under Mettelo, reviewer has access; tag and SHA match, contributions/attribution complete; no prohibited data committed. |

## Decision rule
Flag negative free cash flow, current ratio below 1, and cash conversion below 1 when net income is positive. Rank by number of flags, then lower current ratio and lower cash conversion; nulls cannot count as flags. If none flagged, choose the largest documented deterioration in a ratio. Prioritise one company-period, explain why and request two financial line-item reconciliations. Flags are illustrative internal screening rules, not financial-health determinations.

Material gate or test failure blocks sign-off. Unknown, unavailable, suppressed or excluded values must be stated; a BLOCKED test is not a pass. No marks for fictional findings.