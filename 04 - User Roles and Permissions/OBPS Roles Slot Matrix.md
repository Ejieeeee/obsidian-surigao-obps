---
id: OBPS-ROLE-000
title: OBPS Roles Slot Matrix
type: role
system: Surigao OBPS
status: documented
verification: user-confirmed
confidence: medium
tags:
  - surigao-obps
  - role
  - rbac
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Roles Slot Matrix

Sanitized overview of **22 tracked OBPS roles** (`Super Admin` + 16 originally requested + 5 flowchart-confirmed roles from [[SRC-GDOC-001 OBPS Process Flow and Unfinished Manual]] & [[SRC-GDOC-002 OBPS Purchase Order Checklist]]). **Do not store emails or passwords here** — enter staging credentials only in the local-only `Local Accounts Vault\Surigao OBPS Staging Accounts.md`.

## Core, Applicant & Original 16 Role Slots

| # | Role Slot | Group | Credential Status | Verified Scope (From Process Flows, PO & Manual) |
| --- | --- | --- | --- | --- |
| 0 | `Super Admin` | Core / System | **Stored in Local Accounts Vault** | Top-level staging admin account (exact menu differences vs. `Admin` to verify live) |
| 1 | `Admin` | Core / Admin | **Stored in Local Accounts Vault** | 9 admin functions: Schedules, Holidays, Processing Days, Accounts, Assign Evaluators, Requests, Files for Signatory, Fees, Concern Logs + Revert Approval + Trail Export |
| 2 | `Owner` | Applicant Portal | Pending legit email / login | Building Owner; pre-registration (no ID upload on `/register`), track status, proceed application, download permit |
| 3 | `Representative` | Applicant Portal | Pending legit email / PRC PDF | Authorized Representative (`Architect` / `Civil Engineer`); requires PRC/PTR/TIN + PDF specimen upload on `/register` |
| 4 | `Evaluator — Geodetic` | Technical Evaluator (`#1`) | Pending credentials | Geodetic / Line & Grade review (owner contact hidden) |
| 5 | `Evaluator — Architect` | Technical Evaluator (`#2`) | Pending credentials | Architectural plan review (owner contact hidden) |
| 6 | `Evaluator — Civil / Structural` | Technical Evaluator (`#3`) | Pending credentials | Civil / Structural plan review (owner contact hidden) |
| 7 | `Evaluator — Sanitary` | Technical Evaluator (`#4`) | Pending credentials | Sanitary plan review (owner contact hidden) |
| 8 | `Evaluator — Electrical` | Technical Evaluator (`#5`) | Pending credentials | Electrical plan review (owner contact hidden) |
| 9 | `Evaluator — Electronics & Communications` | Technical Evaluator (`#6`) | Pending credentials | Electronics & Communications plan review (owner contact hidden) |
| 10 | `Evaluator — Mechanical` | Technical Evaluator (`#7`) | Pending credentials | Mechanical plan review (owner contact hidden) |
| 11 | `Evaluator — Fire` (`Fire Marshal — FSEC`) | Technical Evaluator (`#8`) | Pending credentials | **Post-payment gate** (`OBPS-BR-003`): required on **Building & Occupancy** after OR availability; **omitted** on Standalone |
| 12 | `Inspector` | Inspection (`#9`) | Pending credentials | Step 9 Site Inspection; **`Findings`** button in Uploads; **prerequisite lock** — all evaluators restricted until Inspector approves (`OBPS-BR-002`) |
| 13 | `Master Plumber` | Technical Evaluator | Pending credentials | Technical evaluation for **both Building & Occupancy** applications (`OBPS-BR-004`) |
| 14 | `Receiver` | Processing | Pending credentials | Queue shows **only `For Receiving`** (`OBPS-BR-007`), owner contact hidden; Steps 11, 13, 14 |
| 15 | `Assessor` (`OCBO Assessor`) | Processing & Fees | Pending credentials | Step 15 Create Assessment / Order of Payment; enables all assessments for Standalone |
| 16 | `Building Official` | Approval | Pending credentials | Step 16 Digitally Sign Order of Payment, Step 18 Record Official Receipt, Step 19 Permit Issuance (A4 + Page 2 Signage) |

## 5 Additional Flowchart-Confirmed Roles

| # | Role Slot | Source | Verified Scope |
| --- | --- | --- | --- |
| 17 | `OCBO Pre-Evaluator` | Flows & PO | Step 3 Review / Generate Building Checklist (`UNDERTAKING TO THE BFP`), Step 5 Approve, explicit **`Disapprove`** button (`OBPS-BR-009`) |
| 18 | `Zoning Evaluator` | Evaluator Legend (`#10`) & Flows | Step 4 Zoning Review / Generate Zoning Checklist |
| 19 | `City Assessor` | Flows & PO | **Read-only** role: view uploaded files and approved permits only (`OBPS-BR-008`) |
| 20 | `Chief PED` | Admin Management Flow (Step 7) | Signatory files managed by Admin |
| 21 | `Chief PID` | Admin Management Flow (Step 7) | Signatory files managed by Admin |

> [!important] Account Creation Rule (`user-confirmed` & `source-confirmed`)
> Self-registration requires a **legitimate verifiable email** — accounts **cannot log in** until email confirmation is completed. Internal staff roles are created and managed by **`Admin`** (`Manage Accounts`).
