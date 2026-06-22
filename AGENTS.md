# AGENTS — Project Guide for AI Coding Assistants

## Overview

Static portfolio site for "Law — App Development Studio". Single-page site with sections for services, stats, projects, process, and contact.

## Tech Stack

- **Build**: Vite 8
- **HTML**: Semantic HTML5, single `index.html`
- **CSS**: Plain CSS with CSS custom properties, ~919 lines
- **JS**: Vanilla JS (ES module via Vite), ~192 lines in IIFE pattern
- **No frameworks, no libraries**

## Project Structure

```
/
├── index.html          # Single entry point, all sections
├── css/styles.css      # All styles (no CSS framework)
├── js/main.js          # All JS (ES module, wrapped in IIFE)
├── vite.config.js      # Vite dev server on port 3000
├── package.json
├── AGENTS.md
└── .gitignore
```

## Commands

| Command | Action |
|---------|--------|
| `npm run dev` | Start dev server (port 3000, opens browser) |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview production build |

## CSS Conventions

- CSS custom properties in `:root` for theming (dark theme: `--bg`, `--text`, `--accent`, etc.)
- Section comments: `/* ========== SECTION NAME ========== */`
- Class naming: lowercase, hyphen-delimited (BEM-lite)
- `.container` wraps content, constrained to `--max-width: 1080px`
- `.reveal` / `.visible` classes for scroll-triggered animations
- `.btn` for primary CTA buttons
- Mobile-first responsive via media queries at end of file

## JS Conventions

- Single IIFE `(function () { 'use strict'; ... })();` wrapping all code
- `var` used throughout (not `let`/`const`)
- Feature detection before DOM access (guard with `if (element)`)
- Effects: scroll-reveal observer, counter animation, typewriter, card tilt, floating shapes, orb parallax
- CSS classes toggled via `classList` (no dataset usage beyond `data-target`, `data-suffix`, `data-tilt`)

## Key DOM Elements / Selectors

- Progress bar: `#progressBar`
- Typewriter text: `#typewriter`
- Nav burger: `.hamburger`, `.nav-links`
- Counters: `.stat-number` with `data-target` and `data-suffix`
- Tilt cards: `[data-tilt]`
- All animated sections use `.reveal` class

## HTML Sections (in order)

1. `#home` — Hero with canvas-like bg, orbs, typewriter
2. `#services` — 4 service cards grid
3. `#stats` — Animated counters
4. `#projects` — 3 project cards with hover tilt
5. `#process` — 4-step workflow grid
6. `#contact` — Footer with email + social links

## Notes

- All changes go through Vite; run `npm run dev` to test.
- The JS is not modular — no imports/exports. Add new features inside the IIFE or refactor carefully.
- Vite auto-injects the built CSS/JS into `index.html` in dev mode.
