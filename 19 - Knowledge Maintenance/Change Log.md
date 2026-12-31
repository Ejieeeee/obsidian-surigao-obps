---
id: OBPS-MAINT-003
title: Change Log
type: maintenance
system: Surigao OBPS
status: active
verification: source-confirmed
confidence: high
tags:
  - surigao-obps
  - changelog
created: 2026-12-31
updated: 2026-12-31
---

# Change Log

## 2026-12-31 — Initial Setup
- Created strictly local-only credentials vault at `C:\Obsidian Vault\Local Accounts Vault` (populated HRIS staging accounts + 16 blank OBPS role slots; **no Git repository**).
- Created separate sanitized Git-ready knowledge vault at `C:\Obsidian Vault\Surigao OBPS` with `.gitignore` blocking secrets and heavy video binaries.
- Added root `README.md`, `AGENTS.md`, `Home.md`, `OBPS Project Plan.md`, `OBPS Roles Slot Matrix.md`, `Source Inventory.md`, `Knowledge Gaps Register.md`, `System Memory.md`, `Agent Context.md`, `Extraction Progress.md`, and `Change Log.md`.
- Completed read-only public browser discovery of `https://sobpsstaging.poolreno.com/` and documented verified findings in [[OBPS Staging Initial Discovery]] (unified login, `/register` Representative vs. Building Owner requirements, `/applicationstatus`, policy permit types, and minor footer/contact inconsistencies).
- Gitignored `.obsidian/` and safely mirrored `Surigao HRIS`'s Obsidian `git-obsi-sync` plugin config into `Surigao OBPS` targeting `Ejieeeee/obsidian-surigao-obps` (`lastSyncTime: 0`, zero tokens committed).
- Ingested all 14 pages and 4 high-resolution flowcharts from `SRC-GDOC-001` into [[OBPS Process Flows Reference]] and [[SRC-GDOC-001 OBPS Process Flow and Unfinished Manual]], expanded [[OBPS Roles Slot Matrix]] from 16 to **21 tracked roles**, resolved `OBPS-GAP-004` (`Fire Marshal` required on Building & Occupancy, omitted on Standalone), and logged `OBPS-GAP-007` (legit email verification required for login). Purged temporary PDF/image extracts immediately.
- Ingested full Purchase Order Checklist (`SRC-GDOC-002`, 11 baseline deliverables + Jun–Dec 2026 revision log) into [[SRC-GDOC-002 OBPS Purchase Order Checklist]] and [[OBPS Business Rules Reference]] (16 atomic rules `OBPS-BR-001`..`016`); added `Super Admin` role slot (**22 tracked roles**) and stored staging `Super Admin`/`Admin` credentials strictly inside local-only `Local Accounts Vault`.
- Completed read-only authenticated **`Superadmin`** portal audit across all 18 routes; created [[OBPS Admin and Super Admin Portal]] and [[Observed Routes and UI Architecture]], updated [[OBPS Roles Slot Matrix]] with exact verbatim role names & anonymized 40-account counts (17/20 staff roles populated; 3 empty: `Officer In Charge`, `Chief, Inspection and Enforcement Division`, `Chief, Processing and Evaluation Division`), and logged `HTTP 422` `/api/sig/get`, SMS counter mismatch, missing email-verification UI, and header typos in [[Knowledge Gaps Register]].
- Created [[OBPS Owner Decisions Log]] (`DEC-01`..`04`): saved demo `Juan Dela Cruz` (`Owner`) credentials strictly inside local-only `Local Accounts Vault`, marked the 3 empty roles as **ready for assigning** (resolving `OBPS-GAP-009`), and queued Owner portal testing.
- Completed read-only **`Owner` (`Juan Dela Cruz`)** portal audit across all 6 permit types (`51` demo rows, zero HTTP/console errors); created [[OBPS Applicant and Owner Portal]], updated [[Observed Routes and UI Architecture]], and logged PO revision discrepancies (`OBPS-GAP-011`) & legend inconsistencies (`OBPS-GAP-012`) in [[Knowledge Gaps Register]].
- Logged `DEC-05` & `DEC-06` in [[OBPS Owner Decisions Log]] and executed live **Building Project Registration** submission (**`26-000074-SOBPS`**, `HTTP 200`, 9 PDFs incl. conditional `Sole Proprietorship` Owner ID specimen PDF, auto-assigned to `Pre-Eval Test` & `Zoning Test`) in [[OBPS End-to-End Building Permit Test Log]]; purged all 9 temp demo PDFs.
- Completed **Track 1 — Building Application End-to-End** (`26-000074-SOBPS` Disapproved verification of `OBPS-BR-009` + full happy path **`26-000075-SOBPS` → Building Permit `26-07-00000049-BA`** across all 18 staging accounts, verified selectable in `Occupancy > Apply Now`). Created [[OBPS Pre-Evaluation and Zoning Portal]] (`OBPS-MOD-003`), [[OBPS Evaluation and Inspection Portal]] (`OBPS-MOD-004`), and [[OBPS Receiving Assessment Fire and Issuance Portal]] (`OBPS-MOD-005`). Updated [[OBPS End-to-End Building Permit Test Log]], [[OBPS Admin and Super Admin Portal]], [[Observed Routes and UI Architecture]], [[Home]], [[System Memory]], [[Extraction Progress]], and [[OBPS Roles Slot Matrix]].
- Completed **Track 2 (`Occupancy 26-00052-SOBPS`, linked to `26-07-00000049-BA`)** through `Receiver → Schedule a Visit` (logged `OBPS-GAP-013`: `404` missing trailing `/occupancy`, duplicate `26-00051`, `/occupancy/bulk/` redirect, unmarked contractor `422`s) and **Track 3 (all 4 Standalone permits: `Demolition`, `Excavation`, `Fencing`, `Temp. Sidewalk` — 4/4 ISSUED)** confirming **`Fire Marshal` omission (`OBPS-GAP-004`)** and **`time_from` cutoff rule (`OBPS-GAP-014`)**. Created [[OBPS End-to-End Occupancy and Standalone Test Log]] (`OBPS-QA-002`) and [[OBPS Instructional Video Master Plan]] (`OBPS-PLAN-002`); added sanitized OCR Architectural Plan self-signing box specs to [[OBPS Applicant and Owner Portal]]; updated [[Observed Routes and UI Architecture]], [[Knowledge Gaps Register]], [[Home]], [[System Memory]], and [[Extraction Progress]].
- Verified GitHub push to `Ejieeeee/obsidian-surigao-obps` (`origin/main` clean, `0` `.obsidian`/secrets). Advanced **Occupancy `26-00052-SOBPS`** past Visit booking (non-blocking `404` dismissed) through **`Receiver → Approved`** (`Claim Stub` live), then captured two blocking backend **`HTTP 500`** errors on `Assessor` (`ComputationSheetController.php:2880` & `:281`) and updated [[OBPS End-to-End Occupancy and Standalone Test Log]], [[Knowledge Gaps Register]], [[Observed Routes and UI Architecture]], [[Home]], [[System Memory]], and [[Extraction Progress]].
