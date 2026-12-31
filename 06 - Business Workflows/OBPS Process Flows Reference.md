---
id: OBPS-WF-001
title: OBPS Process Flows Reference
type: business-workflow
system: Surigao OBPS
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - workflow
  - process-flow
sources:
  - SRC-GDOC-001
  - SRC-WEB-001
related:
  - "[[SRC-GDOC-001 OBPS Process Flow and Unfinished Manual]]"
  - "[[OBPS Roles Slot Matrix]]"
  - "[[OBPS Staging Initial Discovery]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Process Flows Reference

Consolidated documentation of all **6 official swimlane process flows** extracted from [[SRC-GDOC-001 OBPS Process Flow and Unfinished Manual]]. *(Live staging execution pending verifiable emails / Admin credentials — `OBPS-GAP-002`, `OBPS-GAP-007`.)*

---

## 1. Registration Process Flow (6 Steps)
- **Swimlanes:** `Applicant (Building Owner / Representative)` · `Systems Administrator`
- **Steps:**
  1. **Register & Fill Out Information** (upload required docs for Representative)
  2. **Submit Registration** (sends registration details)
  3. **Check Email** (confirm receipt of registration email)
  4. **Decision — Did you receive the confirmation email?**
     - **Yes:** Registration complete (End — user can now log in).
     - **No:** Route to **Systems Administrator** (`5 Assist with Email Issue` — verify & resend confirmation email → `6 Confirm Receipt`).
- **Critical Rule (`user-confirmed` & `source-confirmed`):** **If the applicant does not receive and confirm the email, they cannot log in to the system.**

---

## 2. Application Status Checking Process Flow
- **Swimlanes:** `Applicant (Public User / Registered User)` · `System (Application Portal)`
- **Two Entry Paths:**
  - **Public (No login required):** Open **`Check Application Status`** (`/applicationstatus`) → Search by **Application No.** or **Applicant Name** → if found, retrieve & view **Application Details / Trail** (status & processing history).
  - **Registered User:** Login via email & password → select application (view all or search by Application No.) → view **Application Details / Trail**.

---

## 3. Building Application Process Flow (20 Steps · 10 Swimlanes)
- **Swimlanes:** `Applicant (Building Owner / Representative)` · `OCBO (Pre-evaluator)` · `Zoning Evaluator` · `Inspector` · `Technical Evaluators` (`Geodetic / Line & Grade`, `Architect`, `Civil / Structural`, `Sanitary`, `Electrical`, `Electronics & Communications`, `Mechanical`, `Master Plumber`) · `Receiver` (Checking/Comparing Hard Copy & Uploaded Docs) · `OCBO Assessor` (Assessment Creator) · `Building Official` (Issuance of Permit) · `Fire Marshal (FSEC)` · `City Assessor`.

```mermaid
flowchart TD
    S1["1. Applicant: Pre-Registration (Upload Plans)"] --> S2["2. Submit Application (Generates App No.)"]
    S2 --> S3["3. OCBO Pre-Evaluator: Review & Building Checklist"]
    S3 -->|"Incomplete"| N3["SMS Notify to Complete & Resubmit"]
    N3 --> S1
    S3 -->|"Complete"| S4["4. Zoning Evaluator: Review & Zoning Checklist"]
    S4 -->|"Incomplete"| N3
    S4 -->|"Complete"| S5["5. OCBO: Approve Project Registration"]
    S5 --> S6["6. Applicant: Proceed Proper Application (Unified + Other Permits)"]
    S6 --> S7["7. Download Form (Print, Sign & Seal)"]
    S7 --> S8["8. Resume Application (Upload Signed & Sealed Docs)"]
    S8 --> S9["9. Inspector: Site Inspection & Report"]
    S8 --> S10["10. Technical Evaluators (8 Disciplines)"]
    S10 -->|"Has Deficiencies"| N10["Email Professionals & Applicant"]
    N10 --> S8
    S10 -->|"No Deficiencies"| S11["11. Receiver: Proceed to Schedule A Visit (Email)"]
    S11 --> S12["12. Applicant: Receive SMS & Schedule Office Visit (1 Hard Copy/Req)"]
    S12 --> S13["13. Receiver: Compare Hard Copy vs Upload"]
    S13 -->|"Not Same Copy"| S12
    S13 -->|"Same Copy"| S14["14. Approve & Sign Claim Stub"]
    S14 --> CS["Applicant: Present Signed Claim Stub (Retrieve Hardcopy)"]
    S10 --> S15["15. OCBO Assessor: Create Assessment (Order of Payment)"]
    S15 --> S16["16. Building Official: Digitally Sign Order of Payment"]
    S16 --> S17["17. Applicant: Pay Fees at City Treasurer"]
    S17 --> S18["18. Building Official: Record Official Receipt"]
    S18 --> S19F["19. Fire Marshal (FSEC): Confirm OP & Endorsement Letter (FSEC No.)"]
    S19F --> S19["19. Building Official: Permit Issuance (Digitally Sign Permit)"]
    S19 --> S20C["20. City Assessor: View Approved Permit & Docs (Filing)"]
    S19 --> S20A["20. Applicant: Receive SMS & Download Permit / Signage"]
```

---

## 4. Occupancy Application Process Flow
- Follows the **same 20-step workflow** as **Building Application**, including **`Fire Marshal (FSEC)`** and **`City Assessor`**.
- **Visual Difference:** `Inspector` is combined inside the same swimlane label as the 8 technical evaluators (`Inspector / Geodetic / Architect / Civil / Sanitary / Electrical / Electronics / Mechanical / Master Plumber`).
- *(Source diagram note: Footer still reads "Key Notes – Building Application", a minor copy-paste label in the source graphic.)*

---

## 5. Standalone Application Process Flow
- Follows the same pre-evaluation, zoning review, site inspection, 8-discipline technical evaluation, Receiver hard-copy comparison, assessment, City Treasurer payment, Building Official issuance, and City Assessor filing steps.
- **Key Difference:** **Omits the `Fire Marshal (FSEC)` swimlane** — confirming that **Fire Marshal (`FSEC`) applies to Building & Occupancy applications**, not Standalone permits (resolving `OBPS-GAP-004`).

---

## 6. Admin Management Process Flow (9 Functions + Revert Loop)
- **Swimlanes:** `Administrator (System Admin)` · `Evaluators (Pre-evaluators / Evaluators)` · `System (Application System)`.
- **9 Core Admin Functions:**
  1. **`Manage Schedules`** — Set available office slots for applicant hard-copy drop-off.
  2. **`Manage Holidays`** — Add or update holidays.
  3. **`Manage Processing Days`** — Set application processing day counts.
  4. **`Manage Accounts`** — Create & manage users, roles, and digital signatures.
  5. **`Assign Evaluators`** — Manually assign designated pre-evaluators/evaluators when **2 or more** exist.
  6. **`Manage Requests`** — Add on behalf of evaluators and approve upload requests.
  7. **`Manage Files for Signatory`** — Documents for Inspectors, Evaluators, **`Chief PED`**, **`Chief PID`**, and **Building Official**.
  8. **`Manage Fees`** — Add or update fees.
  9. **`Manage Concern Logs`** — Monitor and report system-related issues to developers.
- **Revert Approval Loop:** When an evaluator flags an application as **`Needs Re-evaluation?`**, the Admin decides **`Revert Approval?`** — if **Yes**, `System` executes **`Revert to Evaluator`** so re-evaluation runs cleanly.
