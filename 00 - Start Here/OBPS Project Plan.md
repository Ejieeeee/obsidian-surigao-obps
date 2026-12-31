---
id: OBPS-MOC-002
title: OBPS Project Plan
type: moc
system: Surigao OBPS
status: active
verification: user-confirmed
confidence: high
tags:
  - surigao-obps
  - plan
  - zero-bloat
created: 2026-12-31
updated: 2026-12-31
---

# OBPS Project Plan

## Objective
Explore and test the **Online Building Permit System (OBPS)** staging site across all participating roles, build a clean sanitized Obsidian knowledge repository synced to GitHub, and produce modular 1080p instructional videos **without expanding local storage footprint**.

## Four-Phase Execution Roadmap
1. **Phase 1 — Vault Initialization *(In Progress)***
   - Separate local-only `Local Accounts Vault` (HRIS populated + 16 blank OBPS slots — no Git).
   - Separate sanitized Git-ready `Surigao OBPS` vault with `.gitignore` blocking secrets & media.
2. **Phase 2 — Reference Ingestion & Live Staging Testing *(Next)***
   - Ingest the unfinished **User Manual** (`SRC-GDOC-001`) and **Purchase Order** (`SRC-GDOC-002`) from Google Docs once URLs are provided.
   - Explore `https://sobpsstaging.poolreno.com/` across public & authenticated screens (self-registering a demo `Representative` account after review).
   - Test end-to-end permit lifecycle across all 16 roles (`Owner`/`Representative` → `Receiver` → 8 technical evaluators → `Inspector`/`Master Plumber` → `Assessor` → `Building Official` → `Admin`).
   - Document any bugs, missing fields, or permission gaps before recording.
3. **Phase 3 — OBPS Obsidian Knowledge Base & GitHub Push**
   - Build canonical module, feature, role, user flow, Mermaid workflow, business rule, data entity, form/report, and QA scenario notes.
   - Wire new GitHub `origin` remote and push clean Markdown vault.
4. **Phase 4 — Zero-Bloat Modular Video Production**
   - Reuse existing `C:\AI Video` toolchain (`.venv-kokoro`, `.venv-media`, `node_modules`, `remotion-studio`) — **0 GB new toolchain install**.
   - Produce **one module/part at a time** at 1080p / 30 fps (matching Surigao HRIS pacing, narration, and privacy standards).
   - After exporting and backing up each part's MP4, **purge raw Playwright captures and temp Remotion copies** before starting the next part.
