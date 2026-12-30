# Migration report — Ledger rebuild v1.0.0

## Source and scope

- Source file: `ledger-backup-2026-12-30(1).json`
- Migration basis: account mapping plus statement records and statement transactions only.
- No legacy manual financial records were imported.

## Imported records

| Record | Count |
|---|---:|
| Account mappings | 13 |
| Statement records | 29 |
| Statement transaction rows | 2,506 |
| Possible duplicate rows flagged | 32 |

All statement transaction IDs are retained. Account references are normalized to the account mapping. Original descriptions, booking/value dates, details, signed amounts and source statement IDs are preserved.

## Excluded data

- Existing manually entered transactions and manual cash movements.
- Account balances and balance observations held outside statement records.
- Historical manual snapshots and net-worth observations.
- Existing manual asset/liability valuations.
- Old categorization overrides and classification rules.
- Existing budgets, forecasts and planning assumptions.

The account registry is retained as mapping metadata only. Old balance fields, rates, limits, snapshots and other manually maintained values are not copied into the new account records.

## Balance behavior at first launch

Balances are reconstructed only from statement closing balances and subsequent statement transactions. If a statement has no closing balance, the account remains based on its last available closing checkpoint plus later posted movements. If no reliable checkpoint or opening balance exists, the balance is shown as unknown.

The resulting initial overview is intentionally incomplete: eight mapped accounts have no reliable statement-derived current balance. The initial known-value aggregate is **€17,310.35**, but it is not a complete net-worth figure. The dashboard labels it as **known net worth**. Account dates differ, so this aggregate is not a synchronized valuation date.

## Duplicate handling

Thirty-two rows have exact account/date/amount/description duplicate candidates. They are retained in history, visibly flagged and excluded from calculated flows and balance roll-forwards until confirmed as unique. The application does not silently remove source rows.

## Validation

- 14 automated tests pass.
- JavaScript syntax checks pass.
- Theme-token validation passes.
- All 2,506 statement transactions map to a known account.
- No legacy manual transaction source rows appear in the migrated transaction collection.
