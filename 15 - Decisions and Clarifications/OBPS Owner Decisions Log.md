---
id: OBPS-DEC-001
title: OBPS Owner Decisions Log
type: decision
system: Surigao OBPS
status: documented
verification: user-confirmed
confidence: high
tags:
  - surigao-obps
  - decision
  - user-confirmed
sources:
  - SRC-WEB-001
  - SRC-GDOC-001
  - SRC-GDOC-002
related:
  - "[[Home]]"
  - "[[OBPS Roles Slot Matrix]]"
  - "[[Knowledge Gaps Register]]"
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Owner Decisions Log

Sanitized log of explicit system, testing, and documentation decisions confirmed by the Surigao OBPS project owner.

| Ref | Date | Decision / Rule | Impact |
| --- | --- | --- | --- |
| `DEC-01` | 2026-12-31 | Maintain **two separate vaults**: sanitized Git-ready `Surigao OBPS` (syncing via Obsidian `git-obsi-sync` to `Ejieeeee/obsidian-surigao-obps`, `.obsidian/` gitignored) and strictly local-only `Local Accounts Vault` (no Git). | Zero credentials or heavy media ever reach GitHub. |
| `DEC-02` | 2026-12-31 | Self-registration on `/register` **requires a legitimate verifiable email** — accounts cannot log in until confirmed. | Demo applicant testing uses verified owner-provided test account(s) rather than synthetic `@example.com` emails. |
| `DEC-03` | 2026-12-31 | Do **not** create staging accounts for **`Officer In Charge`**, **`Chief, Inspection and Enforcement Division`**, or **`Chief, Processing and Evaluation Division`**. | Showcase these 3 roles as pre-configured and **ready for assigning** inside `Manage Roles` / `Manage Accounts` (resolves `OBPS-GAP-009`). |
| `DEC-04` | 2026-12-31 | Use the demo **`Juan Dela Cruz`** (`Owner`) account (stored strictly inside `Local Accounts Vault`) for applying across **all permit application types** (`Building`, `Occupancy`, and `Standalone`). | Single consistent demo persona across upcoming end-to-end walkthroughs and instructional videos. |
| `DEC-05` | 2026-12-31 | Leave observed staging defects/PO discrepancies (`OBPS-GAP-008` HTTP 422, `OBPS-GAP-011` pending PO uploads/wording, SMS count mismatch) untouched and **exclude them from instructional videos**. | Developers are actively fixing them; re-check only after updates land. |
| `DEC-06` | 2026-12-31 | Live testing order: **Building Application (through Permit Issuance)** → **Occupancy Application** (linked to issued Building Permit) → **Standalone / Ancillary Permits** (`Demolition`, `Excavation & Embankment`, `Fencing`, `Temp. Sidewalk Enclosure`). | Ensures an eligible Building Permit exists before testing Occupancy. |
