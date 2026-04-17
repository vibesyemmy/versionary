# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Versionary is a **Figma plugin** for structured version management of design files. It runs inside Figma's plugin sandbox and uses the Figma Plugin API to snapshot and restore document states.

## Commands

```bash
npm install        # Install dependencies
npm run build      # Production build → dist/
npm run dev        # Development build with watch mode
```

There are no tests configured (`npm test` exits with an error).

To load the plugin in Figma: Plugins → Development → Import plugin from manifest → select `manifest.json`.

## Architecture

The plugin has **two separate execution contexts** that cannot share code directly and communicate only via `postMessage`:

### 1. Plugin Sandbox (`src/code.ts`)
Runs in Figma's sandboxed environment with access to the Figma API (`figma.*`). This is the only context with access to:
- `figma.clientStorage` — persistent key/value store (used to persist all version data under the key `"versions"`)
- `figma.root` / document tree
- `figma.currentUser`, `figma.fileKey`

Message handler (`figma.ui.onmessage`) responds to three message types: `create-version`, `switch-version`, `get-versions`.

### 2. UI iframe (`src/ui.tsx` → React app)
Runs as a normal browser context inside an iframe. Communicates with the sandbox via:
```ts
parent.postMessage({ pluginMessage: { type: '...' } }, '*')  // UI → sandbox
window.onmessage  // sandbox → UI (receives { pluginMessage: ... })
```

### Build Pipeline
Webpack produces two outputs in `dist/`:
- `dist/code.js` — bundled sandbox script (entry: `src/code.ts`)
- `dist/ui.html` — self-contained HTML with all UI JS **inlined** via `InlineChunkHtmlPlugin` (entry: `src/ui.tsx`)

The manifest points to both: `"main": "dist/code.js"`, `"ui": "dist/ui.html"`.

### Type System (`src/types/version.ts`)
Canonical types shared across the UI codebase:
- `VersionData` — form input (name, sprint, tags, description)
- `StoredVersion extends VersionData` — persisted record (adds id, timestamp, user, fileKey, documentState)
- `VersionPreview` / `ModifiedLayer` — diff summary shown before creating a version

Note: `src/code.ts` defines its own local `VersionData`/`StoredVersion` interfaces (not imported from `src/types/`). These should be consolidated.

### Component Structure
- `src/components/App.tsx` — root component; owns version list state and form toggle. Contains inline styles and duplicates some type definitions from `src/types/version.ts`.
- `src/components/version-creation/VersionModal.tsx` — modal form with validation, keyboard shortcuts (Escape to close, Cmd/Ctrl+Enter to submit), and preview loading.
- `src/components/version-creation/PreviewSection.tsx` — renders the diff summary (modified/added/deleted layers). Preview data is currently mocked.

### Validation (`src/utils/validation.ts`)
- `validateVersionData` — validates name (required, ≤50 chars, unique), sprint (≤20 chars), tags (≤10), description (required, ≤500 chars)
- `isValidTag` — alphanumeric + hyphens/underscores, 1–20 chars
- `formatTag` — lowercases and strips invalid characters before adding

## Key Constraints

- **No network access**: `manifest.json` sets `"allowedDomains": ["none"]`. All data persists only via `figma.clientStorage`.
- **Version switching is not yet implemented**: `applyDocumentState()` in `code.ts` currently just shows a "coming soon" notification.
- **Preview data is mocked**: `VersionModal.tsx` loads hardcoded mock layers instead of real Figma document diff.
- **TypeScript is strict**: `noImplicitAny`, `noUnusedLocals`, `noUnusedParameters` are all enabled. The compiler runs with `transpileOnly: false` so type errors will fail the build.
