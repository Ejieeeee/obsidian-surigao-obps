---
id: OBPS-QA-003
title: OBPS Staging Test Data Cleanup Checklist
type: qa-scenario
system: Surigao OBPS
module: Staging Database Cleanup
status: active
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - qa
  - cleanup
  - staging
sources:
  - SRC-WEB-001
related:
  - "[[OBPS End-to-End Building Permit Test Log]]"
  - "[[OBPS End-to-End Occupancy and Standalone Test Log]]"
  - "[[Knowledge Gaps Register]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Staging Test Data Cleanup Checklist (`2026-12-31`)

Complete inventory and **foreign-key-safe deletion order** for every record created on `https://sobpsstaging.poolreno.com/` during the `2026-12-31` end-to-end staging tests (all under **`client_id = 14`** — demo `Owner`).

> [!note] Untouched / Not Created
> - **`0` user accounts** were created during these tests.
> - **Pre-existing records** (including `26-000073-SOBPS` and all visit schedules created before `2026-12-31`) were **not modified**.

---

## 1. Applications Created (`8` Total — `client_id = 14`, `2026-12-31`)

| Module / Type | Row `id` | `application_no` | Issued `permit_no` | Created (`2026-12-31`) | Final State |
| --- | ---: | --- | --- | --- | --- |
| **Building (Pre-Eval)** | `79` | `26-000074-SOBPS` | *(none)* | `10:52:03` | Disapproved |
| **Building (Full)** | `80` *(building `69`)* | `26-000075-SOBPS` | `26-07-00000049-BA` | `11:37:17` | **Issued** |
| **Occupancy** | `52` *(building `69`)* | `26-00051-SOBPS` | *(none)* | `14:08:16` | Blocked at Assessor `500` *(even with `Actual Area* = 120`)* |
| **Occupancy (duplicate)** | `53` *(building `69`)* | `26-00052-SOBPS` | *(none)* | `14:08:32` | Blocked at Assessor `500` |
| **Demolition** | `29` | `26-0000000000000028-SOBPS` | `26-07-000000000000012-DP` | `14:29:27` | **Issued** |
| **Excavation & Embankment** | `22` | `26-00000000000000020-SOBPS` | `26-12-000000000000000000-EGPP` | `14:30:08` | **Issued** |
| **Fencing** | `22` | `26-000000000000021-SOBPS` | `26-12-0000000000000000-FP` | `14:30:56` | **Issued** |
| **Temp. Sidewalk Enclosure** | `14` | `26-00000000000011-SOBPS` | `26-08-000000000000003-SW` | `14:31:40` | **Issued** |

---

## 2. Linked Child / Satellite Records

### Building (`26-000074-SOBPS` & `26-000075-SOBPS`)
- **Clearances:** `clearance_id: 76` (`26-000074`), `clearance_id: 77` (`26-000075`)
- **Zoning Recommendation:** `id: 160` (`26-000075`)
- **Pre-Eval Checklist (`checklist/other`):** `id: 72` (`26-000075`)
- **Building Record + 6 Specialty Permits:** `building_id: 69` (`Plumbing`, `Mechanical`, `Sanitary`, `Electrical`, `Civil/Structural`, `Architectural`)
- **Assessment / OP / Payment / OR / FSEC:** `assessment_id: 138` · OP **`26-00000137`** (`₱ 1,720.00`) · Payment Info `id: 81` · Demo OR **`OR-2026-000075`** · Demo FSEC **`FSEC-2026-00075`**
- **Issuance Status:** `id: 724`
- **Attachments:** `9` PDFs (`26-000074`) + `26` PDFs (`26-000075`)
- **Approvals / Statuses / Assignments / Signatures:** `1` approve + `1` status (`26-000074`); `15` approves (`2456`–`2477`) + `10` statuses (`1225`, `1226`, etc.) + evaluator assignments & `.p12` signature records (`26-000075`)

### Occupancy (`26-00051-SOBPS` & `26-00052-SOBPS`)
- **Shared Certificates (linked to `building_id = 69`):**
  - `certificate_completion` **`id: 32`**
  - `certificate_occupancy` **`id: 34`**
  - *(plus any pre-filled occupancy specialty child rows linked to `building_id = 69`)*
- **Partial / Crashed Assessments (from `500 POST /api/assessment/create`):**
  - `assessment_id: 143` (`26-00052-SOBPS`)
  - `assessment_id: 144` (`26-00051-SOBPS`)
- **Issuance Statuses:** `id: 742` (`26-00052`), `id: 743` (`26-00051`)
- **Upload Statuses & Attachments:** `status id: 1230` (`26-00052`, `13` PDFs) and `status id: 1247` (`26-00051`, `13` PDFs)
- **Approvals & Assignments:** `2479, 2480, 2481, 2516, 2517` (`26-00052`, `4` assignments); `2518, 2519, 2520, 2521, 2522` (`26-00051`, `4` assignments)

### 4 Standalone Permits (`₱ 1,000.00` each)
- **Demolition (`...0028`):** `assessment_id: 140` · `issuance_status: 738` · Demo OR **`OR-2026-ST-01`** · `7` PDFs · `5` approves · `4` statuses
- **Excavation (`...00020`):** `assessment_id: 141` · `issuance_status: 739` · Demo OR **`OR-2026-ST-02`** · `17` PDFs · `6` approves · `4` statuses
- **Fencing (`...021`):** `assessment_id: 139` · `issuance_status: 740` · Demo OR **`OR-2026-ST-03`** · `12` PDFs · `7` approves · `4` statuses
- **Temp. Sidewalk (`...11`):** `assessment_id: 142` · `issuance_status: 741` · Demo OR **`OR-2026-ST-04`** · `7` PDFs · `5` approves · `4` statuses
- **Plus:** payment info rows, evaluator assignments, and `.p12` OP/Permit signatory records for those 4 `application_no` values.

---

## 3. Visit Schedules, Client Bookings & Error Logs (`2026-12-31`)

### Client Visit Bookings (`client_id = 14`)
- `id: 108` — `26-000075-SOBPS` (`building`, schedule `96`)
- `id: 109` — `26-0000000000000028-SOBPS` (`demolition`, schedule `97`)
- `id: 110` — `26-00000000000000020-SOBPS` (`excavation`, schedule `97`)
- `id: 111` — `26-000000000000021-SOBPS` (`fencing`, schedule `97`)
- `id: 112` — `26-00000000000011-SOBPS` (`sidewalk`, schedule `97`)
- `id: 113` — `26-00052-SOBPS` (`occupancy`, schedule `97`)
- **`id: 114`** *(orphaned row!)* — `26-00051-SOBPS` with **`application_type = ""`** (schedule `97`, created during page-reload bug check)
- `id: 115` — `26-00051-SOBPS` (`occupancy`, schedule `97`)

### Admin Schedule Slots (`visit_schedules`)
- **`id: 96`** — `2026-12-31`, `14:00:00 – 23:00:00` (`10` slots, `9` avail, created by test at `13:39:51`) → **safe to delete**
- **`id: 97`** — `2026-12-31`, `16:00:00 – 23:59:00` (`10` slots, `3` avail, created by user at `14:43:15`) → delete or reset `slot_available = 10` after removing visits `109`–`115`

### Automatic Error / Concern Logs (`concern_logs`)
- Auto-generated entries from `POST /api/concern_log/create` on `2026-12-31` (`>= 14:00:00`) triggered by the Occupancy `404` and Assessor `500` error modals.

---

## 4. FK-Safe Deletion Order (`4` Steps)

1. **Occupancy rows first:** delete Occupancy `id: 52, 53`, `certificate_completion id: 32`, and `certificate_occupancy id: 34` (plus any occupancy specialty child rows) because they reference `building_id = 69`.
2. **Child tables by `application_no` (all 8 apps):** signatory/signature records, payment info/ORs, assessment items (`138`–`144`), issuance statuses (`724`, `738`–`743`), approvals (`2456`–`2522`), upload/other statuses, attachments (and uploaded files on storage if desired), evaluator assignments, client visits (`108`–`115` — **include orphaned `id: 114`** with empty `application_type`), zoning recommendation (`160`), and pre-eval checklist (`72`).
3. **Parent application rows:** Building (`building_id: 69`, pre-eval `id: 79, 80`, clearances `76, 77`) and the 4 Standalone parent rows (`demolition 29`, `excavation 22`, `fencing 22`, `sidewalk 14`).
4. **Visit schedules & concern logs:** `visit_schedules` `id: 96` (and delete or reset `id: 97`) plus `2026-12-31` `concern_logs`.

> [!tip] Keep Building Permit to Save Retesting Time
> If you plan to retest **Occupancy** right after developers fix `ComputationSheetController.php`, keeping **`26-000075-SOBPS` / Building Permit `26-07-00000049-BA`** saves re-running the 20-step Building workflow. Otherwise, delete all 8 applications for a completely clean slate.
