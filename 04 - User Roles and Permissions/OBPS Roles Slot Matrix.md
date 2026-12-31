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

Sanitized matrix of **all 22 exact system roles** confirmed live inside `/admin/manageroles/` & `Manage Accounts` (**20 staff/evaluator roles** + **`Superadmin`** + self-registered **`Applicant`**). Verified read-only on **2026-12-31** (`40` rows in `Manage Accounts`, plus hidden `Superadmin` login). **Zero names, emails, or passwords stored here** — use local-only `Local Accounts Vault\Surigao OBPS Staging Accounts.md`.

| # | Exact Verbatim Role Title | Staging Accounts | Signatory Info Set? | Credential / Test Status |
| --- | --- | ---: | :---: | --- |
| 0 | `Superadmin` *(not listed in 40-row table)* | 1 | — | **Stored in Local Accounts Vault** (verified login) |
| 1 | `Admin` | 1 | No (0/1) | **Stored in Local Accounts Vault** |
| 2 | `Applicant` *(self-registered; not in Add Account dropdown)* | 19 | No (0/19) | Demo **`Owner`** account (`Juan Dela Cruz`) stored in `Local Accounts Vault` — authorized for all application types (`DEC-04`) |
| 3 | `Pre-Evaluator` | 1 | Yes (1/1) | **Stored in Local Accounts Vault** |
| 4 | `Inspector` (`#9`) | 1 | Yes (1/1) | **Stored in Local Accounts Vault** (prerequisite lock `OBPS-BR-002`) |
| 5 | `Assessor` (`OCBO Assessor`) | 1 | Yes (1/1) | **Stored in Local Accounts Vault** |
| 6 | `Geodetic Engr. Evaluator` (`#1`) | 1 | Yes (1/1) | **Stored in Local Accounts Vault** |
| 7 | `Architect Evaluator` (`#2`) | 2 | Yes (2/2) | **Stored in Local Accounts Vault** |
| 8 | `Civil / Structural Engr. Evaluator` (`#3`) | 2 | Yes (2/2) | **Stored in Local Accounts Vault** |
| 9 | `Sanitary Engr. Evaluator` (`#4`) | 1 | Yes (1/1) | **Stored in Local Accounts Vault** |
| 10 | `Electrical Engr. Evaluator` (`#5`) | 1 | Yes (1/1) | **Stored in Local Accounts Vault** |
| 11 | `Electronics Engr. Evaluator` (`#6`) | 1 | Yes (1/1) | **Stored in Local Accounts Vault** |
| 12 | `Mechanical Engr. Evaluator` (`#7`) | 1 | Yes (1/1) | **Stored in Local Accounts Vault** |
| 13 | `Building Official` | 1 | Yes (1/1) | **Stored in Local Accounts Vault** (incl. P12 signing password) |
| 14 | `Fire Evaluator` (`#8` `Fire Marshal — FSEC`) | 1 | Yes (1/1) | **Stored in Local Accounts Vault** (post-payment gate `OBPS-BR-003`) |
| 15 | `Receiver` | 1 | Yes (1/1) | **Stored in Local Accounts Vault** (`For Receiving` queue only) |
| 16 | `Zoning Evaluator` (`#10`) | 2 | Yes (2/2) | **Stored in Local Accounts Vault** |
| 17 | `Officer In Charge` | **0** | — | **Ready for assigning** (do not create per `DEC-03`) |
| 18 | `Chief, Inspection and Enforcement Division` *(`Chief PID`)* | **0** | — | **Ready for assigning** (do not create per `DEC-03`) |
| 19 | `Chief, Processing and Evaluation Division` *(`Chief PED`)* | **0** | — | **Ready for assigning** (do not create per `DEC-03`) |
| 20 | `Master Plumber` | 2 | Yes (2/2) | **Stored in Local Accounts Vault** (`OBPS-BR-004`) |
| 21 | `City Assessors Officer` | 1 | No (0/1) | Existing account in staging (read-only approved permits) |

> [!important] Live Coverage Summary
> - **17 of 20** assignable staff/evaluator roles already have **at least 1 existing account** in staging (`21` staff rows + `19` Applicant rows = **`40` total rows** in `Manage Accounts`).
> - **3 assignable roles have `0` accounts:** `Officer In Charge`, `Chief, Inspection and Enforcement Division`, and `Chief, Processing and Evaluation Division`.
> - **Note on Digital Signatures:** `.p12` certificates & signature logos (**max 2 MB each**) are uploaded separately via row **`Add Esignature`**, not during `Add Account`.
