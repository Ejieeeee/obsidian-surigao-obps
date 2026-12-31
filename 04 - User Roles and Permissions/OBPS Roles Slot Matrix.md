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

Sanitized overview of **21 tracked OBPS roles** (16 originally requested + **5 additional roles confirmed from the official Process Flow diagrams** in [[SRC-GDOC-001 OBPS Process Flow and Unfinished Manual]]). **Do not store emails or passwords here** — enter staging credentials only in the local-only `Local Accounts Vault\Surigao OBPS Staging Accounts.md`.

## Core, Applicant & Original 16 Role Slots

| # | Role Slot | Group | Credential Status | Verified Scope (From Process Flows & Manual) |
| --- | --- | --- | --- | --- |
| 1 | `Admin` | Core / Admin | Pending credentials | 9 admin functions: Schedules, Holidays, Processing Days, Accounts, Assign Evaluators, Requests, Files for Signatory, Fees, Concern Logs + Revert Approval |
| 2 | `Owner` | Applicant Portal | Pending legit email / login | Building Owner; pre-registration (no ID upload on `/register`), track status, proceed application, download permit |
| 3 | `Representative` | Applicant Portal | Pending legit email / PRC PDF | Authorized Representative (`Architect` / `Civil Engineer`); requires PRC/PTR/TIN + PDF specimen upload on `/register` |
| 4 | `Evaluator — Geodetic` | Technical Evaluator (`#1`) | Pending credentials | Geodetic / Line & Grade review |
| 5 | `Evaluator — Architect` | Technical Evaluator (`#2`) | Pending credentials | Architectural plan review |
| 6 | `Evaluator — Civil / Structural` | Technical Evaluator (`#3`) | Pending credentials | Civil / Structural plan review |
| 7 | `Evaluator — Sanitary` | Technical Evaluator (`#4`) | Pending credentials | Sanitary plan review |
| 8 | `Evaluator — Electrical` | Technical Evaluator (`#5`) | Pending credentials | Electrical plan review |
| 9 | `Evaluator — Electronics & Communications` | Technical Evaluator (`#6`) | Pending credentials | Electronics & Communications plan review |
| 10 | `Evaluator — Mechanical` | Technical Evaluator (`#7`) | Pending credentials | Mechanical plan review |
| 11 | `Evaluator — Fire` (`Fire Marshal — FSEC`) | Technical Evaluator (`#8`) | Pending credentials | **Confirmed required** on **Building & Occupancy** permits (Step 19 FSEC); **omitted** on Standalone permits |
| 12 | `Inspector` | Inspection (`#9`) | Pending credentials | Step 9 Site Inspection date & inspection report |
| 13 | `Master Plumber` | Technical Evaluator | Pending credentials | Listed in Step 10 Technical Evaluators swimlane across Building/Occupancy/Standalone flows |
| 14 | `Receiver` | Processing | Pending credentials | Step 11 Schedule Visit, Step 13 Compare Hard Copy vs Upload, Step 14 Approve & Sign Claim Stub |
| 15 | `Assessor` (`OCBO Assessor`) | Processing & Fees | Pending credentials | Step 15 Create Assessment / Generate Order of Payment |
| 16 | `Building Official` | Approval | Pending credentials | Step 16 Digitally Sign Order of Payment, Step 18 Record Official Receipt, Step 19 Permit Issuance |

## 5 Additional Flowchart-Confirmed Roles

| # | Role Slot | Source | Verified Scope |
| --- | --- | --- | --- |
| 17 | `OCBO Pre-Evaluator` | Building/Occupancy/Standalone Flows | Step 3 Review / Generate Building Checklist; Step 5 Approve Project Registration |
| 18 | `Zoning Evaluator` | Evaluator Legend (`#10`) & Flows | Step 4 Zoning Review / Generate Zoning Checklist |
| 19 | `City Assessor` | Building/Occupancy/Standalone Flows | Step 20 View Approved Permit & Other Documents (filing) |
| 20 | `Chief PED` | Admin Management Flow (Step 7) | Signatory files managed by Admin |
| 21 | `Chief PID` | Admin Management Flow (Step 7) | Signatory files managed by Admin |

> [!important] Account Creation Rule (`user-confirmed` & `source-confirmed`)
> Self-registration requires a **legitimate verifiable email** — accounts **cannot log in** until email confirmation is completed. Internal staff roles are created and managed by **`Admin`** (`Manage Accounts`).
