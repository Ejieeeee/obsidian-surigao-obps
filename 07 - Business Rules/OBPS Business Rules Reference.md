---
id: OBPS-BR-001
title: OBPS Business Rules Reference
type: business-rule
system: Surigao OBPS
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - business-rule
sources:
  - SRC-GDOC-001
  - SRC-GDOC-002
  - SRC-WEB-001
related:
  - "[[OBPS Process Flows Reference]]"
  - "[[OBPS Roles Slot Matrix]]"
  - "[[SRC-GDOC-002 OBPS Purchase Order Checklist]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Business Rules Reference

Atomic rules extracted from [[SRC-GDOC-001 OBPS Process Flow and Unfinished Manual]], [[SRC-GDOC-002 OBPS Purchase Order Checklist]], and [[OBPS Staging Initial Discovery]]. *(To be verified live during authenticated staging testing.)*

| Rule ID | Rule Statement | Verification | Source |
| --- | --- | --- | --- |
| `OBPS-BR-001` | Applicant self-registration requires **email confirmation** before login; Systems Admin can verify & resend confirmation emails. | `source-confirmed` / `user-confirmed` | `SRC-GDOC-001` |
| `OBPS-BR-002` | **Inspector Prerequisite Gate:** All technical evaluators are restricted from approving/evaluating until the **Inspector approves** (Oct 6–7, 2026 revision). | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-003` | **Fire Marshal (`FSEC`) Post-Payment Gate:** Fire Marshal evaluation/FSEC triggers only **after payment & Official Receipt availability**; applies to **Building & Occupancy**, omitted on **Standalone**. | `source-confirmed` | `SRC-GDOC-001`, `SRC-GDOC-002` |
| `OBPS-BR-004` | **Master Plumber** participates in technical evaluation for both **Building** and **Occupancy** applications. | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-005` | **4 Standalone Permit Types:** `Demolition`, `Excavation & Ground/Embankment`, `Fencing`, `Temporary Sidewalk Enclosure & Occupancy`; Assessor enables all assessments for all Standalone applications. | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-006` | **Owner Privacy Masking:** Owner's contact number is **hidden** on Evaluators and Receiver accounts (Oct 12, 2026). | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-007` | **Receiver Queue Scoping:** Receiver account displays **only** applications already **`For Receiving`** (Dec 9–11, 2026). | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-008` | **City Assessor Read-Only Scope:** City Assessor account can **only view** uploaded files and approved permits (Sep 18, 2026). | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-009` | **Pre-Evaluator Disapproval:** Pre-Evaluator holds explicit **`Disapprove`** action alongside checklist generation and approval (Oct 22, 2026). | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-010` | **Admin Approval Reversion & Trail Export:** Admin can revert evaluator approvals for re-evaluation and download the full application trail. | `source-confirmed` | `SRC-GDOC-001`, `SRC-GDOC-002` |
| `OBPS-BR-011` | **Collective Design Recommendation Email:** Assigned design professionals receive the same collective recommendation list (Owner/Applicant CC'd); Inspector remarks display in Applicant **`View Findings`** rather than attaching a deficiency form via email. | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-012` | **Assessment Aggregation & Fee Rules:** Administrative fines removed from Surcharges; Accessories of Building Structures total under one account code in submitted assessment while Assessment Breakdown itemizes every fee; `Building Permit Filing Fee` configured under Admin Fees; Signboard labeled `"Erection and Anchorage of Display Surface"` (`New` / `Annual Renewal`). | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-013` | **Permit Output Format:** Building Permit prints on **A4** with lighter city logo and **`Building Signage Posting`** as **Page 2**. | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-014` | **Project Title Propagation:** `Project Name/Type` from Project Registration auto-populates `Project Title` in Application for Building Permit. | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-015` | **Mandatory Compliance Uploads (Oct–Dec 2026):** `UNDERTAKING TO THE BFP` (Pre-Eval checklist), `PRC ID & PTR with 3 signature specimens` (Architect/Civil Engineer), `Zoning Compliance Certificate` (Occupancy), `TCT` & `Tax Declaration` (Fencing), `Data Privacy Consent` (`Affidavit of Data Privacy Download Form`). | `source-confirmed` | `SRC-GDOC-002` |
| `OBPS-BR-016` | **Password Complexity Policy:** Self-registration password must be **> 12 characters** with uppercase, lowercase, number, and special character. | `source-confirmed` | `SRC-WEB-001` |
