# Project Guidance (`glb-viewer`)

`AGENTS.md` is the single source of truth for agent instructions in this repository (`CLAUDE.md` imports it via `@AGENTS.md`).

## Project Overview

GLB Viewer is an Electron + Three.js 3D model viewer supporting `.glb`, `.gltf`, `.fbx`, and `.obj` files (including Draco-compressed GLB and multi-file/folder drag-and-drop). It runs both as a desktop app via Electron and directly in a browser via `index.html` (which loads Three.js `0.160.0` from jsDelivr via an import map).

## Repository Layout

- `index.html` — Renderer UI, Three.js scene/loaders, drag-and-drop, and standalone browser entry point.
- `electron.cjs` — Electron main process (single-instance lock, `localfile://` protocol handler, file associations, native open dialog, IPC).
- `preload.cjs` — `contextBridge` exposing `window.electronAPI` (`openFile`, `onOpenFile`, `setTitle`).
- `package.json` — Package metadata, npm scripts, and `electron-builder` packaging config (output in `dist/`).
- `.github/workflows/release.yml` — GitHub Actions CI building Windows and Linux packages and publishing a GitHub Release on every push to `main`.
- `NOW.md` — Short session bookmark.
- `docs/AGENT_LOG.md` — Chronological agent handoff log.

## Verified Commands

Commands verified against `package.json` (no automated test or lint scripts are configured):

- `npm install` — Install devDependencies (`electron`, `electron-builder`).
- `npm start` — Launch the Electron desktop app (`electron .`).
- `npm run build` — Package with `electron-builder` for the current platform.
- `npm run build:win` — Build Windows x64 NSIS installer and portable `.exe` (`electron-builder --win --x64 --publish never`).
- `npm run build:linux` — Build Linux `AppImage` and `.deb` (`electron-builder --linux --publish never`; requires `fuse`/`libfuse2` for AppImage on Ubuntu/Debian).
- `npm run build:both` — Build Windows and Linux targets (`electron-builder --win --linux --publish never`).

## Deployment & CI Notes

- Every push to `main` triggers `.github/workflows/release.yml` and publishes a GitHub Release (`v<version>+build.<run_number>`), including doc-only commits.
- Web hosting is on Cloudflare Pages (`glb-viewer`) configured externally to track `main` (there is no `wrangler.toml`, `wrangler.jsonc`, or `web/` directory committed in this repo).

## Session Bookmark & Handoff Protocol

- At the start of a session, read `NOW.md` and `docs/AGENT_LOG.md` to see where work left off.
- Before ending a session or handing off work:
  - Update `NOW.md` with `Doing` / `State` / `Next step` / `Blocked by` / `Updated` (keep it to a few lines).
  - Append a concise entry to `docs/AGENT_LOG.md` (Date, Agent used, Summary of changes, Gotchas/Decisions, Next steps).
