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

Sanitized overview of the **16 target roles** requested for OBPS staging testing. **Do not store emails or passwords here** — enter staging credentials only in the local-only `Local Accounts Vault\Surigao OBPS Staging Accounts.md`.

| # | Role Slot | Group | Credential Status | Expected Role Scope (To Verify in Staging) |
| --- | --- | --- | --- | --- |
| 1 | `Admin` | Core / Admin | Pending credentials | System configuration, user/role management |
| 2 | `Owner` | Applicant Portal | Pending credentials | Property/building owner submitting or viewing permit applications |
| 3 | `Representative` | Applicant Portal | Pending self-registration | Authorized applicant representative (demo account to register after form review) |
| 4 | `Evaluator — Geodetic` | Technical Evaluator | Pending credentials | Geodetic/lot/boundary plan evaluation |
| 5 | `Evaluator — Architect` | Technical Evaluator | Pending credentials | Architectural plan evaluation |
| 6 | `Evaluator — Civil / Structural` | Technical Evaluator | Pending credentials | Civil/structural plan evaluation |
| 7 | `Evaluator — Sanitary` | Technical Evaluator | Pending credentials | Sanitary/plumbing plan evaluation |
| 8 | `Evaluator — Electrical` | Technical Evaluator | Pending credentials | Electrical plan evaluation |
| 9 | `Evaluator — Electronics & Communications` | Technical Evaluator | Pending credentials | ECE / electronics & communications plan evaluation |
| 10 | `Evaluator — Mechanical` | Technical Evaluator | Pending credentials | Mechanical plan evaluation |
| 11 | `Evaluator — Fire` *(if necessary)* | Technical Evaluator | Pending verification | Fire safety evaluation — verify if handled inside OBPS or externally (`OBPS-GAP-004`) |
| 12 | `Inspector` | Processing & Field | Pending credentials | Site/field inspection & compliance reporting |
| 13 | `Master Plumber` | Processing & Technical | Pending credentials | Plumbing/master plumber sign-off or review |
| 14 | `Receiver` | Processing | Pending credentials | Intake screening, document completeness check, routing |
| 15 | `Assessor` | Processing & Fees | Pending credentials | Assessment of permit fees & orders of payment |
| 16 | `Building Official` | Approval | Pending credentials | Final approval & permit issuance |

> [!note] Verification Discipline
> Exact UI permissions, routing order, and whether `Fire` evaluator is mandatory remain **unverified** until confirmed in live staging tests and the reference Google Docs (`SRC-GDOC-001`, `SRC-GDOC-002`).
