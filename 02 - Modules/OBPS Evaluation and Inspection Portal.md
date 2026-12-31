---
id: OBPS-MOD-004
title: OBPS Evaluation and Inspection Portal
type: module
system: Surigao OBPS
module: Evaluation and Inspection Portal
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - module
  - evaluation
  - inspection
sources:
  - SRC-WEB-001
  - SRC-GDOC-001
related:
  - "[[OBPS Pre-Evaluation and Zoning Portal]]"
  - "[[OBPS Receiving Assessment Fire and Issuance Portal]]"
  - "[[OBPS Admin and Super Admin Portal]]"
  - "[[OBPS Business Rules Reference]]"
  - "[[OBPS End-to-End Building Permit Test Log]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Evaluation and Inspection Portal

Live-verified end-to-end on **`26-000075-SOBPS`** (`2026-12-31`).

## 1. Access & Queue Architecture
- **Roles:** `Inspector`, `Geodetic / Line & Grade`, `Architect`, `Civil / Structural`, `Sanitary`, `Electrical`, `Electronics & Communications`, `Mechanical`, `Master Plumber`, and `Fire Evaluator` (all land on `/admin/evaluation/`).
- **Row Menu (`⋮`):** `View Application`, `View Findings`, `View Signatory Status`.
- **Admin Row Menu Additions (`/admin/evaluation/`):** `Download Application Trail`, **`Change Evaluator`**, **`View Assignees`**, **`Add Evaluator`**, **`Re-evaluate`**.
- **View Application Tabs (`/admin/evaluation/application`):** `Project Registration`, `Application for Building Permit`, `Application for Clearance and Other Permits`, `Uploads` + **`Proceed to Evaluation`** button.

## 2. Live-Verified Gate Sequence
1. **Inspector Gate (Stronger Than `OBPS-BR-002`):** Immediately after Owner Step 4 submission, **only `Admin` and `Inspector`** see the application (`all 12 other downstream roles do not see it yet`).
2. **Site Inspection (`/admin/evaluation/checklistrecommendation`):**
   - Requires **`Date of Inspection*`** (HTML `date` input).
   - Supports `Deficiency Items`, `Add remark`, `Add Upload Request`, and 4 optional attachment uploads (`max 15 MB`).
   - Clicking **`Inspection Completed`** → `Proceed` calls `POST /api/checklist/approve` (`type: "inspector"`, `status: "Approved"`, `application_type: "building_inspector"`).
   - **Immediately unlocks** all auto-assigned technical evaluators **plus `Fire Evaluator`**!
3. **Auto-Assignment Multi-Account Rule (Admin Function #5 Live-Verified):**
   - Roles with **exactly 1** account auto-assign on Step 4 submit (`Inspector`, `Geodetic`, `Sanitary`, `Electrical`, `Mechanical`, `Fire`).
   - Roles with **2 or more** accounts (`Architect`, `Civil / Structural`, `Master Plumber` on staging) **stay unassigned** until `Admin` runs **`Add Evaluator`** (`POST /api/admin/reassign/application`).
   - *Important staging discovery:* `Receiver` unlocked after the 5 auto-assigned technical roles approved, **but `Assessor` did NOT unlock until `Admin` assigned `Architect`, `Civil/Structural`, and `Master Plumber` and all 3 approved!**

## 3. Technical Evaluator Two-Step Flow
- **`Geodetic / Line & Grade`:** Direct **`Approved`** / **`Subject for Resubmission`** / **`Disapproved`** on `/admin/evaluation/checklistrecommendation` (`POST /api/checklist/approve`, `type: "geodetic"`).
- **All Other 6 Active Trades (`Sanitary`, `Electrical`, `Mechanical`, `Architect`, `Civil/Structural`, `Master Plumber`):**
  1. **Checklist Tab:** Review trade-specific checklist items (e.g., `Architect`: `74` checks, `Mechanical`: `11`, `Civil`: `8`, `Sanitary`: `7`, `Electrical`: `7`, `Master Plumber`: `6`) → click **`Save`** (`POST /api/checklist/approve`, `status: "Submitted"`).
  2. **Assessment (`/admin/evaluation/assessment`):** Shared assessment record (`I - BUILDING`, `II - ELECTRICAL`, `III - MECHANICAL`, `IV - SANITARY/PLUMBING`, `V - ELECTRONICS`, `VII - ACCESSORY FEES`). **`Type of Construction *`** is server-required (`HTTP 422` if blank). Click **`Submit`** → `Proceed` (`POST /api/evaluation/{plumbing|electrical|mechanical|architect|structural|master/plumber}/eval`).
  3. **Approval:** Returns to `/admin/evaluation/checklistrecommendation` showing `View Assessment` + **`Approved`** / `Subject for Resubmission` / `Disapproved` → click **`Approved`** (`POST /api/checklist/approve`, `status: "Approved"`).

> [!note] Trade Scope & Fire Marshal
> - `Electronics & Communications` appeared as **`N/A`** on this residential test (`Group A-1`).
> - **`Fire Marshal` (`OBPS-BR-003` Live-Verified):** Appears right after `Inspector`, shows *"Please wait for Assessor to approve the application."* initially, unlocks **`Preview OP`** & **`Preview Endorsement Letter to BFP`** once OP is signed, allows saving `FSEC NO: *` (`status: "Submitted"`), and keeps **`Approved` / `Disapproved` disabled until the Official Receipt (`OR`) is recorded!**

## 4. Minor Copy-Paste Observation
- `Sanitary` checklist section `b` prints *"The Electrical Section/Unit evaluates..."* *(excluded from videos per `DEC-05`)*.
- `Assessment` accordions jump from `V - ELECTRONICS ASSESSMENT` to `VII - ACCESSORY FEES` (no `VI` header at top level; `VI - Accessories of the Building/Structure Fees` is nested inside `I - BUILDING ASSESSMENT`).
