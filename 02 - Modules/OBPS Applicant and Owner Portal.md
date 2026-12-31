---
id: OBPS-MOD-002
title: OBPS Applicant and Owner Portal
type: module
system: Surigao OBPS
module: Applicant and Owner Portal
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - module
  - applicant
  - owner
sources:
  - SRC-WEB-001
  - SRC-GDOC-001
  - SRC-GDOC-002
related:
  - "[[OBPS Admin and Super Admin Portal]]"
  - "[[OBPS Process Flows Reference]]"
  - "[[OBPS Business Rules Reference]]"
  - "[[Observed Routes and UI Architecture]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Applicant and Owner Portal

Verified read-only audit conducted **2026-12-31** signed in as demo **`Owner` (`Juan Dela Cruz` / `JDC`)** on `https://sobpsstaging.poolreno.com/application/`. Zero records submitted, modified, or deleted; zero HTTP `>= 400` or console errors observed across the entire Owner portal.

## 1. Navigation & Menus
- **Avatar Menu (`JDC`):** `My Profile` (`/myprofile`), `Log out`.
- **Sidebar:** `Application` (`/application/`), `FAQ` (`/faqs` — 23 accordion questions in 5 sections), `Feedback` (`/application/feedback/form` — Client Feedback Portal with Data Privacy notice).
- **`/application/` Category Cards (6 Permit Types):**
  - **Unified Applications:** `BUILDING APPLICATION` (`/application/unified/building/single/`), `OCCUPANCY APPLICATION` (`/application/unified/occupancy/single/`)
  - **Standalone:** `DEMOLITION APPLICATION` (`/application/standalone/demolition/`), `EXCAVATION & EMBANKMENT APPLICATION` (`/application/standalone/excavationembankment`), `FENCING APPLICATION` (`/application/standalone/fencing/`), `TEMPORARY SIDEWALK ENCLOSURE AND OCCUPANCY APPLICATION` (`/application/standalone/temporarysidewalkandoccupancy/`)

## 2. Dashboard Tables & Evaluator Legends (Demo `Juan Dela Cruz`)
| Category | Rows | Evaluation / Inspector Columns | Key Row Actions |
| --- | ---: | --- | --- |
| **Building** | 23 | `1–7, 9, 11` *(omits `#10` Zoning)* | `View Zoning Instruction`, `Building Checklist`, `Recommendation`, `View Recommendation`, `Download Form`, `Resume Application`, `View Status`, `Claim Stub`, `Endorsement Letter`, `Checklist`, `Permit`, `View Findings`, `View Application` |
| **Occupancy** | 10 | `1–7, 11` *(legend lists `1–8, 11`; omits `#9, #10`)* | `Permit`, `View Status`, `View Findings`, `View Application`, `Reschedule visit` (`Non-Issuance` badge) |
| **Demolition** | 6 | `3` (Civil), `9` (Inspector) | `View Status`, `View Findings`, `Resubmit Application`, `Permit`, `View Application` (`Revoked` label) |
| **Excavation & Embankment** | 4 | `1` (Geodetic), `3` (Civil), `9` (Inspector) | `View Status`, `View Findings`, `View Application`, `Resubmit Application` |
| **Fencing** | 5 | `1` (Geodetic), `2` (Arch), `3` (Civil), `9` (Inspector) | `Download Form`, `Resume Application`, `Permit`, `View Status`, `View Findings` |
| **Temp. Sidewalk Enclosure** | 3 | `3` (Civil), `9` (Inspector) | `View Status`, `View Findings`, `View Application`, `Proceed to Payment` |

- **Status Legend:** `Subject for Resubmission`, `Approved`, `Disapproved`, `N/A — Not Applicable`, `Due or Overdue for evaluators`, `Client is Inactive`.
- **Evaluator Badges:** `1` Geodetic/Line & Grade, `2` Architect, `3` Civil/Structural, `4` Sanitary, `5` Electrical, `6` Electronics & Communications, `7` Mechanical, `8` Fire Marshal, `9` Inspector, `11` Master Plumber.
- **`View Application Status` Modal:** 7-step progress bar (`Application Assignment` → `Inspection` → `Engineering & Architect Evaluations` → `Receiving` → `Assessment` → `Fire Marshall Approval` → `Permit Issuance`), per-evaluator status cards, elapsed timeline, and paginated `Action` / `Date/Time of Action Taken` / `Remarks` log.

## 3. Forms, Upload Limits & Key Mechanics
- **Building `Apply Now` (Project Registration):** `/application/unified/building/single/projectregistration/`
  - Uses `Project Name/Type *` (`Project Title*` appears in Step 2), OpenStreetMap `Pin Location`, **10 `Proof of Ownership *` options** (includes **`Claim of Ownership`**), Designing Engineer/Architect fields, `Proof of Ownership Validation`, and **7 PDF upload cards (`max 20 MB`)**: `PRC ID and PTR (recent) with 3 signature specimen`, `Site Development Plans`, `Floor Plans`, `4-Elevations`, `2-Sections`, `Perspective`, `Sketch Plan`.
- **Building 4-Tab Stepper (`Resume Application`):**
  1. `Project Registration` (`/checklist/preevaluation/`)
  2. `Application for Building Permit` (`/checklist/buildingpermit/`) — `Project Title*`, `TIN*`, `Scope of Work*`, `Full Time Inspector and Supervisor of Construction Works`, `BUILDING OWNER` (+ `If BUILDING OWNER is also the LOT OWNER` toggle), `WITH CONSENT: LOT OWNER` + CTCs.
  3. `Application for Other Permits` (`/checklist/otherpermits/`) — dynamically shows assigned specialty forms (**all 6** observed on `26-000059-SOBPS`: `Plumbing`, `Mechanical`, `Sanitary`, `Electrical`, `Civil/Structural`, `Architectural`).
  4. `Uploads` (`/checklist/otheruploads/`) — `A1. Clearances/Certificates`, `A2. Legal Documents`, `B. Technical Documents` (`max 20 MB` PDF; Architectural Plans requires **`OCR pdf`** with `Download Template`).
     - **OCR Architectural Plan Self-Signing Layout (4-page template spec, sanitized):** Page 1 carries **9 stacked right-margin self-signing signature boxes** aligned with OBPS review disciplines: `LAND USE & ZONING`, `LINE & GRADE`, `ARCHITECTURAL`, `STRUCTURAL`, `ELECTRICAL`, `MECHANICAL`, `SANITARY`, `PLUMBING`, and `ELECTRONICS`. *(Demo/template PDF kept out of GitHub vault; blur third-party sample names/IDs during video recording.)*
- **Occupancy (`Apply Now` Gate):** Opens `Search your Building Permit No.` modal (`No data available` for demo Owner without an eligible permit). Existing record (`26-00039-SOBPS`) exposes **9 checklist tabs** (6 specialty permits, `Certificate of Completion`, locked `Certificate of Occupancy`, and `Uploading of Documentary Requirements` at **`max 15 MB`** PDF).
- **Standalone (`Demolition`, `Excavation`, `Fencing`, `Temp. Sidewalk`):** All 4 expose **2 tabs** (Permit Form + `Uploads` gated until form is saved; **`max 20 MB`** PDF; **`Project Title*`** present on all 4):
  - Demolition: **7** upload items.
  - Excavation & Embankment: **17** upload items (incl. `Barangay Resolution Interposing No Objection`, `ECC > 1 ha`, `Zoning Clearance`).
  - Fencing: **12** upload items (incl. `10) Certified true copy of TCT` & `11) Tax Declaration`).
  - Temp. Sidewalk Enclosure & Occupancy: **7** upload items.
- **`My Profile` (`/myprofile`):** `PERSONAL INFORMATION`, `ADDRESS INFORMATION`, `ACCOUNT INFORMATION` (`Change Password`).

## 4. Purchase Order Revision Cross-Check (Live Staging vs. `SRC-GDOC-002`)
| PO Revision Item | Live Staging Status |
| --- | --- |
| `PRC ID and PTR (recent) with 3 signature specimen` | **Present** on Building Project Reg & Uploads (Standalone still says `Xerox copy of PTR & PRC ID`) |
| `Zoning Compliance Certificate` (Occupancy) | **Present** (`max 15 MB` PDF) |
| `TCT` & `Tax Declaration` (Fencing) | **Present** (`max 20 MB` PDF) |
| `Other Permits` adding `Civil/Structural` & `Architectural` | **Present** (all 6 observed dynamically) |
| `Claim of Ownership` / `Project Title*` | `Claim of Ownership` **Present** (`Evidence of Possession` absent); `Project Title*` present on Building Step 2 + all 4 Standalone forms |
| `Data Privacy Consent` (`Affidavit of Data Privacy Download Form`) | **Partial** — card appears on `26-000073-SOBPS` without download link; `26-000059-SOBPS` shows `Affidavit of Undertaking for Falsification` instead |
| `UNDERTAKING TO THE BFP` upload | **NOT FOUND** on inspected Building/Occupancy/Standalone upload tabs |
| `Civil/Structural Permit Forms` removed from Excavation | **NOT REMOVED** — still appears as item 2 on `26-00000000000000019-SOBPS` |
| `"licensed professional/s"` wording update | **NOT UPDATED** — still displays `"Architect/Civil Engineer"` / `"Architect or Civil Engineer"` |

## 5. Minor UI Typos Observed
- `"Permament"` (Building Project Registration), `"Tax Decleration"` (Occupancy uploads), `"Enclosue"` (Temp. Sidewalk tabs/breadcrumb), `"Occupany"` (Excavation form), `"Perspctive"` (Building User Guide).
