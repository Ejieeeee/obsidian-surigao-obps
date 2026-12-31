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
- **Current Phase:** **Track 1 (`Building Application`) COMPLETED END-TO-END (`DEC-06`)!**
  - **`26-000074-SOBPS`:** Negative path (`Pre-Evaluator → Disapproved`, `OBPS-BR-009`).
  - **`26-000075-SOBPS` → Building Permit `26-07-00000049-BA`:** Issued through ALL 18 staging roles (`OP 26-00000137`, `₱ 1,720.00`, `OR-2026-000075`, `FSEC-2026-00075`), confirmed selectable in **`Occupancy > Apply Now`** ([[OBPS End-to-End Building Permit Test Log]]).
  - **Key Operational Rules Verified Live:** Roles with 2+ accounts require `Admin → Add Evaluator`; `Admin → Manage Schedule` must have active slots for `Owner → Schedule a Visit`; `Owner → Proceed to Payment` unlocks manual OR entry on `Building Official`.
  - **Next:** Track 2 (**Occupancy Application** linked to `26-07-00000049-BA`) → Track 3 (**4 Standalone Permits**) → zero-bloat video storyboard. Pending developer fixes (`DEC-05`) left untouched & excluded from videos.
