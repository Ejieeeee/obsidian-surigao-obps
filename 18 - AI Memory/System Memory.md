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
- **Current Phase:** Admin/Superadmin portal audit complete. Ready to proceed with either (a) creating test accounts for missing roles / testing `Admin` vs `Superadmin`, or (b) running an end-to-end permit application walkthrough using verifiable emails / existing accounts.
