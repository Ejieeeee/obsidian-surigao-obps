---
id: OBPS-GAP-000
title: Knowledge Gaps Register
type: knowledge-gap
system: Surigao OBPS
status: open
verification: unverified
confidence: high
tags:
  - surigao-obps
  - knowledge-gap
created: 2026-12-31
updated: 2026-12-31
---

# Knowledge Gaps Register

| Gap ID | Category | Description | Priority | Status |
| --- | --- | --- | --- | --- |
| `OBPS-GAP-001` | Pending Sources | Both `SRC-GDOC-001` (Process Flow & Unfinished Manual) and `SRC-GDOC-002` (Purchase Order Checklist) **ingested**. | — | **Resolved** |
| `OBPS-GAP-002` | Pending Credentials | **18 staging role accounts** saved strictly inside `Local Accounts Vault` (100% login-verified); only `Representative` slot awaits a verifiable email. | Low | **Mostly Resolved** |
| `OBPS-GAP-003` | GitHub Sync Pending | Synced & verified on GitHub (`Ejieeeee/obsidian-surigao-obps`, `main` branch, `.obsidian/` gitignored, `0` secrets). | — | **Resolved** |
| `OBPS-GAP-004` | Scope Clarification | **`Evaluator — Fire` (`Fire Marshal — FSEC`)** confirmed **live** on Building & Occupancy and **omitted on all 4 Standalone permits** (`Demolition`, `Excavation`, `Fencing`, `Temp. Sidewalk`). | — | **Resolved (Live-Verified)** |
| `OBPS-GAP-005` | Workflow Verification | Track 1 (**Building `26-07-00000049-BA`**) & Track 3 (**4/4 Standalone permits**) **100% issued end-to-end**; Track 2 (**Occupancy**) passed `Receiver Approved` (`Claim Stub` live), parked at `Assessor HTTP 500` (`OBPS-GAP-013`). | — | **Resolved (Except `GAP-013`)** |
| `OBPS-GAP-006` | Registration Gate | Demo `Representative` self-registration requires PRC/PTR/TIN fields + PDF upload (max 10 MB); `Building Owner` requires no upload. | Medium | Open |
| `OBPS-GAP-007` | Email Verification Gate | **`user-confirmed`:** Applicant self-registration requires a **legitimate verifiable email** — accounts **cannot log in** without clicking the confirmation email. *(Audit finding: `Manage Accounts` currently has **no** `Active`/`Verified` status column or `Resend Verification Email` button.)* | High | Open |
| `OBPS-GAP-008` | Staging Defect / API | `GET /api/sig/get` returns **`HTTP 422 Unprocessable Content`** when loading `/admin/assessment/`; SMS counters show `50,000` total, `0` sent, `49,776` remaining. | High | Open |
| `OBPS-GAP-009` | Missing Test Accounts | `Officer In Charge`, `Chief, Inspection and Enforcement Division`, and `Chief, Processing and Evaluation Division` intentionally kept at `0` accounts — showcase as **ready for assigning** ([[OBPS Owner Decisions Log]] `DEC-03`). | — | **Resolved by Decision** |
| `OBPS-GAP-010` | UI Header Typos | Admin: `Appication Type`, `Wih Pre-Eval`, `Created ( by Date)`, `Updated ( by Date)`. Owner: `Permament`, `Tax Decleration`, `Enclosue`, `Occupany`, `Perspctive`. | Low | Open |
| `OBPS-GAP-011` | PO Revision Discrepancies | Marked `Done` in `SRC-GDOC-002` but **not reflected on staging UI**: `UNDERTAKING TO THE BFP` upload missing; `Civil/Structural Permit Forms` still present on Excavation; `"licensed professional/s"` wording not updated; `Data Privacy Consent` lacks download link; `Evidence of Possession` absent. | High | Open |
| `OBPS-GAP-012` | Legend Inconsistency | Owner **Building** legend omits `#10 Zoning`; **Occupancy** legend omits `#9 Inspector` and `#10 Zoning`. | Low | Open |
| `OBPS-GAP-013` | Occupancy Staging Defects | **Blocking (`Assessor HTTP 500`, reproduced on BOTH `26-00051` & `26-00052` even with `Actual Area* = 120`):** Fresh load has `0` errors; clicking `Submit` crashes `500 POST /api/assessment/create` (`TypeError: Cannot access offset of type string on string`, `ComputationSheetController.php:281`, incl. `"items_occupancy":true,"actual_area":"120"`), leaving partial item (`143`/`144`) that makes every subsequent load crash `500 GET /api/assessment/op/item/{143\|144}` (`Attempt to assign property "has_additional_payment" on null`, `ComputationSheetController.php:2880`). **High (Vuex State Bug):** Direct URL/refresh on `/occupancy/single/` wipes `application_type` to `""`, triggering `404` buttonless `v-dialog--persistent` modal + orphaned `visit` row (`id: 114`) invisible to `Receiver` (SPA click `Application` → `OCCUPANCY APPLICATION` works cleanly `200`/`201`). Also: duplicate `26-00051` (`id: 52`) + `26-00052` (`id: 53`) sharing `cert_completion.id=32` / `cert_occupancy.id=34`, `/occupancy/bulk/` redirect, unmarked contractor `422`s. *(Excluded from videos per `DEC-05`.)* | **Critical** | Open |
| `OBPS-GAP-014` | Schedule Cutoff Rule | `Owner → Schedule a Visit` hides same-day slots once local time passes `time_from` (e.g., `14:00` hidden after 2:00 PM). Documented as admin prerequisite in [[OBPS Admin and Super Admin Portal]]. | Low | Documented |
