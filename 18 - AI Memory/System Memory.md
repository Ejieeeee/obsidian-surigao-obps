---
id: OBPS-MEM-001
title: System Memory
type: ai-memory
system: Surigao OBPS
status: active
verification: user-confirmed
confidence: high
tags:
  - surigao-obps
  - ai-memory
created: 2026-12-31
updated: 2026-12-31
---

# System Memory — Surigao OBPS

- **System:** Surigao City **Online Building Permit System (`OBPS`)**
- **Authorized Staging URL:** https://sobpsstaging.poolreno.com/
- **Target Roles:** **22 exact system roles** verified live in [[OBPS Roles Slot Matrix]] (`Superadmin` + `Applicant` [19] + 20 assignable staff roles where **17/20** already have accounts and **3 have `0` accounts**: `Officer In Charge`, `Chief, Inspection and Enforcement Division`, `Chief, Processing and Evaluation Division`).
- **Admin & Owner Portals Audited:** All **18 Superadmin routes** ([[OBPS Admin and Super Admin Portal]]) and all **6 Owner permit types** (`51` demo rows on `Juan Dela Cruz`: Building `23`, Occupancy `10`, Demolition `6`, Excavation `4`, Fencing `5`, Temp. Sidewalk `3` — [[OBPS Applicant and Owner Portal]]) audited read-only with **zero HTTP/console errors on Owner portal**.
- **PO Discrepancies Found Live (`OBPS-GAP-011`):** `UNDERTAKING TO THE BFP` upload missing; `Civil/Structural Permit Forms` still present on Excavation; `"licensed professional/s"` wording not updated; `Data Privacy Consent` lacks download link.
- **Current Phase:** **Live E2E Testing COMPLETED (`Tracks 1–3`) — Ready for Modular Video Production (`OBPS-PLAN-002`)!**
  - **Track 1 (`Building Application`):** `26-000074-SOBPS` (`Disapproved`, `OBPS-BR-009`) + **`26-000075-SOBPS` → Building Permit `26-07-00000049-BA`** (100% issued across all 18 staging roles; linked in `Occupancy > Apply Now` — [[OBPS End-to-End Building Permit Test Log]]).
  - **Track 2 (`Occupancy Application`):** Both **`26-00051-SOBPS`** (`id: 52`) and **`26-00052-SOBPS`** (`id: 53`) — sharing `cert_completion.id=32` / `cert_occupancy.id=34` (`building_id: 69`) — passed 13/13 PDFs + `Geodetic`/`Architect`/`Civil` + Visit booking (`SPA` click avoids reload `404` Vuex bug!) + **`Receiver Approved` (`Claim Stub` live)**, and **both reproduce the exact same `Assessor HTTP 500`** even with `Actual Area* = "120"` (`POST /api/assessment/create` `:281` → partial item `143`/`144` → `GET /api/assessment/op/item/{id}` `:2880` — `OBPS-GAP-013`). Full DB cleanup inventory saved in [[OBPS Staging Test Data Cleanup Checklist]].
  - **Track 3 (`4 Standalone Permits`):** **4/4 ISSUED (`Permit` live on Owner rows!)** — `Demolition` (`...0028`), `Excavation` (`...00020`), `Fencing` (`...021`), `Temp. Sidewalk` (`...11`). Confirmed live: **NO Pre-Eval/Zoning** and **NO `Fire Marshal` (`OBPS-GAP-004`)**!
  - **Key Operational Rules Verified Live:** Roles with 2+ accounts require `Admin → Add Evaluator`; `Admin → Manage Schedule` must have active slots whose `time_from` is still in the future; `Owner → Proceed to Payment` requires both radio + checkbox to unlock manual OR entry on `Building Official`.
  - **Next:** Record modular 4-part video series using [[OBPS Instructional Video Master Plan]] (Part 1 Building Step 4 uses owner's official 4-page OCR Architectural Plan template with 9 right-margin signature boxes; blur sample names/IDs; wait for devs to fix `OBPS-GAP-013` before Part 2 Schedule–Issuance).
