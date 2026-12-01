# Agent Log

## 2026-11-30 — Unify agent docs and initialize agent log
- **Agent used:** Antigravity (Gemini 4 Hydrogen)
- **Current project state:** `glb-viewer` v1.0.0 (`electron` ^29.0.0, `electron-builder` ^24.9.0, `three` 0.160.0 via jsDelivr import map in `index.html`). Core codebase consists of `electron.cjs`, `preload.cjs`, `index.html`, `package.json`, `README.md`, and `.github/workflows/release.yml`. Supports `.glb`, `.gltf`, `.fbx`, and `.obj` with multi-file/folder drop and desktop sibling-texture resolution. Latest `main` commit (`13bd524`) recorded user-confirmed browser functional check; desktop runtime coverage remains unconfirmed in `NOW.md`.
- **Summary of changes:**
  - Consolidated `AGENTS.md` as the single source of truth with fact-checked project layout, verified `package.json` commands, CI/release behavior, and `NOW.md` / `docs/AGENT_LOG.md` conventions.
  - Replaced `CLAUDE.md` with `@AGENTS.md` pointer.
  - Created `docs/AGENT_LOG.md` and updated `NOW.md`.
- **Gotchas / Decisions:**
  - Dropped the legacy rule requiring `AGENTS.md` and `CLAUDE.md` to maintain identical contents (and removed the reference to non-existent nested instruction files).
  - Noted that no `wrangler.toml`/`wrangler.jsonc` or `web/` directory exists in the repo; Cloudflare Pages deployment referenced in `NOW.md` is managed externally.
  - Noted that no `test` or `lint` npm scripts exist in `package.json`, and any push to `main` triggers `.github/workflows/release.yml`.
- **Next steps:** Review `chore/unify-agent-docs` diff and merge/push when ready to trigger release/Pages build if desired.

## 2026-11-30 — Supervisor review corrections
- **Agent used:** Claude Opus 5.5 (Supervisor)
- **Summary of changes:**
  - Reverted `NOW.md` to the `main` version so the project bookmark is preserved (supersedes the `NOW.md` update noted above).
- **Gotchas/Decisions:** Applied after owner review; documentation only.
- **Next steps:** Review and merge `chore/unify-agent-docs`.
