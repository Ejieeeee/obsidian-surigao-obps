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
- **Admin Portal Audited:** All **18 Superadmin routes** mapped in [[OBPS Admin and Super Admin Portal]] & [[Observed Routes and UI Architecture]] (`40` total rows in `Manage Accounts`; `.p12`/logo upload **max 2 MB** via `Add Esignature`; no `Active`/`Verified` UI or `Resend Email` button).
- **Rules & Scope:** All **16 atomic business rules** (`OBPS-BR-001`..`016`) documented in [[OBPS Business Rules Reference]].
- **Staging Anomalies Found:** `GET /api/sig/get → HTTP 422` on `/admin/assessment/`; SMS report mismatch (`50,000` total, `0` sent, `49,776` remaining); header typos on `Manage Applications` & `Manage Roles`.
- **Current Phase:** Ready for **`Juan Dela Cruz` (`Owner`)** login (`DEC-04`) to test and inspect all permit application types (`Building`, `Occupancy`, `Standalone`). The 3 empty roles (`Officer In Charge`, `Chief, Inspection and Enforcement Division`, `Chief, Processing and Evaluation Division`) are kept unassigned on purpose (`DEC-03`) to demonstrate readiness for assignment.
