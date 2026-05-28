Solution Name: Asset Tracker
Tier: Tier 1
End users: IT support (Editor, ~10 people) · All staff (Reader, ~120 people) · IT asset manager (Admin, ~2 people). Peak concurrency: 25.
Sensitivity: Internal Only.

Problem
IT has no reliable record of who has which laptop, monitor, or phone. Spreadsheets drift out of date, and when someone leaves, nobody knows what hardware to reclaim.

Proposed solution
Internal web app to track IT assets and who they're assigned to. IT support checks assets in and out to staff; everyone can look up an asset's current holder; the asset manager manages the catalogue.

Entities (likely)
Asset — asset tag, type (laptop/monitor/phone/other), make, model, serial number, status (in-stock/assigned/retired)
Assignment — asset, assigned-to (app user), assigned-by, assigned date, returned date (null = still held)
Category — small reference table for asset types (manage in Admin)
User — framework Users table (Entra oid + display name + email)

Roles
Reader — look up an asset's current holder + assignment history
Editor — IT support. Check assets in/out, edit asset records
Admin — asset manager. Manage categories, retire assets, delete records (audit-trail only)

Testable acceptance criteria
Editor can check out an asset to a staff member in <= 3 fields and one click
"Currently assigned" view excludes assets with a returned date set
Search by asset tag or serial returns a match in under 500 ms on a 10,000-row dataset
Reader attempting to check out an asset -> 403 Forbidden
Anonymous request -> 401
Retiring an asset soft-deletes it (audit trail retained)

Constraints / out of scope
No barcode/QR scanner hardware integration (manual tag entry for v1)
No procurement or purchase-order workflow
No depreciation / finance calculations
No per-department access restrictions
No external audience

Approved integrations
Microsoft Entra ID (auth)
Azure App Service + Azure SQL + Key Vault + Application Insights
No other external systems
