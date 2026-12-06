# Thumbthumb — Project Context

## Overview & Target Platform
- **App:** Thumbthumb — an offline-first comic thumbnailing, sketching, and layout PWA.
- **Primary Device:** iPad + Apple Pencil, installed via iPad Safari ("Add to Home Screen" / standalone Web App).
- **Hosting:** GitHub Pages (`.github.io/thumbthumb/`), zero build step (vanilla HTML/CSS/JS).

## Current File Map
- `index.html` — Currently monolithic (HTML + CSS + JS in one file). *Priority: split into modular files under ~400 lines each.*
- `manifest.json` — PWA manifest (`theme-color: #FFFFFF`, standalone mode).
- `sw.js` — Service worker caching app shell and PDF libraries for true offline Airplane Mode use.

*(Update this section once split into `styles.css`, `storage.js`, `canvas.js`, `pdf.js`, `ui.js`, etc.)*

## Core Features
- Apple Pencil drawing with palm rejection, 2-finger pan/zoom/rotate, 2-finger Undo, 3-finger Redo.
- PDF Import with Center Crop and zoomable crop viewport.
- Page Editor with zoomable crop viewport and Split Spread.
- Book Grid (`renderBookGrid`) with thumbnail previews and page badges.
- Script Search, Quick Page Jump, and 1-Tap Share.
- Local autosave (IndexedDB) + full project backup export (`.json`).

## Non-Negotiable iPad Fixes (Do Not Regress)
1. **Crisp Top Bar:** Solid `#FFFFFF` header backgrounds (no blurred translucency), `theme-color: #FFFFFF`, `.safe-top` padding, and `100dvh` layout.
2. **Page Number Badges:** Hide empty thumbnail `<img>` tags until Blob loads (prevents Safari stacked `alt` text), keep `shrink-0` on cards/spacers/ghost slots, and keep page pills single-line (`whitespace-nowrap`).
3. **Multi-Touch Gestures:** `65px` palm-rejection threshold, Safari multi-touch hijack prevention, `12px` pinch deadzone, `28px` / `420ms` tap window, `pointercancel` cleanup, and empty-stack feedback toasts.
4. **Zoomable Crop Views:** Explicit viewport auto-fit and `− / Fit / +` controls (down to 30% in PDF Import, 10% in Page Editor) with display-scaled drag handles.

## Active Backlog & Audit Priorities
1. Split monolithic `index.html` into separate CSS and JS files without breaking GitHub Pages relative paths or `sw.js` caching.
2. Harden offline storage & `sw.js` (`navigator.storage.persist()`, `QuotaExceededError` handling, cache version bumping, `visibilitychange`/`pagehide` autosave flush).
3. Audit WebKit memory management (`URL.revokeObjectURL()` on grid re-renders, zeroing offscreen PDF canvases after export).
4. Audit touch/crop edge cases (`lostpointercapture`/`window.blur` gesture reset, Retina 2x crop coordinate math, `navigator.share()` gesture timeout).

## AI Collaboration Rules
- Never rewrite or guess code that wasn't provided in this chat.
- Preserve all iPadOS fixes listed above unless explicitly asked to change them.
- For files under ~400 lines, return the complete updated file. For larger files, return targeted drop-in function replacements.