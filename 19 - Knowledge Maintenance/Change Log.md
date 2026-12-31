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
