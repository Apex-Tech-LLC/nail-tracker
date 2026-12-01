<!-- arch-meta: {"verified_commit": "494a52c", "verified_date": "2026-12-01", "watches": ["src/app", "src/db", "src/domain", "src/features", "docs"]} -->

# Nail Tracker — Architecture Overview

Nail Tracker (`Apex-Tech-LLC/nail-tracker`) is an offline-first, bilingual (English and Vietnamese) pay, commission, tip, and salon-settlement tracker PWA for nail technicians (`README.md`, `package.json`). Built with React 19, Vite, Wouter, Dexie (IndexedDB), Tailwind CSS 4, and Workbox — zero accounts, all data stays on the user's device.

## Document Map

| Document | Scope | Key Paths |
| --- | --- | --- |
| [System Design](SYSTEM-HLD.md) | App shell, Wouter routes, Dexie IndexedDB layer, pure pay/commission/voice domain engine, and feature slices | `src/app/App.tsx`, `src/app/routes.tsx`, `src/db/schema.ts`, `src/domain/commission.ts` |
| [Core Flows](CORE-FLOWS.md) | Turn logging, voice entry & mishearing learning, pay-period reconciliation, and encrypted/JSON/CSV backup & restore | `src/domain/voiceReader.ts`, `src/domain/paycheckCheck.ts`, `src/features/backup/exportJson.ts`, `src/features/backup/importJson.ts` |
| [Data & State](DATA-AND-STATE.md) | Dexie tables, pay-rule history, adjustments, backup schema migration, and bilingual voice dictionaries | `src/db/schema.ts`, `src/db/seed.ts`, `src/features/backup/migrateBackup.ts`, `docs/voice/phrases.json` |

## Quality Gate & Deploy

- **Local gate:** `pnpm gate` runs `oxlint`, `tsc -b`, `vitest run`, and `vite build` (`package.json`).
- **Browser & A11y tests:** Playwright + `@axe-core/playwright` (`playwright.config.ts`).
- **CI / Hosting:** `.github/workflows/ci.yml` and `.github/workflows/deploy.yml` publish to GitHub Pages.
