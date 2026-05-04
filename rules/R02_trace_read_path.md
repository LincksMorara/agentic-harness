---
id: R02
title: Trace the Full Read Path Before Diagnosing Storage Bugs
severity: HIGH
tags: [database, financial-data, storage, bug-diagnosis]
source_project: stocks-analyzer
---

# R02 — Trace the Full Read Path Before Diagnosing Storage Bugs

## Rule
Before concluding a database column contains wrong data, find every function that reads it.
The column may be intentionally stored in native/raw units and converted at read time.

## Why this matters
In stocks-analyzer, UMEM paper trade had `pnl = -118,204` and `currency = UGX` in the DB.
The agent concluded this was a bug (PNL stored in UGX instead of KES) and made two "fixes":
- Changed paper_trader.py to multiply PNL by fx_to_kes before writing
- Updated the DB row directly to the KES equivalent

Both were wrong. `get_paper_trades()` in database.py already converted to KES at read time
via `pnl / fx_div`. The "fix" introduced a double-conversion: displayed PNL dropped from
-4,122 KES (correct) to -182 KES (wrong). Financial track record corrupted.

## Protocol
Before touching any column storing financial values, counts, or units:

```bash
# 1. Find every function that reads this column
grep -n "column_name\|table_name" database.py

# 2. Check if post-processing (conversion, division, multiplication) is applied at read time
# 3. If yes: raw DB value is intentional — do not "fix" it
```

## The pattern to recognize
`raw_value_in_local_units` stored in DB + `conversion_at_read_time` in get_X() =
**intentional design, not a bug**

## Financial data is especially dangerous
In projects tracking trades, portfolios, or any monetary values:
- Never update a financial row directly without understanding the full read path
- Prefer appending a corrective entry over editing existing rows
- The historical record is the product — treat it as immutable
