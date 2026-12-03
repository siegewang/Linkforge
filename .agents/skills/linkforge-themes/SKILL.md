---
name: linkforge-themes
description: >-
  Use this skill when adding, modifying, or debugging UI themes in LinkForge,
  updating theme SVG backdrops, adjusting light/dark theme contrast across pages,
  or updating the theme selector and service worker cache.
---

# LinkForge Theme System

LinkForge uses a centralized CSS-variable theme system so every template extending `templates/base.html` inherits the active theme without flash of unstyled content (FOUC).

## Architecture & Key Files

- **Stylesheet**: `static/themes/linkforge-themes.css` — defines `--lf-*` CSS variables on `:root[data-theme="..."], body[data-theme="..."]` and maps LinkForge's actual DOM selectors to those variables.
- **SVG Backdrops**: `static/themes/assets/*-bg.svg` (`aurora-bg.svg`, `dark-spectrum-bg.svg`, `sunset-glass-bg.svg`, `arctic-mist-bg.svg`).
- **Global Loader & Floating Selector**: `templates/base.html`
  - Early `<script>` in `<head>` reads `localStorage.getItem('linkforge_theme')` (default `dark-spectrum`), maps legacy theme IDs, and sets `data-theme` on `<html>` before first paint.
  - Loads `/static/themes/linkforge-themes.css?v=...` after Tailwind CDN.
  - `#theme-selector-widget` (bottom-left) calls `window.setLinkForgeTheme(themeId)`.
- **Settings Selector**: `templates/settings.html` (`#settings-theme-select`) — calls `window.setLinkForgeTheme(this.value)` and stays synced with `localStorage`.
- **Service Worker**: `static/sw.js` — caches static assets; `CACHE_NAME` and `?v=` query strings must be bumped whenever theme CSS or SVGs change.

## Active Theme IDs

1. `aurora-light` — Aurora Light (light frosted glass, `aurora-bg.svg`)
2. `dark-spectrum` — Dark Spectrum (default; deep navy + cyan/violet, `dark-spectrum-bg.svg`)
3. `sunset-glass` — Sunset Glass (amber/coral/plum ink, `sunset-glass-bg.svg`)
4. `minimal-mist` — Minimal Mist (arctic white/blue, `arctic-mist-bg.svg`)
5. `classic-dark` — Classic Dark (original `#04020f` background + `.hex-bg`)

## Real LinkForge DOM Selectors to Target

When adding or adjusting theme rules in `static/themes/linkforge-themes.css`, target the actual classes used in the templates (not generic guesses):

- **Sidebar & Nav**: `aside > div.sticky`, `aside nav a`, `aside nav button[onclick="openAskLibraryModal()"]`, active nav item `aside nav a.bg-zinc-800`, mobile bar `#mobile-bottom-nav`.
- **Homepage (`templates/index.html`)**: `#top-links-container > div` (Most Visited bar), `#top-links-container a`, `.group-section` (bookmark group cards — not `.group-card`), `.group-items-grid a.card-hover` (service tiles), `button[onclick="showAddGroupModal()"]`.
- **All Other Pages**: `main .bg-zinc-900\/30`, `.bg-zinc-900\/40`, `.bg-zinc-900\/50`, `.bg-zinc-900\/60`, `.bg-zinc-950\/60`, `.bg-zinc-950\/80` for panels; `.bg-zinc-900\/80`, `.bg-zinc-900\/90`, `.bg-zinc-900`, `.bg-\[\#0d0e12\]` for inner cards/modals; `main input:not([type="checkbox"]):not([type="radio"]):not([type="range"])`, `textarea`, `select` for inputs.
- **Light Theme Contrast**: Override `.text-white`, `.text-zinc-100`, `.text-zinc-200`, `.text-zinc-300` to `var(--lf-text)` and `.text-zinc-400`, `.text-zinc-500`, `.text-zinc-600` to `var(--lf-muted)`, while preserving `#ffffff` text on solid/gradient action buttons (`bg-gradient-to-*`, `bg-cyan-6*`, `bg-emerald-6*`, `bg-purple-6*`, `bg-rose-6*`, `bg-indigo-6*`).

## Steps to Add or Update a Theme

1. Add any new SVG backdrop to `static/themes/assets/<name>-bg.svg`.
2. Add the `:root[data-theme="<id>"], body[data-theme="<id>"]` variable block (and light-theme contrast selectors if it is a light theme) to `static/themes/linkforge-themes.css`.
3. Add the theme option to:
   - `#theme-menu` and `themeNames` in `templates/base.html`
   - `#settings-theme-select` in `templates/settings.html`
4. Bump the cache-busting version in:
   - `templates/base.html` (`/static/themes/linkforge-themes.css?v=...`)
   - `static/sw.js` (`CACHE_NAME` and `STATIC_ASSETS`)
5. Commit and push changes so LinkForge's updater/container pulls the new assets, then hard-refresh (`Ctrl+F5`) to verify.
