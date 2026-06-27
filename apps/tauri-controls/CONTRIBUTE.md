# Contributing to tauri-controls (React package)

This file documents the minimum setup and the verified build/test workflow for `apps/tauri-controls`.

## What this package is

`apps/tauri-controls` is a React library package for Tauri 2 window controls, plus a local Tauri demo app in `src-tauri`.

## Prerequisites

### Required

1. **Bun**
   - Workspace package manager is pinned to `bun@1.0.35` in the root `package.json`.
2. **Rust toolchain (stable)**
   - Needed for `src-tauri` builds (`cargo`, `rustc`).
3. **Tauri CLI (JS side)**
   - Already declared as a dev dependency in this package (`@tauri-apps/cli`).
4. **Windows native build tools** (for Windows contributors)
   - Visual Studio Build Tools (Desktop development with C++)
   - WebView2 runtime (normally present on Windows 11)

### Recommended

1. Keep Bun and Rust updated.
2. Follow official Tauri v2 prerequisites for your OS: https://v2.tauri.app/start/prerequisites/

## Initial setup

From repo root:

1. Install workspace dependencies:
   - `bun install`
2. Move to this package:
   - `cd apps/tauri-controls`

## Build and run

From `apps/tauri-controls`:

1. Build the library output (`dist`):
   - `bun run build`
2. Run frontend dev server only:
   - `bun run dev`
3. Run Tauri desktop demo (frontend + Rust app):
   - `bun run tauri:dev`

From repo root (all workspaces via Turborepo):

1. Build everything:
   - `bun run build`
2. Run dev pipelines:
   - `bun run dev`

## Lint/format and test status

From `apps/tauri-controls`:

1. Lint:
   - `bun run lint`
2. Format:
   - `bun run format`

Current state for this package:

1. There is **no `test` script** in `apps/tauri-controls/package.json`.
2. Existing automated tests in this monorepo are in other packages (notably Svelte).
3. For this package, baseline validation is currently: `build`, `lint`, and a manual `tauri:dev` smoke test.

## Suggested PR validation checklist

1. `bun run build`
2. `bun run lint`
3. `bun run tauri:dev` and verify window controls behavior (minimize, maximize/toggle, close, drag)
4. If API/public behavior changes, update `README.md` and `CHANGELOG.md`

## Known repo notes

1. Some docs in `README.md` still mention old workspace files (for example `pnpm-workspace.yaml`), but the current package manager is Bun.
2. Tauri dependency versions are mixed across app packages (beta/rc). When changing Tauri versions, update related packages consistently.
