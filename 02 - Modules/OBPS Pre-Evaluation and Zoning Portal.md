---
id: OBPS-MOD-003
title: OBPS Pre-Evaluation and Zoning Portal
type: module
system: Surigao OBPS
module: Pre-Evaluation and Zoning Portal
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - module
  - pre-evaluation
  - zoning
sources:
  - SRC-WEB-001
  - SRC-GDOC-001
related:
  - "[[OBPS Applicant and Owner Portal]]"
  - "[[OBPS Admin and Super Admin Portal]]"
  - "[[OBPS Evaluation and Inspection Portal]]"
  - "[[OBPS Business Rules Reference]]"
  - "[[OBPS End-to-End Building Permit Test Log]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Pre-Evaluation and Zoning Portal

Live-verified during **Track 1 (`26-000074-SOBPS` Disapproved & `26-000075-SOBPS` Approved)** on `https://sobpsstaging.poolreno.com/` (`2026-12-31`).

## 1. Access & Navigation
- **Roles:** `OCBO Pre-Evaluator` and `Zoning Evaluator` (both share `/admin/preevaluation/`).
- **Sidebar:** Single entry `Project Registration` (`/admin/preevaluation/`).
- **Row Actions (`⋮`):** `View Application` → `/admin/preevaluation/application`.
- **Two-Tab Checklist Screen:** Clicking **`Pre-Evaluation`** opens `/admin/preevaluation/checklistrecommendation` with **`Checklist`** and **`Recommendation`** tabs.

## 2. Three-Step Project Registration Sequence (Live-Verified)
1. **`OCBO Pre-Evaluator` → `Checklist` Tab:**
   - Predefined questions: inside a subdivision, hospital/gas station/sewerage, along a national highway, land title owner deceased, **Number of floors/storeys** (`One`, `Two`, `Three or more`), **Scope of Work** (`New Construction`, etc.), **Use or Occupancy** (`Residential`, `Industrial`, `Agricultural`, `Commercial`, `Institutional`), and **Use or Character of Occupancy** (`Group A - Residential Dwelling`, etc.).
   - Click **`Submit`** → `POST /api/admin/create/checklist/other` (`HTTP 200`). *(UI quirk: selecting `Residential` may reset previously clicked top radio buttons; select `Scope` / `Occupancy` / `Character` first, then the 5 top radios.)*
2. **`Zoning Evaluator` → `Recommendation` Tab:**
   - Before Zoning recommends, `Pre-Evaluator`'s `Recommendation` tab shows *"NOTE: Please wait for the zoning's recommendation."* and keeps Zoning buttons disabled.
   - Select **`Zoning Classification (Division A-J) *`** (e.g., `A-1 Residential Dwellings (Low Density Residential (R-1))`), review **General Requirements per Zoning Ordinance No. 389, Series of 2016**, optionally attach `Certificate` / `Other Documents` (`max 15 MB`), and click **`Approved`** → `Proceed` (`POST /api/admin/create/recommendation` & `POST /api/admin/approve/application` `type: "zoning"`).
   - **Privacy Rule (`OBPS-BR-006`) Live-Verified:** `Owner's Mobile Number*` is visible to `OCBO Pre-Evaluator` on `/admin/preevaluation/application` and **completely removed from the DOM** for `Zoning Evaluator`.
3. **`OCBO Pre-Evaluator` → Main `View Application` Screen:**
   - On `/admin/preevaluation/application`, click **`Approved`** (`Confirm` sends SMS notification) → `POST /api/admin/approve/application` (`type: "pre"`, `status: "Approved"`, `sms_sent: true`).
   - Immediately unlocks **`Proceed Application`** on the Applicant's Building table row!

## 3. Alternate Outcome — Disapproved (`OBPS-BR-009` Live-Verified)
- Clicking **`Disapproved`** on `Pre-Evaluator` (`26-000074-SOBPS`) calls `POST /api/admin/approve/application` (`HTTP 200`), marks evaluator badges `1–11` as `N/A`, hides `Proceed Application`, and logs `DISAPPROVED` in the Action/Remarks trail.

## 4. Downloadable Outputs
- **`Download Checklist`** and **`Download Recommendation`** unlock on the `Recommendation` tab once both Checklist and Zoning Recommendation are saved.
- Applicant row exposes **`View Zoning Instruction`**, **`Building Checklist`**, and **`Recommendation`** afterward.

## 5. Observed Staging Notes
- `GET /api/sig/get` returns `HTTP 422` on `Pre-Evaluator` load *(excluded from videos per `DEC-05`)*.
- `Recommendation` tab shows `"Approved"`/`"Subject for Resubmission"`/`"Disapproved"` disabled for `Pre-Evaluator` because those controls belong to `Zoning Evaluator`.
