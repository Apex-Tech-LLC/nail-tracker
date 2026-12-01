<!-- arch-meta: {"verified_commit": "494a52c", "verified_date": "2026-12-01", "watches": ["src/app", "src/db", "src/domain", "src/features", "docs"]} -->

# Nail Tracker — Core Flows

## 1. Recording a Turn (Tap or Voice) & Updating Salon Balance

```mermaid
sequenceDiagram
  participant Tech as Nail Technician
  participant UI as HomePage / QuickPicks / Voice
  participant Voice as src/domain/voiceReader.ts
  participant Calc as src/domain/commission.ts & totals.ts
  participant DB as Dexie (src/db/schema.ts)

  alt Voice entry
    Tech->>Voice: Speak service + tip (EN or VI)
    Voice->>Voice: Fold text & apply voiceMishearings.ts + voiceLearning.ts
    Voice-->>UI: Pre-filled service price, cash/card tips
  else One-tap entry
    Tech->>UI: Select quick-pick preset (src/domain/quickPicks.ts)
  end
  UI->>DB: Persist turn record locally in IndexedDB
  DB-->>Calc: Recompute active PayPeriodBox & salon owed totals
  Calc-->>Tech: Updated earnings, tips & paycheck check
```

## 2. Paycheck Verification & Backup/Restore

- **Paycheck Check:** `src/domain/paycheckCheck.ts` and `src/domain/statement.ts` reconcile logged turns, adjustments (`src/features/adjustments/adjustmentStore.ts`), and effective pay rules (`src/features/payRules/payRulesStore.ts`) across a pay span (`src/domain/paySpans.ts`) to highlight discrepancies against a salon payout.
- **Backup & Restore:** `src/features/backup/exportJson.ts` and `src/features/backup/exportCsv.ts` export user records; `src/features/backup/importJson.ts` validates and migrates older schemas via `src/features/backup/migrateBackup.ts` before atomic replacement.
