---
id: OBPS-MOD-001
title: OBPS Admin and Super Admin Portal
type: module
system: Surigao OBPS
module: Admin and Super Admin Portal
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - module
  - admin
  - superadmin
sources:
  - SRC-WEB-001
  - SRC-GDOC-001
  - SRC-GDOC-002
related:
  - "[[OBPS Roles Slot Matrix]]"
  - "[[OBPS Process Flows Reference]]"
  - "[[OBPS Business Rules Reference]]"
  - "[[Observed Routes and UI Architecture]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Admin and Super Admin Portal

Verified read-only audit conducted **2026-12-31** while signed in as **`Superadmin`** on `https://sobpsstaging.poolreno.com/admin/manageaccounts/`. Zero records were created, edited, toggled, or deleted.

## 1. Header & Avatar Menu
- **Header:** Hamburger drawer toggle, `Office of the City Building Official` (desktop) / `OCBO` (narrow), avatar dropdown (`S`).
- **Role Badge:** `Superadmin` (note: `Superadmin` account does **not** appear in the 40-item `Manage Accounts` table).
- **Avatar Dropdown (verbatim):** `Change Password`, `Log out` *(no `Account Details`, `Digital Signature`, or `Switch Role` menu item).*

## 2. Sidebar Navigation (17 Verified Routes)
1. **Dashboard** — `/admin/dashboard/`
2. **Application** *(group)*
   - **Project Registration** — `/admin/preevaluation/` (`Project Registration Assignment` `0/0`; `Ongoing Zoning/Pre-Evaluation` `14`)
   - **Evaluation** — `/admin/evaluation/` (`Application Proper Assignments` `0/0`; `Ongoing Evaluation` `0/0`; discipline cols `1–7, 9–11`)
   - **Assessment** — `/admin/assessment/` (`For Assessment` `86`; discipline cols `1–7, 9–10`; **Note:** `GET /api/sig/get` returned **`HTTP 422`**)
   - **Issuance** — `/admin/permit/` (`For Permit Issuance` `146`)
3. **Settings** *(group)*
   - **Applications** — `/admin/manageapplications/` (`6` types + 6 processing-day cards, all currently `Not set`)
   - **Accounts** — `/admin/manageaccounts/` (`40` total accounts; `Registered Applicants: 19`)
   - **Concern Logs** — `/admin/managelogs/` (`140` items)
   - **Schedule** — `/admin/manageschedule/` (`93` items)
   - **Holidays** — `/admin/manageholidays/` (`19` items)
   - **Requests** — `/admin/managerequests/` (`123` items)
   - **File for Signatory** — `/admin/managefileforsignatory/` (`11` items)
   - **Fees** — `/admin/managefees/fees/` (`1` item)
   - **Zoning Classification** — `/admin/managezoning/` (`38` items)
   - **Roles** — `/admin/manageroles/` (`20` roles total across 2 pages)
4. **Reports** — `/admin/reports/` (Monthly Approved Permits for 6 types, Comparative Collection, Report of Collections, SMS Report)
5. **FAQ** — `/admin/faqs/` (5 categories, 20 expandable items: `A. Getting Started`, `B. Building`, `C. Occupancy`, `D. Other Separate Permits (Standalone)`, `E. After You Apply`)
6. **Feedback Dashboard** — `/admin/feedback/dashboard/` (`5` responses)

## 3. `Manage Accounts` (`/admin/manageaccounts/`) Deep Dive
- **Controls:** `Registered Applicants: 19` pill (briefly flashes `0` during async load), `Search Name/Email`, Sort (`Newest` / `Oldest`), `Filter` (single `Role` dropdown — 20 staff roles, **no** `Applicant` filter, **no** status filter), **`Add Account`** button.
- **Columns:** `Evaluator Name`, `Email`, `Signatory Name`, `Signatory Position`, `Role`, `Creation Date`, `Actions`.
- **Row `Actions` (`⋮`) — identical across Applicant & Evaluator rows:**
  1. **`Change Password`** (3 masked fields + visibility toggles)
  2. **`Add Esignature`** (`Signature Logo` max **2 MB**, `Digital Signature` `.p12` max **2 MB**, `P12 Password`)
  3. **`Edit Account`** (name, role, signatory name/position, email, **`Signatory Account`** switch, **`View Approved Permits`** switch)
  *(No `Reset Password`, `Resend Verification Email`, `Toggle Active`, or `Delete` option visible.)*
- **`Add Account` Modal Fields:**
  1. `Evaluator Name (First Name/Middle Initial/Last Name/Suffix)*`
  2. `Role*` (20 exact roles — see [[OBPS Roles Slot Matrix]])
  3. `Signatory Name` (optional)
  4. `Signatory Position` (optional)
  5. `Email Address*`
  6. `Password*` (`> 12 chars`, upper, lower, number, special)
  7. `Confirm Password*`
  8. `Signatory Account` switch *(enables signing & `"For Signatory"` navigation)*
  9. `View Approved Permits` switch *(read-only approved permits view)*
  *(No email verification toggle or `.p12` upload inside `Add Account`; `.p12` is added afterward via row `Add Esignature`.)*

## 4. Verified Dashboard KPIs & Staging Snapshots (`2026-12-31`)
- **KPIs:** `0` New Application · `60` Approved Pre-Application · `24` Proper Ongoing · `22` Approved Proper · `27` Building Issuance · `6` Occupancy Issuance · `27` Ancillary Issuance · `0` Accessory Issuance · `58` Approved Permits table rows.
- **SMS Report:** `Total SMS: 50,000` · `Total SMS Sent: 0` · `Total Remaining SMS: 49,776` *(discrepancy noted below)*.

## 5. Observed Staging Defects & UI Issues
1. **`HTTP 422 Unprocessable Content`:** `GET /api/sig/get` failed on `/admin/assessment/`.
2. **SMS Counter Mismatch:** `Total SMS: 50,000`, `Total SMS Sent: 0`, yet `Total Remaining SMS: 49,776`.
3. **Missing Status & Verification Controls in `Manage Accounts`:** No `Active`/`Inactive` or `Verified`/`Unverified` column, filter, toggle, or **`Resend Verification Email`** action (despite `Registration Flow` Step 5 stating Admin assists with email issues).
4. **UI Header Typos:** `/admin/manageapplications/` prints **`Appication Type`** and **`Wih Pre-Eval`**; `/admin/manageroles/` prints **`Created ( by Date)`** and **`Updated ( by Date)`**.
5. **Async Counter Flash:** `Registered Applicants: 0` flashes briefly before populating `19`.

## 6. Operational Prerequisites Verified Live (`2026-12-31`)
- **`Manage Schedule` (`/admin/manageschedule/`):** Supports **`1 Day`** and **`Multiple Days`** (`Date`, `Time (From)`, `Time (To)`, `Slots` → `POST /api/schedule/create`). Active future/today slots **must** exist or `Owner → Schedule a Visit` displays an empty time-slot box and blocks `Receiver → Approved`. *(Staging slot `2026-12-31`, `14:00–23:00`, `10` slots added during Track 1.)*
- **Multi-Account Evaluator Assignment (`Add Evaluator`):** Per Admin Function #5, OBPS only auto-assigns roles with **1** account; roles with **2+ accounts** (`Architect`, `Civil/Structural`, `Master Plumber`) require manual assignment via `Admin → Evaluation → ⋮ → Add Evaluator` (`POST /api/admin/reassign/application`). Without them, `Assessor` stays locked!
