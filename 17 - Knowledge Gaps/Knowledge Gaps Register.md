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
| `OBPS-GAP-001` | Pending Sources | Process Flow & Unfinished Manual (`SRC-GDOC-001`) **ingested**; **Purchase Order** Google Doc (`SRC-GDOC-002`) still pending URL. | Low | Partially Resolved |
| `OBPS-GAP-002` | Pending Credentials | Staging test credentials for Admin, Evaluators, Inspector, Master Plumber, Receiver, Assessor, Building Official, and 5 flowchart roles not yet populated in `Local Accounts Vault`. | High | Open |
| `OBPS-GAP-003` | GitHub Sync Pending | `.obsidian/plugins/git-obsi-sync` mirrored targeting `Ejieeeee/obsidian-surigao-obps` (`.obsidian/` gitignored); pending first open/sync inside Obsidian desktop app. | Medium | Open |
| `OBPS-GAP-004` | Scope Clarification | **`Evaluator — Fire` (`Fire Marshal — FSEC`)** confirmed required for **Building & Occupancy** permits and omitted on **Standalone** permits (`SRC-GDOC-001`). | — | **Resolved** |
| `OBPS-GAP-005` | Workflow Verification | Official swimlane flows documented ([[OBPS Process Flows Reference]]); live authenticated end-to-end execution across roles still pending credentials. | High | Open |
| `OBPS-GAP-006` | Registration Gate | Demo `Representative` self-registration requires PRC/PTR/TIN fields + PDF upload (max 10 MB); `Building Owner` requires no upload. | Medium | Open |
| `OBPS-GAP-007` | Email Verification Gate | **`user-confirmed`:** Applicant self-registration requires a **legitimate verifiable email** — accounts **cannot log in** without clicking the confirmation email. `Admin` can resend confirmation emails (`Registration Flow` Step 5) and create internal roles (`Manage Accounts`). | High | Open |
