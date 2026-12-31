---
id: SRC-GDOC-001
title: SRC-GDOC-001 OBPS Process Flow and Unfinished Manual
type: source-reference
system: Surigao OBPS
status: documented
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - source-reference
  - google-doc
sources:
  - SRC-GDOC-001
related:
  - "[[OBPS Process Flows Reference]]"
  - "[[OBPS Roles Slot Matrix]]"
  - "[[Source Inventory]]"
created: 2026-12-31
updated: 2026-12-31
---

# SRC-GDOC-001 OBPS Process Flow and Unfinished Manual

- **Source ID:** `SRC-GDOC-001`
- **Google Doc UI Link:** [Surigao OCBO - OBPS Process Flow & User Manual](https://docs.google.com/document/d/1D0fqXCg4mCJezx-zhf-aIkRg4e6SbO6Qi55o-OXKlGc/edit)
- **Pages Inspected:** **14 / 14 pages** (exported temporarily to PDF & 4 high-res inline flowchart PNGs, inspected visually, then purged per zero-bloat policy).
- **Developer Attribution (Document Cover):** `Software development team under Mini Clean Business Solutions` (`Infosoft`, `PHILGEPS Platinum Certified`).
- **Linked High-Resolution Drive Flowchart References:**
  - Building Application: https://drive.google.com/file/d/1n7hvOXfxNZyMeeOJjbUkKNHOLAhHASqd/view?usp=sharing
  - Occupancy Application: https://drive.google.com/file/d/19fNzxB9t94OOF_kj3cxcBrYttMIJ9x0F/view?usp=sharing
  - Standalone Application: https://drive.google.com/file/d/1zzfltSoikRDtPzOoNU68PHTF9fQN50hv/view?usp=sharing

## Unfinished User Manual Sections Extracted (Pages 8–14)
1. **Overview:** Scope covering Building Permit & Standalone Permit Applications, Project & Applicant Management, Document Submission & Verification, Inspection Scheduling, Permit Approval, Report Generation, and Permit Release.
2. **Login Page:** Production link reference (`https://obps.surigaocity.gov.ph/` — do **not** use for staging tests), Login, Register, Check Application Status.
3. **Applicant Dashboard (`Building's Single Application`):**
   - Left sidebar: `Application`, `FAQ`.
   - Top-right controls: **`User Guide`** and **`Apply Now`**.
   - **6 Evaluation Legend Statuses:** `Subject for Resubmission`, `Approved`, `Disapproved`, `Not Applicable (N/A)`, `Due or Overdue for evaluators`, `Client is Inactive`.
   - **10 Evaluator's Legend Badges:** `1` `GEODETIC ENGINEER`, `2` `ARCHITECT`, `3` `CIVIL / STRUCTURAL ENGR.`, `4` `SANITARY ENGR.`, `5` `ELECTRICAL ENGR.`, `6` `ELECTRONICS & COMMUNICATIONS ENGR.`, `7` `MECHANICAL ENGR.`, `8` `FIRE MARSHAL`, `9` `INSPECTOR`, `10` `ZONING`.
   - **Table Columns:** `Application No.` (e.g., `26-000019-OBPS`), `Name of Owner`, `Project Location`, `Project Reg. Evaluation`, `Actions` (`Building Checklist`, `Zoning Checklist`, `Recommendation`, `View Status`), `Evaluation` (badges `1`–`10`), `Actions` (`Proceed Application`, `View Application`, `Permit` download).
4. **Project Registration Form (`Apply Now`):**
   - Project & Location: `Project Name/Type *`, `Project Tenure *` (`Permanent`/`Temporary`), `Type of Ownership *` (`Sole Proprietorship`, `Partnership/Corporation`, `Community Association`, `Government`), `Owner's Address *`, `Owner's Mobile Number *`, `Lot No./Blk No./Street *`, `City *`, `Barangay *`, OpenStreetMap `Pin Location`, `Project Cost *`, `Proposed Date of Construction *`, `Proposed Date of Completion *`, `Right Over Land *` (`Owner`/`Lessee`), `Project Nature *` (`New Development`/`Improvement`), `Lot Area *`, `Building Improvements *`, `Existing Land Uses of Project Site *`.
   - Zoning Questions & **Proof of Ownership * (9 options):** `Certified True Copy of Land Title`, `Notarized Deed of Absolute Sale`, `Contract of Lease`, `Contract of Sale`, `Notarized Authority to Construct`, `Community Association`, `City Housing Clearance`, `Ancestral Domain`, `Certificate of Lot purchase (for mausoleum only)`.
   - `Designing Engineer/Architect Information`: `Profession *` (`Architect`/`Civil Engineer`), Name, Address, Mobile, `PRC No.*`, `Validity*`, `PTR No.*`, `Date Issued*`, `Place Issued*`, `TIN*`, PRC/PTR specimen PDF.
   - `Proof of Ownership Validation`: `TCT No.*`, `Name of the Land Owner`, PDF upload, `Type of Ownership Validation *`.
   - **`Building Plan *` (6 Required PDFs):** `Site Development Plans`, `Floor Plans`, `4-Elevations`, `2-Sections`, `Perspective`, `Sketch Plan`.
5. **Proceed Application (4-Step Left Stepper — `Checklist of General Requirements for Building Application`):**
   - Step 1: `Project Registration` (completed check)
   - Step 2: **`Application for Building Permit`** (`Project Title *`, `TIN *`, `For Construction owned by Enterprise`, `Form of Ownership`, `Scope of Work *`, `Use or Occupancy of Building / Structure *`, `Use or Character of Occupancy *`, `Number of Units *`, `Total Floor Area *`, `Full Time Inspector and Supervisor of Construction Works`, Building Owner CTC, `If BUILDING OWNER is also the LOT OWNER` shortcut, `With Consent: Lot Owner` + CTC)
   - Step 3: **`Application for Other Permits`** (`Plumbing Permit *`, `Mechanical Permit *`, `Sanitary Permit *`, `Electrical Permit *` — each permit has its own Save button, plus final `Submit`)
   - Step 4: `Uploads` *(details pending beyond unfinished manual)*
