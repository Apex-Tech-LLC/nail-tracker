<!-- arch-meta: {"verified_commit": "494a52c", "verified_date": "2026-12-01", "watches": ["src/app", "src/db", "src/domain", "src/features", "docs"]} -->

# Nail Tracker — System Design (HLD)

## Layered Client Architecture

```mermaid
flowchart TB
  Shell["App Shell & BottomNav\n(src/app/App.tsx, src/app/routes.tsx,\nsrc/app/BottomNav.tsx)"]
  Features["Feature Slices\nHome | History | Hours | Adjustments\nPayRules | Onboarding | Backup\n(src/features/*)"]
  Domain["Pure Domain Engine\nCommission, PayPeriods, PaycheckCheck,\nTotals, Statement, Taxes, VoiceReader\n(src/domain/*)"]
  DB["Dexie IndexedDB Vault\n(src/db/schema.ts, src/db/seed.ts)"]
  VoiceDict["Voice Mishearing & Phrase Dictionaries\n(docs/voice/phrases.json, docs/voice/mishearings.json)"]

  Shell --> Features
  Features --> Domain
  Features --> DB
  Domain --> VoiceDict
```

## Subsystems

| Subsystem | Responsibility | Key Files |
| --- | --- | --- |
| App Shell & Routing | Wouter navigation, bottom nav, headers, settings, and live "today" clock hook | `src/app/App.tsx`, `src/app/routes.tsx`, `src/app/BottomNav.tsx`, `src/app/navigation.ts`, `src/app/settings.ts`, `src/app/useToday.ts` |
| Pay & Accounting Domain | Commission math, split tips, pay-period spans, paycheck verification, salon owed balance, tax estimates, and statements | `src/domain/commission.ts`, `src/domain/payRules.ts`, `src/domain/payPeriods.ts`, `src/domain/paySpans.ts`, `src/domain/paycheckCheck.ts`, `src/domain/totals.ts`, `src/domain/statement.ts`, `src/domain/taxes.ts`, `src/domain/money.ts` |
| Voice Entry Engine | Parses spoken EN/VI turn entries, folds diacritics, handles phonetic sound-alikes, and learns user-specific mishearings | `src/domain/voiceReader.ts`, `src/domain/voiceMishearings.ts`, `src/domain/voiceLearning.ts`, `src/domain/soundAlike.ts`, `src/domain/textFold.ts` |
| Feature UI Slices | Home dashboard & charts, calendar history & day-off sheets, hours tracking, adjustments, onboarding, and JSON/CSV backup/restore | `src/features/home/HomePage.tsx`, `src/features/history/HistoryPage.tsx`, `src/features/payRules/PayRulesPage.tsx`, `src/features/adjustments/AdjustmentForm.tsx`, `src/features/hours/HoursSheet.tsx`, `src/features/backup/BackupSection.tsx` |
