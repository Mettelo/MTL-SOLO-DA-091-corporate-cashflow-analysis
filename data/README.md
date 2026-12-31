# Data access

Use the company-facts JSON records from SEC EDGAR. Select annual 10-K facts for the stated period ends; use `NetIncomeLoss` (or a documented equivalent), `NetCashProvidedByUsedInOperatingActivities`, `PaymentsToAcquirePropertyPlantAndEquipment`, `AssetsCurrent` and `LiabilitiesCurrent`, together with accession, filing date, unit and period. For flows, confirm the annual duration; for balance-sheet values, confirm the period-end date. If JSON fails, use the audited statements from EDGAR and record the same five facts with filing references.

[Exact download guide](DOWNLOAD_GUIDE.md) · [Source register](SOURCE_REGISTER.md) · [Access verification](ACCESS_VERIFICATION.md). Data status is recorded separately. Source manifest and processed-data folders are optional working structures; provenance and actual input validation remain required.

For browser previews or API responses, follow the [download and save-to-file instructions](DOWNLOAD_GUIDE.md).