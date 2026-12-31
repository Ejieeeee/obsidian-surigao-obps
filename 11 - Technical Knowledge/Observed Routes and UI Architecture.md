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
- **Building:** `/application/unified/building/single/`, `.../projectregistration/`, `/application/unified/building/checklist/{preevaluation,buildingpermit,otherpermits,otheruploads}/`
- **Occupancy:** `/application/unified/occupancy/single/`, `/application/unified/occupancy/checklist/{electricalpermit,mechanicalpermit,electronicspermit,sanitarypermit,civilstructuralpermit,architecturepermit,completion,occupancy,otheruploads}`
- **Standalone:**
  - `/application/standalone/demolition/` (`.../checklist/demolitionpermit`, `.../otheruploads`)
  - `/application/standalone/excavationembankment` (`.../checklist/excavationpermit`, `.../otheruploads`)
  - `/application/standalone/fencing/` (`.../checklist/fencingpermit`, `.../otheruploads`)
  - `/application/standalone/temporarysidewalkandoccupancy/` (`.../checklist/temporarypermit`, `.../otheruploads`)

## Authenticated Admin / Superadmin Routes (17 Verified)
- `/admin/dashboard/`
- `/admin/preevaluation/`
- `/admin/evaluation/`
- `/admin/assessment/`
- `/admin/permit/`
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
- `GET https://sobpsstaging.poolreno.com/api/sig/get` → **`HTTP 422 Unprocessable Content`** when loading `/admin/assessment/` *(parked — developers fixing per `DEC-05`)*.
- `POST https://sobpsstaging.poolreno.com/api/attachment/upload` → **`HTTP 200 OK`** (`application_type: "pre"`).
- `POST https://sobpsstaging.poolreno.com/api/pre/create` → **`HTTP 200 OK`** (creates Project Registration + triggers auto-assignment to Pre-Eval & Zoning).

## File Upload Limit Notes (Observed Across Portals)
- Public `/register` `Representative` PRC/PTR specimen PDF: **max 10 MB** (PDF only).
- Owner `Building` & all `4 Standalone` uploads: **max 20 MB** (PDF only; Building Architectural Plans requires **OCR PDF**).
- Owner `Occupancy` uploads: **max 15 MB** (PDF only).
- Admin `Manage Accounts > Add Esignature`: Signature Logo PNG/image **max 2 MB**; `.p12` Digital Signature **max 2 MB**.
