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
- **Current Phase:** Read-only discovery complete across Public, Superadmin, and Owner portals. Ready to either (a) verify/fix `OBPS-GAP-011` with developers, (b) run an end-to-end live permit submission test as `Juan Dela Cruz`, or (c) finalize the modular OBPS video plan.
