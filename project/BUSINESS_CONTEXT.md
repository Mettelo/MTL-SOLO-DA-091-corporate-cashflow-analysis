# Project brief — Corporate Cash Flow and Liquidity Review

## Commission and problem
**Your role:** Finance · FP&A analyst. You are the solo analyst reporting to the **Finance Director** in a simulated commission using authentic published data.

The Finance Director can fund one targeted treasury review this quarter. The consolidated annual statements of two retailers show profits but do not establish which period has cash conversion, capital spending or short-term liquidity concerns. Build a like-for-like three-period diagnostic, distinguish absolute dollar scale from ratio signals, and identify the one company-period whose underlying accounts need review.

## Decision and outcome
Flag negative free cash flow, current ratio below 1, and cash conversion below 1 when net income is positive. Rank by number of flags, then lower current ratio and lower cash conversion; nulls cannot count as flags. If none flagged, choose the largest documented deterioration in a ratio. Prioritise one company-period, explain why and request two financial line-item reconciliations. Flags are illustrative internal screening rules, not financial-health determinations.

## In scope
Walmart FY2023, FY2024, FY2025 (31 Jan 2023/2024/2025) and Target FY2022, FY2023, FY2024 (28 Jan 2023, 3 Feb 2024, 1 Feb 2025), matched by calendar year of period end (2023–2025). Target's 2023 fiscal year has 53 weeks. USD consolidated annual only, filings dated no later than 31 Dec 2026; no investment advice.

Out of scope: work requiring team members, paid services or production infrastructure, unapproved data substitution, fabricated outcomes, and unsupported causal or individual-level conclusions. The dataset represents the specified published source, not a real engagement with its publisher.

## Required business questions
Q1. Which company-period reports the lowest FCF and how does size affect cross-company comparison?

Q2. Where is the largest CFO minus net income gap and what is the cash conversion ratio?

Q3. Which periods are below the 1.0 current-ratio screening threshold?

Q4. What are the annual FCF and working-capital changes for each issuer?

Q5. Which company-period should treasury investigate, and which two statement line items need explanation?

## How to work
1. Create an Excel table with the six period ends and columns from clean_header.csv. Filter SEC JSON by fact tag, period end, USD and 10-K; use actual end date, not SEC fy metadata alone. For balance-sheet instant facts use only end; for flows verify start/end annual duration.
2. Record the selected tag and accession for each metric; if net income is not available under NetIncomeLoss use a documented matching consolidated net-income tag and prove the statement value. Review SEC 10-Ks: Walmart https://www.sec.gov/Archives/edgar/data/104169/000010416925000021/wmt-20250131.htm and Target https://www.sec.gov/Archives/edgar/data/27419/000002741925000091/a2024_annualxreportxfinal.pdf .
3. Calculate in Excel: =[@cfo]-[@capex], =[@current_assets]-[@current_liabilities], =IF([@current_liabilities]>0,[@current_assets]/[@current_liabilities],NA()), =IF([@net_income]>0,[@cfo]/[@net_income],NA()); export unavailable values blank. Use previous row within company only for YoY.
4. Plot CFO and income grouped by company and comparison_year; FCF trend and current ratio trend; note periods, USD and Target 53-week year.

See [calculation and output specification](ANALYSIS_SPECIFICATION.md), [deliverables](DELIVERABLES.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md) and [data download guide](../data/DOWNLOAD_GUIDE.md).
