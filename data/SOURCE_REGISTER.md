# Source register

## Exact input files

| Local filename | Official source |
|---|---|
| `walmart.json` | [Save file / open](https://data.sec.gov/api/xbrl/companyfacts/CIK0000104169.json) |
| `target.json` | [Save file / open](https://data.sec.gov/api/xbrl/companyfacts/CIK0000027419.json) |

**Publisher page:** [Source and documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)

**Fallback:** [Publisher or documented alternative](https://www.sec.gov/edgar/search/)

**Expected size/scope:** Two company-facts JSON files, potentially several MB each; only six annual observations needed.

Open each direct URL, save the JSON (Ctrl+S). If SEC rejects the browser request, use EDGAR Search by company name, filter 10-K, and take the audited consolidated cash flow and balance sheet line items for the comparable period-end dates in project brief (Walmart FY2023–25; Target FY2022–24); save your transcribed values and filing accession/URL. Respect SEC fair access; no automated bulk collection.

**Required data fields:** entity name; us-gaap NetIncomeLoss (or documented equivalent), NetCashProvidedByUsedInOperatingActivities, PaymentsToAcquirePropertyPlantAndEquipment, AssetsCurrent, LiabilitiesCurrent; units USD; start/end, filed, form, accn, fp, fy.

**Licence and attribution:** SEC EDGAR public financial factual data; cite the issuer, filing accession and SEC. Do not reproduce entire issuer reports, branding or copyrighted narrative. https://www.sec.gov/about/privacy-information

**Data readiness (31 December 2026):** SOURCE ROUTE IDENTIFIED — official JSON response was observed; full original payload has not been saved or imported in this workspace. Before participant release, Mettelo should validate the download/import and optionally upload a fixed source pack.


Publisher source page checked 31 December 2026. Direct URLs are published links or documented API queries; file payload/availability must still be smoke-tested by owner. No representation of full binary verification is made. Fallback is for the same source/cohort, not interchangeable data.


For browser previews or API responses, follow the [download and save-to-file instructions](DOWNLOAD_GUIDE.md).