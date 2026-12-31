# Corporate Cash Flow and Liquidity Review

**Project:** MTL-SOLO-DA-091 · **Solo project**  
**Career focus:** Financial analyst / FP&A analyst · **Stakeholder:** Finance Director

## Business context and problem statement

The finance team is preparing its annual review of two large US retailers: Walmart and Target. The director has income statements, cash-flow statements and balance sheets but no consolidated view of whether reported earnings are converting into cash, whether capital expenditure is reducing available cash, or whether short-term obligations are adequately covered. The two retailers use different fiscal-year labels, so an unaligned comparison could lead to the wrong conclusion.

## Your assignment

Produce a comparative cash-flow and liquidity assessment that allows the director to identify the retailer and reporting period that most warrants further treasury investigation. The recommendation must distinguish a weak financial indicator from evidence of actual financial distress.

**Scope:** Three comparable reporting periods ending in 2023, 2024 and 2025: Walmart FY2023–25 (31 January each year); Target FY2022–24 (28 January 2023, 3 February 2024 and 1 February 2025). Use consolidated, annual USD figures; acknowledge Target's 53-week year. No share-price forecasts or investment recommendations.

## Data and resources

**Data availability:** The official source is identified; the exact downloaded payload is still pending validation by Mettelo. Use the approved data pack once available or the specified official download if accessible. If neither opens, report the issue before starting.

**How to save the file:** Right-click the exact API link below and choose **Save link as…** (Edge/Chrome on Windows); save with the listed filename. A JSON response opening as text is expected. If the browser will not save the response correctly, use the [file-download commands](data/DOWNLOAD_GUIDE.md#save-the-exact-files-on-windows).

| Save as | Download / source |
|---|---|
| `walmart.json` | [Save file / open](https://data.sec.gov/api/xbrl/companyfacts/CIK0000104169.json) |
| `target.json` | [Save file / open](https://data.sec.gov/api/xbrl/companyfacts/CIK0000027419.json) |

Use the company-facts JSON records from SEC EDGAR. Select annual 10-K facts for the stated period ends; use `NetIncomeLoss` (or a documented equivalent), `NetCashProvidedByUsedInOperatingActivities`, `PaymentsToAcquirePropertyPlantAndEquipment`, `AssetsCurrent` and `LiabilitiesCurrent`, together with accession, filing date, unit and period. For flows, confirm the annual duration; for balance-sheet values, confirm the period-end date. If JSON fails, use the audited statements from EDGAR and record the same five facts with filing references.

**Publisher:** [Source and documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) · **Alternative access:** [Publisher or documented alternative](https://www.sec.gov/edgar/search/). [Detailed download guide](data/DOWNLOAD_GUIDE.md) · [Source/access status](data/ACCESS_VERIFICATION.md).

**Attribution and handling:** SEC EDGAR public financial factual data; cite the issuer, filing accession and SEC. Do not reproduce entire issuer reports, branding or copyrighted narrative. https://www.sec.gov/about/privacy-information Keep restricted or large original inputs outside the delivery repository; provide source links or an approved accessible data path instead.

## Analytical requirements

Your approach is your decision. Your work must address the following questions and evidence requirements:

1. Compare net income with net cash from operating activities (CFO) across the six company-periods. Identify the largest divergence and explain what information is needed to investigate it.
2. Assess free cash flow (CFO less capital expenditure), working capital (current assets less current liabilities), current ratio and cash conversion (CFO/net income where meaningful).
3. Evaluate annual movements within each retailer and compare ratios across comparable period ends; distinguish absolute cash generation from differences in company scale.
4. Identify the company-period warranting further review, supported by the actual indicators and a comparison against other periods. Explain the limitations of using screening thresholds such as a current ratio below 1.

## Tools and approach

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

## Expected deliverables

### Deliverable 1 — Consolidated financial analysis
- A consolidated financial comparison covering all six company-periods. Include issuer, fiscal year, period end, net income, CFO, capital expenditure, current assets and current liabilities, together with calculated cash and liquidity indicators.
- Provide source references for the five financial inputs per period (30 fact references), including filing accession and statement or fact location. Preserve units and document any restatement or mapping choice.

Acceptable format: an editable workbook, SQL project, notebook/script, BI model, or equivalent working analysis with accessible supporting data or source references.

### Deliverable 2 — Cash flow and liquidity review
- An executive-facing financial review showing cash generation versus earnings, movements in free cash flow and working capital, and current ratio/cash conversion comparisons. Include a comparative view covering both retailers and all period ends.
- Explain the material movements and identify any weak or deteriorating indicators with figures and context. The reader should be able to identify the period of concern without opening the working file.

Acceptable format: dashboard, analytical report or presentation, with supporting figures/tables and an accessible export or preview if the authoring platform requires a licence or login.

### Deliverable 3 — Treasury investigation recommendation
- A treasury review recommendation identifying one company-period, two financial line items or reconciliation questions for further investigation, the numerical evidence supporting the selection, and the information that would be needed before drawing a stronger conclusion.

Acceptable format: concise action brief, written recommendations or a clearly labelled recommendation section within Deliverable 2. The three outcomes must be identifiable; they need not be three separate files.

## Acceptance criteria

The project is complete when all three outcomes are present and the following evidence can be reviewed:

- The six reporting periods are aligned by end year, not issuer FY label; figures are from annual consolidated filings and denominated consistently in USD.
- Each financial input is traceable to an appropriate filing; duplicate facts and quarterly values are not counted. At least five representative values are checked against source documentation.
- All calculated indicators and year-on-year changes reconcile to the financial inputs; unavailable or inappropriate ratios are explicitly marked, not forced to zero.
- The decision product presents the evidence behind the review priority and acknowledges size differences and the 53-week period; it does not present a treasury review flag as a credit or investment conclusion.
- The chosen approach is reproducible or auditable from accessible working files and sources; key figures in the decision product match the analysis. Record representative independent source checks and material limitations in a location the reviewer can identify.
- The submission is accessible to authorised Mettelo reviewers, and no unauthorised personal/restricted material or fabricated result is included.

## How to submit

1. Accept the Mettelo GitHub organisation invitation. Open your assigned delivery repository under [Mettelo](https://github.com/orgs/Mettelo/repositories), or create a **private repository owned by Mettelo** if you have permission. Recommended name: `MTL-SOLO-DA-091-<github-username>`. Use the assigned name if provided. If you cannot select Mettelo as owner, request provisioning rather than using a personal namespace.
2. Complete the analysis in your delivery repository, not in this master challenge. Organise your work so a reviewer can locate the three deliverables, source references, calculations and evidence. The provided folders and CSV headers are optional starting points, not a requirement to create separate files for every check.
3. Include a clear README in your delivery repository with the problem, tools used, source and version/access details, how to reproduce or inspect the analysis, links to the three deliverables, and any limitations or external/AI assistance. Commit your authored work; do not commit restricted or personal source data. Tag the final commit `v1.0-mettelo-submission`.
4. Submit the repository URL, tag and final commit SHA through the designated Mettelo submission channel; ensure Mettelo reviewers can access all necessary materials. See [submission guide](submission/SUBMISSION_GUIDE.md).

---

[Project brief](project/PROJECT_BRIEF.md) · [Deliverables](project/DELIVERABLES.md) · [Assessment rubric](project/ASSESSMENT_RUBRIC.md) · [Data access](data/DOWNLOAD_GUIDE.md) · [Submission guide](submission/SUBMISSION_GUIDE.md)
