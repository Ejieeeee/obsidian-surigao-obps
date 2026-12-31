---
id: OBPS-SYS-001
title: OBPS Staging Initial Discovery
type: system
system: Surigao OBPS
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - system-overview
  - staging-discovery
sources:
  - SRC-WEB-001
related:
  - "[[Home]]"
  - "[[OBPS Roles Slot Matrix]]"
  - "[[Source Inventory]]"
  - "[[Knowledge Gaps Register]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Staging Initial Discovery (`https://sobpsstaging.poolreno.com/`)

Read-only public inspection completed on **2026-12-31** via browser session (no forms submitted, no accounts created, no data modified).

## 1. Portal Identity & Architecture
- **Page Title:** `OBPS`
- **Header:** `REPUBLIC OF THE PHILIPPINES` / `City Government of Surigao` | `OFFICE OF THE CITY BUILDING OFFICIAL` / `ONE-STOP-SHOP PERMIT APPLICATION SYSTEM`
- **Tagline:** `PULIDO ANG PROSESO, DEKALIDAD ANG SERBISYO.`
- **Production URL Referenced in Legal Policies:** `https://obps.surigaocity.gov.ph/` *(do **not** use for staging tests)*
- **Unified Login Entry Point:** `https://sobpsstaging.poolreno.com/` (no separate public staff/admin login page exposed; `/admin` redirects to `/`, `/staff` and `/login` return SPA `404 Not Found`).
- **SSL & Runtime Health:** Loaded over HTTPS (`200 OK`), zero SSL warnings, zero console errors, zero HTTP `>= 400` network failures during public navigation.

## 2. Verified Public Routes
| Route | Purpose | Key Observations |
| --- | --- | --- |
| `/` | Landing & Unified Sign In | Email/password login, `Forgot password?`, `Register`, `Check Application Status`; badges: `Step-by-step Application`, `100% Online Filing`, `Real-time Tracking` |
| `/register` | Self-Registration | Opens **`PRIVACY POLICY`** modal first (`CANCEL` / `PROCEED`, effective `September 21, 2026`) |
| `/applicationstatus` | Public Application Tracker | Search by application no. or name; table columns: `Application No.`, `Application Name`, `Status`, `Findings`, `Remarks`, `Actions` |
| `/forgotpassword` | Password Reset | Email input + `Send Email` button |
| `/privacy` | Privacy Policy | Effective `September 21, 2026`; lists permit types covered |
| `/termofservice` | Terms of Service | 12 sections for City Government of Surigao / OCBO; references 2FA under Account Responsibility |

*Probed public routes returning SPA `404 Not Found`:* `/login`, `/staff`, `/faq`, `/verify`, `/permits`, `/permit-types`, `/guides`. No public announcements, downloadable forms, or checklists are exposed on the landing page.

## 3. Registration Form Findings (`/register`)
- **`Type of Applicant *` (required radio):** `Representative` *(default)* or `Building Owner`.
- **Common Personal & Account Fields:** `First Name*`, `Middle Name`, `Last Name*`, `Suffix` (`Sr.`, `Jr.`, `I`–`XII`), `Contact No.*` (`+63` prefix), `Gender*` (`Male`/`Female`), `PSN (PhilSys Number)` (`####-####-####-####`), `Email Address*`, `Password*`, `Confirm Password*`.
- **Password Policy:** **Longer than 12 characters**, uppercase, lowercase, number, and special character.
- **When `Representative` is Selected** *(Authorized Representative — Architect or Engineer of record)*:
  - `Type of Representative*` (`Architect` / `Civil Engineer`), `Representative Address*`, `PRC NO.*`, `Validity*`, `PTR NO.*`, `Date Issued*`, `Place Issued*`, `TIN*` (`####-###-###-###`).
  - **Required Upload:** `PRC ID and PTR (recent) with 3 signature specimen*` — **PDF only, max 10 MB**.
- **When `Building Owner` is Selected:**
  - `Status of Residence in Surigao City*` (`Resident` default / `Non-Resident`), `Owner's Address*`, `Country*`, `Province*`, `City*`, `Barangay*`, `Zip Code*`.
  - When `Resident`, `PHILIPPINES`, `SURIGAO DEL NORTE`, and `CITY OF SURIGAO (Capital)` are auto-filled and disabled.
  - **Required Uploads:** None.
- **Email Verification / OTP:** Not mentioned on `/register` itself (only password-reset email on `/forgotpassword` and a 2FA mention in `/termofservice`).

## 4. Permit Types Mentioned in Policy Text
- `/privacy`: `Building`, `Occupancy`, `Demolition`, `Excavation and Embankment Permit`, `Fencing and Temporary Closure and occupancy Permit`.
- `/termofservice`: `Unified Building Permits`, `Ancillary Permits`, `Accessory Permits`, `Certificates of Occupancy`, and related local clearances.

## 5. Early Staging Observations & Minor Inconsistencies
1. **Contact Email Mismatch:** Landing page footer displays the official OCBO domain address, whereas `/privacy` displays a different Gmail-hosted building section contact address.
2. **Footer Branding Inconsistency:** `"Developed by"` caption renders without its developer logo on `/register`, `/applicationstatus`, `/privacy`, and `/termofservice` (logo visible on `/forgotpassword`).
3. **Representative Self-Registration Gate:** Because `Representative` requires PRC, PTR, TIN, and a signed PDF upload (max 10 MB), **demo `Representative` registration requires test/dummy license details & sample PDF** — whereas `Building Owner` requires no file upload.
