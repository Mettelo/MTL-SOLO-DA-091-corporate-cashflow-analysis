# Download and prepare the data

## Exact input files

| Local filename | Official source |
|---|---|
| `walmart.json` | [Save file / open](https://data.sec.gov/api/xbrl/companyfacts/CIK0000104169.json) |
| `target.json` | [Save file / open](https://data.sec.gov/api/xbrl/companyfacts/CIK0000027419.json) |

**Publisher page:** [Source and documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)

**Fallback:** [Publisher or documented alternative](https://www.sec.gov/edgar/search/)

**Expected size/scope:** Two company-facts JSON files, potentially several MB each; only six annual observations needed. Match period end year, not issuer fiscal-year label; see project brief.

Open each direct URL, save the JSON (Ctrl+S). If SEC rejects the browser request, use EDGAR Search by company name, filter 10-K, and take the audited consolidated cash flow and balance sheet line items for the exact comparable period-end dates specified in the project brief (Walmart FY2023–25; Target FY2022–24); save your transcribed values and filing accession/URL. Respect SEC fair access; no automated bulk collection.

**Required data fields:** entity name; us-gaap NetIncomeLoss (or documented equivalent), NetCashProvidedByUsedInOperatingActivities, PaymentsToAcquirePropertyPlantAndEquipment, AssetsCurrent, LiabilitiesCurrent; units USD; start/end, filed, form, accn, fp, fy.

**Licence and attribution:** SEC EDGAR public financial factual data; cite the issuer, filing accession and SEC. Do not reproduce entire issuer reports, branding or copyrighted narrative. https://www.sec.gov/about/privacy-information

**Data availability (31 December 2026):** SOURCE ROUTE IDENTIFIED — official JSON response was observed; full original payload has not been saved or imported in this workspace. Mettelo's actual-file validation remains pending; request the approved pack if access fails.

## Access and use

Use the company-facts JSON records from SEC EDGAR. Select annual 10-K facts for the stated period ends; use `NetIncomeLoss` (or a documented equivalent), `NetCashProvidedByUsedInOperatingActivities`, `PaymentsToAcquirePropertyPlantAndEquipment`, `AssetsCurrent` and `LiabilitiesCurrent`, together with accession, filing date, unit and period. For flows, confirm the annual duration; for balance-sheet values, confirm the period-end date. If JSON fails, use the audited statements from EDGAR and record the same five facts with filing references.

If Mettelo publishes an approved pack, use that fixed version. If the official route fails and no pack is available, report the project ID, filename and error before beginning. Do not use an unrelated dataset.

Open the file to confirm it contains the expected fields and scope rather than an error page. Record source/version, retrieval date, relevant field mapping and limitations in the analysis or accompanying documentation. Preserve original inputs; do not commit sensitive or restricted files. Use any suitable tool.

## Save the exact files on Windows

These official API endpoints return data, not a download page; the publisher controls whether the browser displays or saves it. Right-click the link and choose **Save link as…**, keeping its specified extension. Do not save a rendered HTML page or a sign-in/error response. If that fails, open Windows PowerShell in the desired local folder and paste the commands below. These use Windows curl.exe to save the publisher's response to the exact filename; no external data is uploaded. Enter your real contact email when prompted; it is used only in the API request User-Agent.

```powershell
$contact = Read-Host 'Your contact email'
curl.exe --fail --location --user-agent "MetteloDatasetDownload/1.0 ($contact)" --output 'walmart.json' 'https://data.sec.gov/api/xbrl/companyfacts/CIK0000104169.json'
curl.exe --fail --location --user-agent "MetteloDatasetDownload/1.0 ($contact)" --output 'target.json' 'https://data.sec.gov/api/xbrl/companyfacts/CIK0000027419.json'
```

Check that each command succeeded, open the file and verify the required fields and scope. If the publisher rejects the request, follow the official fallback or request the Mettelo approved data pack. Do not repeatedly retry blocked access. Actual file import remains pending validation.
