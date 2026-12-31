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
- **Target Roles:** **21 tracked roles** documented in [[OBPS Roles Slot Matrix]] (16 originally requested + 5 flowchart-confirmed: `OCBO Pre-Evaluator`, `Zoning Evaluator`, `City Assessor`, `Chief PED`, `Chief PID`). `Fire Marshal (FSEC)` applies to **Building & Occupancy** permits and is omitted on **Standalone**.
- **Process Flows Extracted:** All **6 official swimlane flows** (`Registration`, `Application Status Checking`, `Building`, `Occupancy`, `Standalone`, `Admin Management`) + unfinished manual screens (`Overview`, `Login`, `Project Registration`, `Proceed Application`) documented in [[OBPS Process Flows Reference]] & [[SRC-GDOC-001 OBPS Process Flow and Unfinished Manual]].
- **Registration Email Rule:** Applicant self-registration **requires a legitimate verifiable email** (`user-confirmed` & `source-confirmed`) — accounts cannot log in until confirmed; `Admin` can resend confirmation emails and manage internal accounts.
- **Vault Split:**
  - `C:\Obsidian Vault\Surigao OBPS` — Sanitized, Git-ready Markdown knowledge base (mirrors `Surigao HRIS` `git-obsi-sync` targeting `Ejieeeee/obsidian-surigao-obps`, `.obsidian/` gitignored so no tokens push).
  - `C:\Obsidian Vault\Local Accounts Vault` — Local-only credentials vault (no Git, never pushed).
- **Storage Constraint:** `C:` drive has ~23 GB free; reuse `C:\AI Video` toolchain (`0 GB` extra install) and purge raw captures after each rendered part.
- **Current Phase:** Public discovery + Google Doc process flows complete. Waiting on **`Admin` credentials** or **legitimate verifiable applicant email(s)** before running live authenticated end-to-end testing.
