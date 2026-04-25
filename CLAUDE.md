# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev      # Start development server
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

No test runner is configured yet.

## Stack

- **Next.js 16.2.4** with App Router (`src/app/`)
- **React 19.2.4**
- **TypeScript**
- **Tailwind CSS v4** — uses `@import "tailwindcss"` and `@theme inline {}` blocks (not `tailwind.config.js`)

## Architecture

This is a fresh Next.js App Router project. All routes live under `src/app/`:

- `layout.tsx` — root layout; sets fonts (Geist Sans/Mono via `next/font/google`) and base body classes
- `page.tsx` — home route (`/`)
- `globals.css` — global styles; Tailwind v4 import and CSS custom properties for light/dark themes

New routes: add a folder under `src/app/` with a `page.tsx`. Shared UI wraps in a `layout.tsx` at the relevant level. API endpoints use `route.ts`.

## Key conventions

- CSS variables for theming (`--background`, `--foreground`) defined in `globals.css` and mapped via `@theme inline`
- Dark mode via `prefers-color-scheme` media query in CSS, not a class toggle
- `src/` directory layout (code lives in `src/`, not at root)
