---
id: OBPS-TECH-001
title: Observed Routes and UI Architecture
type: technical-knowledge
system: Surigao OBPS
module: System-Wide
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - technical
  - routes
  - api
sources:
  - SRC-WEB-001
related:
  - "[[OBPS Admin and Super Admin Portal]]"
  - "[[OBPS Staging Initial Discovery]]"
created: 2026-12-31
updated: 2026-12-31
---

# Observed Routes and UI Architecture

Strictly limited to routes and API endpoints directly observed on `https://sobpsstaging.poolreno.com/` during public discovery and read-only `Superadmin` portal audit (`2026-12-31`).

## Public Routes
- `/` — Unified Sign In & Landing
- `/register` — Self-Registration (`Privacy Policy` modal → `Representative` or `Building Owner`)
- `/applicationstatus` — Public Application Status Tracker
- `/forgotpassword` — Password Reset
- `/privacy` — Privacy Policy
- `/termofservice` — Terms of Service

## Authenticated Applicant / Owner Routes (Verified `HTTP 200`)
- `/application/` — Category Cards (Unified & Standalone)
- `/myprofile` — Owner Profile & Change Password
- `/faqs` — 23 FAQ Accordions (5 sections)
- `/application/feedback/form` — Client Feedback Portal
- **Building:** `/application/unified/building/single/`, `.../projectregistration/`, `/application/unified/building/checklist/{preevaluation,buildingpermit,otherpermits,otheruploads}/`, `/application/unified/building/scheduleavisit`, `/application/unified/building/proceedtopayment`
- **Occupancy:** `/application/unified/occupancy/single/`, `/application/unified/occupancy/bulk/`, `/application/unified/occupancy/scheduleavisit`, `/application/unified/occupancy/checklist/{electricalpermit,mechanicalpermit,electronicspermit,sanitarypermit,civilstructuralpermit,architecturepermit,completion,occupancy,otheruploads}`
- **Standalone:**
  - `/application/standalone/demolition/` (`.../checklist/demolitionpermit`, `.../otheruploads`, `.../scheduleavisit`)
  - `/application/standalone/excavationembankment` (`.../checklist/excavationpermit`, `.../otheruploads`, `.../scheduleavisit`)
  - `/application/standalone/fencing/` (`.../checklist/fencingpermit`, `.../otheruploads`, `.../scheduleavisit`)
  - `/application/standalone/temporarysidewalkandoccupancy/` (`.../checklist/temporarypermit`, `.../otheruploads`, `.../scheduleavisit`)

## Authenticated Admin / Superadmin Routes (17 Verified)
- `/admin/dashboard/`
- `/admin/preevaluation/`
- `/admin/evaluation/`
- `/admin/assessment/`
- `/admin/permit/`
- `/admin/issuance/` *(Building Official & Superadmin issuance queue)*
- `/admin/preevaluation/application` · `/admin/preevaluation/checklistrecommendation`
- `/admin/evaluation/application` · `/admin/evaluation/checklistrecommendation` · `/admin/evaluation/assessment`
- `/admin/manageapplications/`
- `/admin/manageaccounts/`
- `/admin/managelogs/`
- `/admin/manageschedule/`
- `/admin/manageholidays/`
- `/admin/managerequests/`
- `/admin/managefileforsignatory/`
- `/admin/managefees/fees/`
- `/admin/managezoning/`
- `/admin/manageroles/`
- `/admin/reports/`
- `/admin/faqs/`
- `/admin/feedback/dashboard/`

*(18 routes counting `/admin/dashboard/` + 17 sub-pages — every sidebar link loaded `HTTP 200`.)*

## Observed API Anomaly & Endpoints
- `GET https://sobpsstaging.poolreno.com/api/sig/get` → **`HTTP 422 Unprocessable Content`** when loading `/admin/assessment/`, `preeval`, `inspector`, `assessor` *(parked — developers fixing per `DEC-05`)*.
- `POST /api/attachment/upload` → `HTTP 200 OK` (`pre` & Step 4 `otheruploads`).
- `POST /api/pre/create` → `HTTP 200 OK` (creates Project Registration + auto-assigns Pre-Eval & Zoning).
- `POST /api/admin/create/checklist/other` · `POST /api/admin/create/recommendation` · `POST /api/admin/approve/application` → `HTTP 200 OK` (Pre-Eval & Zoning).
- `POST /api/building/create` · `/api/building/create/{plumbing,mechanical,sanitary,electrical,civil_structural,architecture}` · `POST /api/building/submit` (`201`) · `POST /api/other_uploads/status` (`200`).
- `POST /api/admin/reassign/application` → `HTTP 200 OK` (`Add Evaluator` for multi-account roles).
- `POST /api/checklist/approve` → `HTTP 200 OK` (`inspector`, `geodetic`, `sanitary_plumbing`, `electrical`, `mechanical`, `architect`, `civil`, `master_plumber`, `receiver`, `assessor`, `fire`).
- `POST /api/evaluation/{plumbing|electrical|mechanical|architect|structural|master/plumber}/eval` → `HTTP 200 OK` (shared Assessment record).
- `POST /api/schedule/create` (`200`) · `GET /api/schedule/fetch/all` · `POST /api/schedule/create/client` (`201`).
  - **Live Bug:** `GET /api/schedule/fetch/client/{clientId}/{appNo}/` returns **`HTTP 404`** on **Occupancy** because the frontend omits the trailing `occupancy` segment (Building passes `/building`, Demolition passes `/demolition` → both `HTTP 200`).
- `POST /api/occupancy/certificate_completion` · `POST /api/occupancy/certificate_occupancy` · `POST /api/occupancy/inspector_certificate_completion` (`200`).
- `POST /api/ancillary/demolition` · `/api/ancillary/excavation/ground/preparation` · `/api/ancillary/fencing` · `/api/ancillary/temporary/sidewalk/enclosure/occupancy` (`200`).
- `POST /api/assessment/create` (`200` on Building & Standalone; **`HTTP 500` on Occupancy `26-00052-SOBPS`**: `TypeError: Cannot access offset of type string on string` at `ComputationSheetController.php:281`) · `GET /api/assessment/op/item/143` (**`HTTP 500` on Occupancy**: `Attempt to assign property "has_additional_payment" on null` at `ComputationSheetController.php:2880`) · `POST /api/assessment/payment/info` (`201`) · `POST /api/assessment/payment/or` (`200`).
- `POST /api/signatory/signing` (`200` — `.p12` OP & Permit signatures) · `POST /api/admin/approve/issuance` (`200` — releases Permit No.).

## File Upload Limit Notes (Observed Across Portals)
- Public `/register` `Representative` PRC/PTR specimen PDF: **max 10 MB** (PDF only).
- Owner `Building` & all `4 Standalone` uploads: **max 20 MB** (PDF only; Building Architectural Plans requires **OCR PDF**).
- Owner `Occupancy` uploads: **max 15 MB** (PDF only).
- Admin `Manage Accounts > Add Esignature`: Signature Logo PNG/image **max 2 MB**; `.p12` Digital Signature **max 2 MB**.
