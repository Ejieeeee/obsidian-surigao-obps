---
id: OBPS-QA-001
title: OBPS End-to-End Building Permit Test Log
type: qa-scenario
system: Surigao OBPS
module: Building Permit Lifecycle
status: completed
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - qa
  - executed-staging-test
  - building-permit
sources:
  - SRC-WEB-001
related:
  - "[[OBPS Applicant and Owner Portal]]"
  - "[[OBPS Pre-Evaluation and Zoning Portal]]"
  - "[[OBPS Evaluation and Inspection Portal]]"
  - "[[OBPS Receiving Assessment Fire and Issuance Portal]]"
  - "[[OBPS Process Flows Reference]]"
  - "[[OBPS Owner Decisions Log]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS End-to-End Building Permit Test Log (Track 1 — **Completed**)

Live staging test sequence executed per `DEC-06`: **Building Application (Issued)** → Occupancy Application → 4 Standalone Permits.

## 1. Negative / Alternate Path Verified — `26-000074-SOBPS` (`Disapproved`)
- **Application No.:** `26-000074-SOBPS` (`id: 79`, `clearanceId: 76`) — submitted `2026-12-31 @ 10:52:03 AM` with 9 PDFs (discovered conditional `Sole Proprietorship` upload `ID of applicant/company owner with three signature specimen`, `max 20 MB`).
- **Outcome:** Executed `Pre-Evaluator → Disapproved` (`POST /api/admin/approve/application` `HTTP 200`), live-verifying **`OBPS-BR-009`**: all evaluator badges `1–11` marked `N/A`, `Proceed Application` hidden on Owner row, and `DISAPPROVED` logged in Action/Remarks trail. Retained as reference record (not reused).

## 2. Full End-to-End Happy Path — `26-000075-SOBPS` → Permit **`26-07-00000049-BA`**
- **Application No.:** **`26-000075-SOBPS`** (`id: 80`, `building.id: 69`, `clearance.id: 77`)
- **Issued Building Permit No.:** **`26-07-00000049-BA`**
- **OP / OR / FSEC:** OP **`26-00000137`** (`₱ 1,720.00`) · Demo OR **`OR-2026-000075`** · Demo FSEC **`FSEC-2026-00075`**
- **Applicant Persona:** `Juan Dela Cruz` (`Owner`) — `Two-Storey Residential Building E2E Test` (`Sole Proprietorship`, `Group A-1`, `Type I`, `120 m²`, `₱ 2,500,000.00`, `Brgy. Washington, Surigao City`)

| Stage | Actor | Result | Key Endpoint / Evidence |
| --- | --- | --- | --- |
| **1. Project Registration** | `Owner` | **Pass (`200`)** | 9 PDFs uploaded; `POST /api/pre/create` → `200` (`id: 80`). Auto-assigned to Pre-Eval & Zoning. |
| **2. Zoning Recommendation** | `Zoning` | **Pass (`200`)** | Selected `A-1 Residential Dwellings (R-1)`; `POST /api/admin/create/recommendation` (`id: 160`); `POST /api/admin/approve/application` (`type: "zoning"`, `id: 2456`). Confirmed mobile no. masked (`OBPS-BR-006`). |
| **3. Pre-Eval Checklist & Approval** | `Pre-Evaluator` | **Pass (`200`)** | `POST /api/admin/create/checklist/other` (`id: 72`); `POST /api/admin/approve/application` (`type: "pre"`, `sms_sent: true`, `id: 2458`). Unlocked `Proceed Application`. |
| **4. Step 2 Building Permit Form** | `Owner` | **Pass (`200`)** | `POST /api/building/create` (`building.id: 69`). |
| **5. Step 3 Other Permits (6)** | `Owner` | **Pass (`200`/`201`)** | All 6 accordions saved (`Plumbing`, `Mechanical`, `Sanitary`, `Electrical`, `Civil/Structural`, `Architectural`); `POST /api/building/submit` → `201` (`id: 1225`). |
| **6. Step 4 Uploads (23 PDFs)** | `Owner` | **Pass (`200`)** | All 23 slots uploaded (`max 20 MB`; `Architectural Plans` OCR PDF); `POST /api/other_uploads/status` → `200` (`id: 1226`). |
| **7. Site Inspection** | `Inspector` | **Pass (`200`)** | Gate verified: only `Admin` & `Inspector` saw app pre-inspection. `Date of Inspection*` set; `POST /api/checklist/approve` (`type: "inspector"`, `id: 2459`). Unlocked 5 auto-assigned evaluators + `Fire`. |
| **8. Line & Grade** | `Geodetic` | **Pass (`200`)** | `POST /api/checklist/approve` (`type: "geodetic"`, `id: 2460`). |
| **9. Auto-Assigned Trades (3)** | `Sanitary`, `Electrical`, `Mechanical` | **Pass (`200`)** | Checklist `Save` (`id: 2461–2463`) → shared Assessment `id: 138` (`Type I`) → `Approved` (`id: 2464–2466`). |
| **10. Visit Schedule Slot** | `Admin` → `Owner` | **Pass (`200`/`201`)** | Admin created `2026-12-31` `14:00–23:00` (`10` slots, `POST /api/schedule/create`, `id: 96`). Receiver unlocked `Schedule a visit`; Owner booked `2 PM - 11 PM` (`POST /api/schedule/create/client`, `id: 108`). |
| **11. Hard Copy Comparison** | `Receiver` | **Pass (`200`)** | `Approved` unlocked on scheduled visit date (`POST /api/checklist/approve`, `type: "receiver"`, `id: 2468`). Unlocked `Claim Stub`. |
| **12. Manual Multi-Account Assign** | `Admin` | **Pass (`200`)** | Assigned `Architect`, `Civil/Structural`, and `Master Plumber` via `Add Evaluator` (`POST /api/admin/reassign/application`). |
| **13. Remaining Trades (3)** | `Architect`, `Civil`, `Master Plumber` | **Pass (`200`)** | Checklists (`id: 2469, 2471, 2473`) → Assessment `id: 138` → `Approved` (`id: 2470, 2472, 2474`). All 8 badges green (`6` = `N/A`). Unlocked `Assessor`! |
| **14. Transaction Computation** | `Assessor` | **Pass (`200`)** | `BUILDING` checked (`120 m²`) → Filing `₱500` + Inspection `₱300` + Certification `₱200` + Building Permit `₱720` = **`₱ 1,720.00`** (`POST /api/assessment/create`); `Approved` (`id: 2475`). |
| **15. OP Digital Signature** | `Building Official` | **Pass (`200`)** | `Sign OP` via `.p12` password (`POST /api/signatory/signing` — *"Signatory successfully signed."*). |
| **16. Payment Mode Selection** | `Owner` | **Pass (`201`)** | Selected `Face to Face Payment at the City Treasurer’s Office` + checkbox (`POST /api/assessment/payment/info`, `id: 81`). |
| **17. Official Receipt (`OR`)** | `Building Official` | **Pass (`200`)** | Entered `OR-2026-000075` (`POST /api/assessment/payment/or`). Unlocked `Fire` approval! |
| **18. Fire Marshal (`FSEC`)** | `Fire Evaluator` | **Pass (`200`)** | Verified `OBPS-BR-003` gate; saved `FSEC-2026-00075` (`id: 2476`); `Approved` post-OR (`id: 2477`). |
| **19. Permit Signing & Release** | `Building Official` | **Pass (`200`)** | `Sign Permit` (`.p12` → `POST /api/signatory/signing`) → green **`Issuance`** (`POST /api/admin/approve/issuance`). |
| **20. Post-Issuance Linkage** | `Owner` | **Pass** | Building row exposes **`Permit`** button; **`Occupancy > Apply Now`** lists **`Building Permit No. 26-07-00000049-BA`**! |

## 3. Staging Defects & UX Findings Logged (Per `DEC-05` — Do Not Fix / Exclude From Videos)
1. **Unmarked Server-Required Fields (`HTTP 422`):**
   - `Electrical Permit *` → `Proposed Date of Installation` has no `*` marker.
   - `Architectural Permit *` → `Percentage of Building Footprint`, `Impervious Surface Area`, and `Unpaved Surface Area` have no `*` markers.
   - Evaluation `Assessment` → `Type of Construction *` returns `HTTP 422` if blank.
2. **All 23 Step 4 Upload Slots Effectively Required:** None show `*`, yet `Submit` stays disabled until slot #23 (`DOLE CSHP`) is uploaded.
3. **PO Discrepancies Confirmed Live on Step 4:** `UNDERTAKING TO THE BFP` is absent; `Data Privacy Consent` has no downloadable template link.
4. **Inconsistent Helper & Summary Display:** `Mechanical Permit *` omits `"Click here"` copy-to-Supervisor button; Owner payment page displayed `TOTAL ₱ 0.00` despite OP being `₱ 1,720.00`.
5. **Minor Typos:** `"Reveiw"`, `"ACOMPLISHED"`, `"Ventillation"`, `"Pheumatics"`, `"Permament"`, and `Sanitary` checklist copy-paste line citing *"Electrical Section/Unit"*.
6. **Pre-existing Staging Data Note:** Latest configured Visit slot ended `Dec. 23, 2026`; Admin must keep future slots populated in `/admin/manageschedule/` or `Owner → Schedule a Visit` shows empty time slots.

## 4. Next Tracks (`DEC-06`)
- [ ] **Track 2:** Occupancy Application (linked to **`26-07-00000049-BA`**)
- [ ] **Track 3:** 4 Standalone / Ancillary Permits (`Demolition`, `Excavation & Embankment`, `Fencing`, `Temp. Sidewalk Enclosure & Occupancy`)
