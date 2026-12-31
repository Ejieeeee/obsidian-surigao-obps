# Surigao OBPS — Obsidian Knowledge Vault

Sanitized, Git-ready persistent knowledge base and modular instructional video plan for the **Surigao City Online Building Permit System (OBPS)**.

> [!important] Security Boundary
> This vault is designed to sync to GitHub. **Never** place emails, passwords, `.p12` passphrases, API keys, tokens, or real applicant/staff personal information inside this repository. All staging test credentials belong strictly inside the local-only `C:\Obsidian Vault\Local Accounts Vault` (which has no Git remote).

## Folder Layout
- `00 - Start Here/` — Home dashboard and project plan
- `01 - System Overview/` — Live staging discovery & system overview
- `04 - User Roles and Permissions/` — Sanitized 16-role matrix
- `16 - Source References/` — Staging site & pending Google Docs references
- `17 - Knowledge Gaps/` — Open questions, missing credentials, and blockers
- `18 - AI Memory/` — Persistent onboarding context for future AI agents
- `19 - Knowledge Maintenance/` — Extraction progress and change log

## Zero-Bloat Video Storage Policy
- Reuse existing toolchain in `C:\AI Video` (`.venv-kokoro`, `.venv-media`, `node_modules`, `remotion-studio`) — **0 GB extra tooling installed**.
- Record, render, and export **one module/part at a time**; purge raw Playwright captures and temporary copies before starting the next part.
- Never commit `.mp4`, `.webm`, `.wav`, or raw screenshots to GitHub (enforced via `.gitignore`).

## GitHub Remote Setup
Once you create an empty GitHub repository for `Surigao OBPS`:
```powershell
git -C "C:\Obsidian Vault\Surigao OBPS" remote add origin <YOUR_NEW_GITHUB_REPO_URL>
git -C "C:\Obsidian Vault\Surigao OBPS" push -u origin main
```
