<!-- arch-meta: {"verified_commit": "494a52c", "verified_date": "2026-12-01", "watches": ["src/app", "src/db", "src/domain", "src/features", "docs"]} -->

# Nail Tracker — Data & State

## Local Vault Schema

```mermaid
erDiagram
  PAY_RULE ||--o{ TURN_ENTRY : "governs effective date"
  WORK_DAY ||--o{ TURN_ENTRY : contains
  WORK_DAY ||--o| HOURS_RECORD : logs
  PAY_PERIOD ||--o{ ADJUSTMENT : includes
  VOICE_LEARNING ||--o{ MISHEARING_OVERRIDE : adapts
```

## Persistence & Migration Rules

| Store | Purpose | Key Files |
| --- | --- | --- |
| IndexedDB (Dexie) | Authoritative offline store for turns, pay rules, adjustments, hours/days off, and learned voice corrections | `src/db/schema.ts`, `src/db/seed.ts`, `src/features/payRules/payRulesStore.ts`, `src/features/adjustments/adjustmentStore.ts` |
| App Settings | Language (EN/VI), currency/display preferences, reminder settings, and onboarding status | `src/app/settings.ts`, `src/domain/reminders.ts`, `src/features/onboarding/onboardingChoices.ts` |
| Portable Backups | Versioned JSON snapshot format and CSV report exports with deterministic schema migrations | `src/features/backup/backupFormat.ts`, `src/features/backup/migrateBackup.ts`, `src/features/backup/saveBackup.ts`, `src/features/backup/deleteAllData.ts` |
| Voice Corpus Specs | Ground-truth bilingual phrase and mishearing rule catalogs | `docs/voice/phrases.json`, `docs/voice/mishearings.json`, `docs/voice/mishearing-rules.md`, `docs/voice/word-matrix.md` |
