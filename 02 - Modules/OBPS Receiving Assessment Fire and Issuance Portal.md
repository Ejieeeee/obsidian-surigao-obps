---
id: OBPS-MOD-005
title: OBPS Receiving Assessment Fire and Issuance Portal
type: module
system: Surigao OBPS
module: Receiving, Assessment, Fire and Issuance Portal
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - module
  - receiver
  - assessor
  - fire
  - building-official
  - issuance
sources:
  - SRC-WEB-001
  - SRC-GDOC-001
related:
  - "[[OBPS Evaluation and Inspection Portal]]"
  - "[[OBPS Applicant and Owner Portal]]"
  - "[[OBPS Admin and Super Admin Portal]]"
  - "[[OBPS End-to-End Building Permit Test Log]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Receiving, Assessment, Fire & Issuance Portal

Live-verified end-to-end on **`26-000075-SOBPS` → Building Permit `26-07-00000049-BA`** (`2026-12-31`).

## 1. Stage-by-Stage Flow (Live-Verified)

```mermaid
flowchart LR
    EV["Evaluators Approved"] --> REC1["Receiver: Proceed to Schedule a Visit"]
    REC1 --> OWN1["Owner: Pick Slot & Confirm"]
    OWN1 --> REC2["Receiver: Approved (Claim Stub)"]
    ALL8["All 8 Active Evaluators Approved"] --> ASS["Assessor: Compute & Approve OP"]
    ASS --> OP["Official: Sign OP (.p12)"]
    ASS --> PAY["Owner: Proceed to Payment (Face to Face)"]
    PAY --> OR["Official: Enter OR No. & Save"]
    OR --> FSEC["Fire Marshal: Approved (FSEC No.)"]
    FSEC --> SP["Official: Sign Permit (.p12)"]
    SP --> ISS["Official: Release Issuance"]
    ISS --> BP["Owner: Permit PDF + Occupancy Unlocked"]
```

### A. Receiver (`/admin/evaluation/` → `Proceed to Evaluation`)
- **`Proceed to Schedule a Visit`:** Enabled once auto-assigned evaluators approve (`POST /api/admin/approved/applications`). Unlocks **`Schedule a visit`** on Owner.
- **Visit Prerequisite (`Admin → Settings → Schedule`):** `Owner` calendar (`/application/unified/building/scheduleavisit`) only shows time slots if `Admin` has created active slots (`POST /api/schedule/create`). Clicking the blue **`N Slots`** event bar reveals the time-slot button (e.g., `2 PM - 11 PM (10 slots)`), then `Confirm` calls `POST /api/schedule/create/client` (`HTTP 201`) and updates Owner's button to `Reschedule visit`.
- **`Approved` (Hard Copy Comparison):** Disabled until *"the visit is scheduled and on the scheduled visit date and onwards."* Calling `Approved` (`POST /api/checklist/approve`, `type: "receiver"`) unlocks **`Claim Stub`** on Owner and exposes **`Proceed to Issuance`** to `Building Official`.

### B. OCBO Assessor (`/admin/evaluation/` → `Proceed to Assessment`)
- **Gate:** Unlocks only after **all active evaluators** (including manually assigned `Architect`, `Civil/Structural`, `Master Plumber`) are approved!
- **Computation Screen (`TRANSACTION COMPUTATION Evaluation`):** Accordions `I - BUILDING ASSESSMENT` (ticking **`BUILDING`** exposes floor-area `m2` inputs), `VI - Accessories` (nested), `I - OCCUPANCY`, `II - ELECTRICAL`, `III - MECHANICAL`, `IV - SANITARY/PLUMBING`, `V - ELECTRONICS`, `VII - ACCESSORY FEES`, `ADMINISTRATIVE FINE`, and `SURCHARGE`.
- **Sample Live Calculation (`120 m²`, `Type I`, `Group A-1`):** Filing Fee **`₱ 500.00`** + Inspection Fee **`₱ 300.00`** + Certification Fee **`₱ 200.00`** + Building Permit Fee **`₱ 720.00`** = **`TOTAL ₱ 1,720.00`** (`POST /api/assessment/create`).
- **Approval:** Click **`Submit`** → `Assessment Summary` modal → **`Approved`** (`POST /api/checklist/approve`, `type: "assessor"`). Unlocks **`Proceed to Payment`** on Owner.

### C. Owner Payment Mode (`/application/unified/building/proceedtopayment`)
- Owner must select **BOTH** the payment radio (`Face to Face Payment at the City Treasurer’s Office`) **AND** the confirmation checkbox before clicking **`Proceed`** (`POST /api/assessment/payment/info`, `HTTP 201`).
- *(Staging display bug observed: Owner summary showed `TOTAL ₱ 0.00` despite OP being `₱ 1,720.00`, and header reads `"Reveiw"` — excluded from videos per `DEC-05`.)*

### D. Building Official (`/admin/issuance/` → `Proceed to Issuance`) & Fire Marshal (`FSEC`)
- **OP Signing:** Displays auto-generated **`OP NO.`** (`26-00000137`), **`OP generated from`**, **`Total Payment`** (`1720.00`). Clicking **`Sign OP`** opens **`Assign E-Signature`** (`Enter E-Sign Password` — uses `.p12` password from `Local Accounts Vault`) → `POST /api/signatory/signing` (`"Signatory successfully signed."`).
- **Official Receipt (`OR NUMBER`):** Remains disabled until Owner chooses a payment mode (*"Waiting for the client to choose a payment mode to allow manual addition of the official receipt."*). Once selected, Official enters **`OR NUMBER`** and saves (`POST /api/assessment/payment/or`).
- **Fire Marshal FSEC Finalization:** Once `OR NUMBER` is saved, `Fire Marshal`'s **`Approved`** / **`Disapproved`** buttons unlock. With `FSEC NO: *` saved, clicking **`Approved`** calls `POST /api/checklist/approve` (`type: "fire"`, `status: "Approved"`).
- **Permit Signing & Issuance:** `Building Official` now has **`Sign Permit`** enabled (same `.p12` modal → `POST /api/signatory/signing`), which unlocks green **`Issuance`** / red **`Non-Issuance`**. Clicking **`Issuance`** → `Proceed` calls `POST /api/admin/approve/issuance` (`HTTP 200`), generating the **Building Permit No.** (`26-07-00000049-BA`), exposing **`Permit`** on Owner's Building row, and making the permit selectable in **`Occupancy > Apply Now`**.
- **Superadmin View:** `/admin/permit/` lists applications for permit monitoring (`View Evaluation` read-only breakdown); `/admin/issuance/` mirrors Official's issuance queue.
