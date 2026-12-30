# Charbel Ledger — Rebuild v1.1.0

A local-first personal finance and wealth application. The interface retains the existing Ledger visual language while the underlying data model and calculation engine are rebuilt independently.

## Run

Open `index.html` in a browser, or serve this folder from a static host. The browser bundle is classic JavaScript (no module fetch is required for the app shell); the initial migration seed is loaded as a script only on first launch. The application is designed for iPad Safari and responsive desktop/mobile browsers.

On first launch, `migration-data.js` seeds the local IndexedDB database. Subsequent launches use IndexedDB, with localStorage as a fallback. Export a backup regularly from **Settings → Data management**.

## Visual system

`theme.css` is the single source of truth for palette, typography, spacing, radii, shadows and component sizing. `styles.css` consumes theme tokens. The design now follows a quieter Apple-native visual language: white and charcoal surfaces, a light navigation rail, restrained blue accent, system typography, generous spacing, hairline section dividers, precise financial numerals, subtle translucent navigation and responsive iPad/mobile layouts. Green and red remain reserved for meaningful financial status. Light, dark and system appearance are supported.

## Design refinement in v1.1.0

- Removed the heavy dark navigation frame and replaced it with a light, low-contrast navigation rail on desktop.
- Rebuilt the Overview hierarchy around one prominent net-worth figure, compact supporting metrics and quieter reporting sections.
- Replaced decorative Unicode navigation symbols with consistent inline vector icons.
- Reduced excessive card framing and used hairline separators, more whitespace and clearer typographic hierarchy.
- Refined controls, tables, dialogs, focus states and touch targets.
- Kept the original blue accent and semantic gain/loss colours; updated dark mode to a neutral charcoal palette.

## Main areas

- **Overview** — known net worth, account coverage, unclassified activity and recent activity.
- **Activity** — searchable transactions, manual entry, transfers, editing, soft deletion and historical dates.
- **Accounts** — account creation/editing/archiving, opening balances, dated valuations, statements and reconciliation status.
- **Wealth** — assets, liabilities and dated valuations.
- **Investments** — instruments, holdings, dated prices and purchase/sale workflows.
- **Planning** — financial goals and recurring commitments, kept separate from actual records.
- **Settings** — backup import/export, CSV statement import, categories, classification rules, exchange rates and restore of archived/deleted records.

## Financial model

The model separates institutions, accounts, transactions, transfers, statements, categories, classification rules, assets, liabilities, instruments, holdings, prices, exchange rates, valuations, goals, recurring rules and change history.

All reporting calculations are centralized in `src/engine.js`:

- Account balances use the latest available statement closing checkpoint plus subsequent posted movements.
- Missing balances remain unknown; the engine does not substitute a saved/manual value or zero.
- Manual transactions after the latest checkpoint produce an estimated balance.
- Statement transactions after a checkpoint are included in the roll-forward.
- Transfers do not count as income or expenses. Transfer fees are separate expense movements.
- Investment purchases and sales are investment activity, not consumption or salary income.
- Assets and liabilities use dated valuations.
- Holdings use dated instrument prices.
- Currency conversion requires a dated exchange rate. Original amounts are retained.
- Unreviewed possible duplicate statement rows and pending manual/statement matches are excluded from calculated flows and balance roll-forwards until resolved.
- Classification rules apply only to unlocked, unclassified transactions and do not overwrite manual corrections.

## Migration scope

Source: `ledger-backup-2026-12-30(1).json`.

Imported:
- 13 account mappings (identity/configuration only; old saved balances and manual observations excluded).
- 29 statement records, including source metadata and reported opening/closing values.
- 2,506 statement transactions, preserving original transaction details.

Excluded:
- Existing manual transactions and manual cash movements.
- Old account balances not present in statement records.
- Manual valuations, snapshots and manually maintained wealth records.
- Old category overrides and classification rules.
- Old forecasts and planning assumptions.

Thirty-two transaction rows are marked as possible duplicates. They remain visible and can be confirmed as unique or deleted; they are not silently deduplicated. No old manual data was imported.

## CSV import

Settings accepts the standard Ledger CSV columns:

`date,account,amount,description,currency,balance,category,id`

Account must match an existing account ID or exact account name. Money out is negative and money in positive. A `Closing balance` row records the statement closing balance without creating a transaction. Matching manual entries are held as pending matches until the user confirms reconciliation.

## Tests

See `BUILD-REPORT.md` for the build and validation summary.

Run:

```bash
npm run build
npm test
npm run check
```

The tests cover migration scope, statement-derived balances, post-checkpoint roll-forward, historical manual entries, transfers, currency conversion, holdings valuation, account valuations, statement reconciliation, duplicate safeguards and classification rules.

## Current limitations

- Physical iPad Safari testing has not been performed in this build environment.
- Market prices and exchange rates are entered manually; no live provider integration is included.
- Historical transaction classification starts unclassified. New user-defined rules can classify statement rows; no legacy rules were migrated.
- Investment performance attribution (time-weighted return, money-weighted return, realized/unrealized gain breakdown) is not yet implemented.
- Statement CSV import uses the standard Ledger template; bank-specific PDF/CSV parsers are not included in this first rebuild.
