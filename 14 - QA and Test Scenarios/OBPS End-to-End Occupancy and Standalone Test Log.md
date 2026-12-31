---
id: OBPS-QA-002
title: OBPS End-to-End Occupancy and Standalone Test Log
type: qa-scenario
system: Surigao OBPS
module: Occupancy and Standalone Permits
status: completed
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - qa
  - executed-staging-test
  - occupancy
  - standalone
sources:
  - SRC-WEB-001
  - SRC-GDOC-001
related:
  - "[[OBPS End-to-End Building Permit Test Log]]"
  - "[[OBPS Applicant and Owner Portal]]"
  - "[[OBPS Evaluation and Inspection Portal]]"
  - "[[OBPS Receiving Assessment Fire and Issuance Portal]]"
  - "[[Knowledge Gaps Register]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS End-to-End Occupancy & Standalone Test Log (Tracks 2 & 3)

Live staging test results following Track 1 (`26-000075-SOBPS` → Building Permit **`26-07-00000049-BA`**), executed per `DEC-06` using demo `Owner` **`Juan Dela Cruz`** (`2026-12-31`).

---

## Track 2 — Occupancy Application (`26-00052-SOBPS`, linked to `26-07-00000049-BA`)

**Status:** **Parked at `Assessor` backend `HTTP 500` blockers** (per `DEC-05` — do not bypass; logged for developers).

### Executed Steps
| Stage | Actor | Result | Evidence / Notes |
| --- | --- | --- | --- |
| **1. Permit Linkage** | `Owner` | **Pass** | Selected **`Building Permit No. 26-07-00000049-BA`** in `Search your Building Permit No.` |
| **2. Tabs 1–6 (Specialty Permits)** | `Owner` | **Pass** | Electrical (`pre-filled`, `200 OK`), Mechanical (`pre-filled`), Sanitary (`partial`), Electronics/Civil/Arch (`blank/optional`). |
| **3. Tab 7 (Cert. of Completion)** | `Owner` | **Pass (`200`)** | `POST /api/occupancy/certificate_completion` (`id: 32`, created **`26-00051-SOBPS`**, `id: 52`). |
| **4. Tab 8 (Cert. of Occupancy)** | `Owner` | **Pass (`200`)** | `POST /api/occupancy/certificate_occupancy` (`id: 34`, created duplicate **`26-00052-SOBPS`**, `id: 53`). |
| **5. Tab 9 (13 Uploads, max 15 MB)** | `Owner` | **Pass (`200`)** | All **13/13** PDFs uploaded (`Zoning Compliance Certificate` present; `UNDERTAKING TO THE BFP` absent); `POST /api/other_uploads/status` (`id: 1230`). |
| **6. Evaluator Assignment** | `Admin` | **Pass (`200`)** | Auto-assigned: `Geodetic`, `Fire Marshal` (`4, 5, 6, 7, 11` = `N/A`). Manually added `Architect Test` & `Civil Test` (`POST /api/admin/reassign/application`). |
| **7. Trade Approvals (3)** | `Geodetic`, `Architect`, `Civil` | **Pass (`200`)** | Filled required `date_proposed_actual`, `date_expected_actual`, `floor_area_actual: 120`, `actual_height: 6` (`POST /api/occupancy/inspector_certificate_completion`); approved (`id: 2479, 2480, 2481`). Unlocked `Receiver`. |
| **8. Schedule Visit Unlock** | `Receiver` | **Pass** | `Proceed to Schedule a Visit` enabled and clicked cleanly. |
| **9. Owner Visit Booking** | `Owner` | **Pass (After Dismissing `404`)** | `/application/unified/occupancy/scheduleavisit` throws a dismissible `404 GET /api/schedule/fetch/client/14/26-00052-SOBPS/` modal (omits trailing **`occupancy`**); after dismissing it, booking `Dec. 31, 2026 | 16:00–23:59` succeeded and updated row to **`Reschedule visit`**. |
| **10. Hard Copy Comparison** | `Receiver` | **Pass (`200`)** | `Approved` enabled and clicked (`POST /api/checklist/approve`); **`Claim Stub`** now live on `Owner` row **`26-00052-SOBPS`**. |
| **11. Transaction Computation** | `Assessor` | **Blocked (`HTTP 500`)** | Fails on load (`500 GET /api/assessment/op/item/143`) AND on submit (`500 POST /api/assessment/create`) inside `ComputationSheetController.php`. Prevents `OP` signing, `Payment Mode`, `OR`, `Fire FSEC`, and `Occupancy Permit Issuance`. |

### Retest on Duplicate Record `26-00051-SOBPS` (`id: 52`, linked to same `building_id: 69`)
Retested end-to-end without re-submitting `Certificate of Occupancy` (no 3rd duplicate created):
- **Shared Records Confirmed:** Both `26-00051-SOBPS` (`id: 52`) and `26-00052-SOBPS` (`id: 53`) reference the **exact same** `certificate_completion` (`id: 32`) and `certificate_occupancy` (`id: 34`) records.
- **Uploads & Trade Approvals:** **13/13** PDFs uploaded (`other_uploads`, `id: 1247`), `Admin` manually added `Architect Test` & `Civil Test`, all 3 approved (`Geodetic` `2518`, `Architect` `2519`, `Civil` `2520`), `Receiver` unlocked `Schedule a Visit` (`2521`).
- **SPA vs. Reload Bug Verified (`Schedule a Visit`):**
  - Direct URL navigation or refreshing `/application/unified/occupancy/single/` wipes Vuex `application_type` to `""`, causing `404 GET /api/schedule/fetch/client/14/26-00051-SOBPS/` (fires `200 POST /api/concern_log/create` + renders a **buttonless `v-dialog--persistent`** error modal) and sending `application_type: ""` on `POST /api/schedule/create/client` (orphaned row invisible to `Receiver`, leaving `visit: null`).
  - Navigating via **SPA click** (`Application` → **`OCCUPANCY APPLICATION`**) keeps `application_type: "occupancy"` in memory: **`200 GET /api/schedule/fetch/client/14/26-00051-SOBPS/occupancy`** (no modal!), **`201 POST /api/schedule/create/client`** (`id: 115`, `Dec. 31, 2026 | 16:00–23:59`), and **`Receiver → Approved` (`200 OK`)**!
- **Exact `Assessor HTTP 500` Crash Sequence Confirmed:**
  1. Initial load of `/admin/assessment/` succeeded with **`0` `500` errors**.
  2. Clicking **`Submit`** crashed with **`500 POST /api/assessment/create`** (`TypeError: Cannot access offset of type string on string`, `ComputationSheetController.php:281`), leaving partial item **`144`**.
  3. Reloading `/admin/assessment/` then crashed with **`500 GET /api/assessment/op/item/144`** (`Error: Attempt to assign property "has_additional_payment" on null`, `ComputationSheetController.php:2880`) — identical to `26-00052-SOBPS` item **`143`**.
  4. **Retest with `Actual Area* = 120`:** Expanded `I - OCCUPANCY ASSESSMENT`, filled **`Actual Area*` (`input[type="text"]`) = `"120"`** (`"items_occupancy": true, "actual_area": "120"`), and resubmitted — **`POST /api/assessment/create` STILL returned `500` at line `281`**, proving the crash is a backend defect and **not** a missing field. *(Cleanup checklist saved in [[OBPS Staging Test Data Cleanup Checklist]].)*

### Occupancy Staging Defects Logged for Developers (`OBPS-GAP-013`)
1. **[BLOCKING] `HTTP 500` on Assessor Submit (`POST /api/assessment/create`):**
   - `TypeError`: `Cannot access offset of type string on string`
   - `ComputationSheetController.php`, line `281` (`create()`). Fails on **both** `26-00051-SOBPS` and `26-00052-SOBPS`, creating a partial assessment item (`144` / `143`).
2. **[BLOCKING] `HTTP 500` on Subsequent Assessor Loads (`GET /api/assessment/op/item/{143|144}`):**
   - `Error`: `Attempt to assign property "has_additional_payment" on null`
   - `ComputationSheetController.php`, line `2880` (`orderOfPaymentItems()`). Caused by the partial record left behind when `create()` throws.
3. **[HIGH] Vuex `application_type` Lost on Refresh / Direct URL (`/scheduleavisit` `404` + Buttonless Modal + Orphaned Visit):**
   - Refreshing or directly visiting `/application/unified/occupancy/single/` clears `application_type` to `""`. Frontend requests `/api/schedule/fetch/client/14/{appNo}/` (`404`, triggers `200 POST /api/concern_log/create` and a **buttonless `v-dialog--persistent`** overlay that cannot be closed by `Escape` or outside click), and sends `application_type: ""` on `POST /api/schedule/create/client` (invisible to `Receiver` because `/api/occupancy/fetch` returns `visit: null`).
   - Navigating via SPA click (`Application` → `OCCUPANCY APPLICATION`) preserves `application_type: "occupancy"` and succeeds (`200` / `201`, no modal).
4. **[HIGH] Duplicate Application Creation & Shared Cert IDs:** Submitting `Certificate of Completion` created **`26-00051-SOBPS`** (`id: 52`), then submitting `Certificate of Occupancy` created a second row **`26-00052-SOBPS`** (`id: 53`) for the same Building Permit `26-07-00000049-BA`, both pointing to shared `certificate_completion.id=32` and `certificate_occupancy.id=34`.
5. **[MEDIUM] Wrong Redirect on `Proceed`:** Confirming `Certificate of Occupancy` redirected to `/application/unified/occupancy/bulk/` instead of `/application/unified/occupancy/single/`.
6. **[MEDIUM] Unmarked Required Contractor Fields (`HTTP 422`):** `Certificate of Completion` rejects 5 unmarked fields (`contractor_pcab_no`, `contractor_pcab_validity`, `contractor_tin`, `contractor_complete_address`, `contractor_contact`); `Click here` copy button only copies name fields.
7. **[LOW] Minor Typos:** `Tax Decleration`, `ACOMPLISHED`, `Ventillation`, `Pheumatics Tubes`, `bells Buzzer`, `Spo. Aircon` / `Spo Cooking Unit`.

---

## Track 3 — All 4 Standalone / Ancillary Permits (**4/4 ISSUED — 100% Pass**)

| Permit Type | Application No. | Uploads | Pre-Eval? | Fire Marshal? | Assigned Trades (`Auto` + `Added`) | Fee Total | OR No. | Final Status |
| --- | --- | ---: | --- | --- | --- | ---: | --- | --- |
| **Demolition** | `26-0000000000000028-SOBPS` | **7/7** | **No** | **Omitted (`OK`)** | `Inspector` + *`Civil`* | **`₱ 1,000.00`** | `OR-2026-ST-01` | **Issued (`Permit` live)** |
| **Excavation & Embankment** | `26-00000000000000020-SOBPS` | **17/17** | **No** | **Omitted (`OK`)** | `Inspector`, `Geodetic` + *`Civil`* | **`₱ 1,000.00`** | `OR-2026-ST-02` | **Issued (`Permit` live)** |
| **Fencing** | `26-000000000000021-SOBPS` | **12/12** | **No** | **Omitted (`OK`)** | `Inspector`, `Geodetic` + *`Architect`, `Civil`* | **`₱ 1,000.00`** | `OR-2026-ST-03` | **Issued (`Permit` live)** |
| **Temp. Sidewalk Enclosure** | `26-00000000000011-SOBPS` | **7/7** | **No** | **Omitted (`OK`)** | `Inspector` + *`Civil`* | **`₱ 1,000.00`** | `OR-2026-ST-04` | **Issued (`Permit` live)** |

### Key Verified Standalone Rules & Findings
- **`OBPS-GAP-004` Live-Confirmed (4/4):** **Zero** Standalone permits route to **`Fire Marshal`**, and **zero** route to `Pre-Evaluator`/`Zoning` — all 4 enter **`Inspector`** directly!
- **All 4 Schedule Visit Endpoints Work (`200 OK`):** Unlike Occupancy, Standalone passes the trailing permit segment (e.g., `GET /api/schedule/fetch/client/14/.../demolition`).
- **New Live Rule — `time_from` Cutoff (`OBPS-GAP-014`):** `Owner → Schedule a Visit` hides same-day slots once current local time passes `time_from` (our `14:00–23:00` slot disappeared after 2:00 PM; adding `16:00–23:59` immediately unlocked all 4 bookings).
- **Masked Input Validation (`HTTP 422`):** Tab 1 forms validate `TIN` (`####-###-###-###`) and `Contact` (`###-###-####`) strictly via input masks.
- **Full Lifecycle Verified (4/4):** `Admin → Add Evaluator` → `Inspector` → Trade Evaluators (`11/11` `Approved`) → `Receiver` (`Proceed to Schedule a Visit`) → `Owner` (`Dec. 31`, `16:00–23:59` slot) → `Receiver` (`Approved`) → `Assessor` (`₱ 1,000.00` each) → `Official` (`Sign OP` `.p12`) → `Owner` (`Face to Face` radio + checkbox) → `Official` (`OR-2026-ST-01..04`) → `Official` (`Sign Permit` `.p12`) → **`Issuance`** → **`Owner → Permit` download button live on all 4 rows!**
