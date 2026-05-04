---
id: R05
title: Preserve History When Renaming Entities
severity: MEDIUM
tags: [database, tickers, metrics, renaming, data-continuity]
source_project: stocks-analyzer
---

# R05 — Preserve History When Renaming Entities

## Rule
When renaming tickers, metric keys, table columns, or any entity with historical records:
copy the existing rows to the new name first. Keep the old name — do not delete it.

## Why this matters
In stocks-analyzer, NSE tickers were renamed (CGEN→CG, EQTY→EQT, IMH→I&M, TPSE→TPS).
If history wasn't copied, the new ticker would appear to have no price history,
signals would have no training data, and any backtest would start from rename date.
The old tickers remain in the DB as "dead" entries — they anchor legacy references.

## Protocol for renaming a metric/ticker/key

```sql
-- 1. Copy rows to new name
INSERT INTO prices (date, ticker, open, high, low, close, volume, trades)
SELECT date, 'NEW_TICKER', open, high, low, close, volume, trades
FROM prices WHERE ticker = 'OLD_TICKER';

-- 2. Verify count matches
SELECT COUNT(*) FROM prices WHERE ticker IN ('OLD_TICKER', 'NEW_TICKER');

-- 3. Do NOT delete OLD_TICKER rows
```

## For metric keys in time-series tables
Same pattern — copy rows with new metric name, keep old metric name rows intact.

## Code references to update after a rename
- Any hardcoded ticker/metric strings in collectors, signals, schedulers
- Any UI labels or charts that reference the old name
- Any FEATURES.md, COLLECTORS.md, or registry docs
- Do NOT update the database's historical rows — those stay as copied

## What "don't delete" means
Old names stay as orphaned rows. They don't cause errors. They serve as:
- A breadcrumb that the rename happened
- An anchor for any external reference that wasn't updated
- A safety net if the rename needs to be reversed
