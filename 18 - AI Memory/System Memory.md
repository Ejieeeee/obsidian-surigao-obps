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
- **Target Roles:** **22 tracked roles** documented in [[OBPS Roles Slot Matrix]] (`Super Admin` + 16 requested + 5 flowchart-confirmed: `OCBO Pre-Evaluator`, `Zoning Evaluator`, `City Assessor`, `Chief PED`, `Chief PID`). `Super Admin` and `Admin` credentials are stored strictly inside `Local Accounts Vault`.
- **Rules & Scope:** All **16 atomic business rules** (`OBPS-BR-001`..`016`) documented in [[OBPS Business Rules Reference]], covering Inspector prerequisite gate, post-payment Fire Marshal (`FSEC`), Master Plumber in Building & Occupancy, 4 Standalone types, Owner contact masking, Receiver queue scoping, and City Assessor read-only access.
- **Process Flows & PO Extracted:** Both Google Docs (`SRC-GDOC-001` & `SRC-GDOC-002`) fully ingested.
- **Current Phase:** Ready for authenticated **`Super Admin` / `Admin`** portal inspection in browser to audit `Manage Accounts` and all Admin modules.
