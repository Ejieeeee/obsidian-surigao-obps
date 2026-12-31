---
id: OBPS-QA-001
title: OBPS End-to-End Building Permit Test Log
type: qa-scenario
system: Surigao OBPS
module: Applicant and Owner Portal
status: in-progress
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - qa
  - executed-staging-test
  - building-permit
sources:
  - SRC-WEB-001
related:
  - "[[OBPS Applicant and Owner Portal]]"
  - "[[OBPS Process Flows Reference]]"
  - "[[OBPS Owner Decisions Log]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS End-to-End Building Permit Test Log (`26-000074-SOBPS`)

Live staging test sequence executed per `DEC-06`: **Building Application** → **Occupancy Application** → **4 Standalone Permits**.

## Active Test Application
- **Application No.:** **`26-000074-SOBPS`** (`id: 79`, `applicationClearance.id: 76`)
- **Applicant Persona:** `Juan Dela Cruz` (`Owner`)
- **Project:** `Two-Storey Residential Building Demo` (`Sole Proprietorship`, `New Development`, `Lot Area: 300 sq.m.`, `Building Improvements: 250 sq.m.`, `Project Cost: ₱2,500,000`, `Brgy. Washington, Surigao City`)
- **Submitted:** `2026-12-31 @ 10:52:03 AM`

## Executed Stages
| Stage | Actor | Result | Evidence / Notes |
| --- | --- | --- | --- |
| **Stage 1: Project Registration (`Apply Now`)** | `Owner` (`Juan Dela Cruz`) | **Pass (`HTTP 200`)** | 9 PDF uploads (`POST /api/attachment/upload` → `HTTP 200`, `application_type: "pre"`); `POST /api/pre/create` → `HTTP 200`. Confirmation modal: *"Your data was saved successfully. Please wait for an SMS or email for your pre-evaluation."* Building table total incremented `23 → 24`. |
| **Stage 1b: Auto-Assignment Verified** | `System` | **Pass** | Immediately generated **4-step Project Registration Trail** (`1 Application Assignment` completed → `2 OCBO Pre-evaluation` [`Current Step`] → `3 Zoning Pre-evaluation` → `4 OCBO Project Registration Approval`). **Auto-assigned** directly to `Pre-Eval Test` and `Zoning Test`! |

## New Live Form Behavior Discovered
- Selecting **`Type of Ownership *` = `Sole Proprietorship`** converts **`Type of Ownership Validation *`** into a **required PDF upload card**: **`ID of applicant/company owner with three signature specimen`** (`max 20 MB`). Submitting remains `[disabled]` until all 9 PDFs are uploaded.

## Pending Stages
- [ ] **Stage 2–3 (`Pre-Evaluator` & `Zoning Evaluator`):** Complete Pre-Evaluation Building Checklist & Zoning Checklist, then approve Project Registration.
- [ ] **Stage 4–8 (`Owner`):** `Proceed Application` (4-tab stepper) → download forms → `Resume Application` upload.
- [ ] **Stage 9–10 (`Inspector` → 8 Evaluators):** Site Inspection (`OBPS-BR-002` prerequisite gate) + Technical Evaluations.
- [ ] **Stage 11–14 (`Receiver` & `Owner`):** Schedule visit, compare hard copy, approve & sign claim stub.
- [ ] **Stage 15–19 (`OCBO Assessor` → `Building Official` → `Fire Marshal`):** Assessment, Order of Payment, OR, FSEC, digitally signed Permit Issuance.
- [ ] **Next Tracks (`DEC-06`):** Occupancy Application (linked to newly issued Building Permit) → Demolition, Excavation & Embankment, Fencing, Temp. Sidewalk Enclosure & Occupancy.
