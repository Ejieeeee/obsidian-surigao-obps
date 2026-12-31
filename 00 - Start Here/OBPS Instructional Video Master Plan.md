---
id: OBPS-PLAN-002
title: OBPS Instructional Video Master Plan
type: plan
system: Surigao OBPS
status: ready-for-production
verification: user-confirmed
confidence: high
tags:
  - surigao-obps
  - plan
  - instructional-video
  - zero-bloat
sources:
  - SRC-WEB-001
  - SRC-GDOC-001
  - SRC-GDOC-002
related:
  - "[[Home]]"
  - "[[OBPS Project Plan]]"
  - "[[OBPS End-to-End Building Permit Test Log]]"
  - "[[OBPS End-to-End Occupancy and Standalone Test Log]]"
  - "[[OBPS Owner Decisions Log]]"
  - "[[OBPS Roles Slot Matrix]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Instructional Video Master Plan (Zero-Bloat Modular Series)

Production-ready storyboard blueprint built strictly from **live-verified staging workflows** (`2026-12-31`).

## 1. Zero-Bloat Production Architecture
- **Reuse existing `C:\AI Video` toolchain** (`Playwright`, TTS voiceover, `FFmpeg` 1080p @ 30 fps) — **`0 GB` duplicate installs**.
- **Delete raw screen recordings immediately** after exporting each finished `.mp4`; keep only final renders + scripts/narration manifests inside `C:\AI Video`.
- **Same pacing & quality standards established in Surigao HRIS:**
  - Smooth cursor movement with ~1 s pause before click and 3–5 s hold after page load.
  - Zero dead air; match every voiceover sentence precisely to its on-screen action.
  - Clear **Role Change Title Cards** between every account switch (*use "Steps", no parenthetical clutter*).
  - Pronounce **`Surigao`** straightly; **never** narrate blur actions (just silently blur PII).
  - End each scene cleanly with a 3-second hold before title cards.

## 2. PII Blur Targets & `DEC-05` Staging Exclusions
- **Silently blur in every recording:** emails, mobile numbers (unless demonstrating `OBPS-BR-006` masking), TIN/PRC/PTR/CTC numbers, home addresses, P12 passwords, and third-party sample names on uploaded plans.
- **Exclude from videos (`DEC-05` — developers fixing):**
  - `GET /api/sig/get` `HTTP 422` console noise
  - SMS counter mismatch (`50,000` / `0` / `49,776`)
  - Missing `UNDERTAKING TO THE BFP` & `Data Privacy Consent` download link
  - Unmarked required fields (`Electrical` date, `Architectural` site occupancy %, `Occupancy` contractor fields)
  - Occupancy `Schedule a Visit` `404`, duplicate `26-00051`/`26-00052`, and `/occupancy/bulk/` redirect *(wait until devs patch before recording Part 2's Schedule/Issuance segment)*
  - Owner payment summary `TOTAL ₱ 0.00` display bug & minor UI typos (`Permament`, `Reveiw`, `Tax Decleration`, `ACOMPLISHED`)

## 3. Modular 4-Part Video Series

### Part 1 — Public Portal & Building Permit Lifecycle (~10–12 min)
1. **Step 1 — Public Portal & Account Registration:** Landing (`/`), `/applicationstatus` public lookup, `/register` (`Building Owner` vs. `Representative` PRC/PTR PDF max 10 MB), email confirmation requirement (`DEC-02`).
2. **Step 2 — Project Registration (`Owner`):** `/application/unified/building/single/` → `Apply Now`, `Sole Proprietorship` conditional Owner ID specimen PDF, map pin, 9 PDF uploads (`max 20 MB`).
3. **Step 3 — Zoning & Pre-Evaluation (`Zoning` → `Pre-Evaluator`):** Pre-Eval `Checklist` tab → Zoning `Recommendation` tab (Zoning Ordinance No. 389, Series of 2016) → Pre-Eval `Approved` (`sms_sent: true`, unlocking `Proceed Application`). Highlight `OBPS-BR-006` contact masking briefly without mentioning "blur".
4. **Step 4 — Unified & Ancillary Forms + OCR Plan Upload (`Owner`):** Step 2 (`Building Permit`), Step 3 (`Other Permits` — 6 specialty accordions), Step 4 (`Uploads` — **23 PDFs**; use the user's official **`SAMPLE - SELF-SIGNING MODULE TEST`** OCR Architectural Plan template showing the 9 right-margin signature boxes!).
5. **Step 5 — Site Inspection & 8-Discipline Evaluation (`Admin` → `Inspector` → Evaluators):** `Inspector` gate → `Date of Inspection*` → `Inspection Completed` → `Admin → Add Evaluator` (for multi-account roles `Architect`, `Civil/Structural`, `Master Plumber`) → 8 trade checklists + shared `Assessment` (`Type of Construction*`) → `Approved`.
6. **Step 6 — Receiving, Visit Booking & Hard Copy (`Receiver` ↔ `Owner`):** `Proceed to Schedule a Visit` → Owner clicks blue **`N Slots`** bar → books slot → `Receiver` `Approved` (unlocks `Claim Stub`).
7. **Step 7 — Assessment, Payment Mode & OR (`Assessor` → `Official` → `Owner`):** `TRANSACTION COMPUTATION` (`₱ 1,720.00` example) → `Building Official` `Sign OP` (`.p12`) → `Owner` `Face to Face Payment` radio + checkbox → `Official` enters `OR NUMBER`.
8. **Step 8 — Fire Marshal FSEC & Permit Issuance (`Fire` → `Official` → `Owner`):** `FSEC NO.` approval post-OR (`OBPS-BR-003`) → `Sign Permit` (`.p12`) → green `Issuance` → `Owner` downloads **`Permit`** & previews it in `Occupancy > Apply Now`.

### Part 2 — Occupancy Permit Lifecycle (~7–8 min) *(record Schedule–Issuance after devs fix `OBPS-GAP-013`)*
- Link to newly issued Building Permit No. → 9-tab Occupancy checklist (`Certificate of Completion` + `Certificate of Occupancy`) → 13 PDFs (`max 15 MB`, incl. `Zoning Compliance Certificate`) → `Admin → Add Evaluator` → `Geodetic`/`Architect`/`Civil` actual measurements → `Receiver` / `Visit` → `Assessor` → `OP` / `OR` → `Fire FSEC` → `Issuance`.

### Part 3 — Standalone / Ancillary Permits (~8 min)
- Cover all 4 in one clean comparative walkthrough highlighting **NO Pre-Eval/Zoning** and **NO Fire Marshal (`FSEC`)**:
  - **Demolition** (`7` uploads · `Inspector`, `Civil`)
  - **Excavation & Embankment** (`17` uploads · `Inspector`, `Geodetic`, `Civil`)
  - **Fencing** (`12` uploads · `Inspector`, `Geodetic`, `Architect`, `Civil`)
  - **Temporary Sidewalk Enclosure & Occupancy** (`7` uploads · `Inspector`, `Civil`)
- Shared downstream flow: `Admin → Add Evaluator` → `Inspector` → trades → `Receiver` / `Visit` → `Assessor` (`₱ 1,000.00`) → `OP` / `OR` → `Official Sign Permit` → `Issuance` → `Permit` download.

### Part 4 — System Administration & Configurations (~6 min)
- `Manage Dashboard` KPIs & `Reports` (Monthly Approved Permits, Collections, SMS Report).
- `Manage Schedule` (`1 Day` vs `Multiple Days`, **`time_from` cutoff rule**), `Manage Holidays`, `Manage Applications` (processing days), `Manage Fees`, `Manage Zoning Classification`, `Manage File for Signatory`, `Manage Requests`, `Concern Logs`, `FAQ`, `Feedback Dashboard`.
- `Manage Accounts` (`Add Account`, `Add Esignature` `.p12` max 2 MB) & **`Manage Roles`** — explicitly showcase **`Officer In Charge`**, **`Chief, Inspection and Enforcement Division`**, and **`Chief, Processing and Evaluation Division`** as **pre-configured and ready for assigning** (`DEC-03`).

## 4. Reference Note on Building Step 4 OCR Plan Template
- The project owner provided a 4-page Building Application OCR Architectural Plan template (`SAMPLE - SELF-SIGNING MODULE TEST`) strictly for **Part 1 Step 4** demonstration (not copied into GitHub vault). Blur any sample-person names, PRC/PTR/TIN numbers, and third-party addresses during recording.
