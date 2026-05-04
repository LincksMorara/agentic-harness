---
id: R09
title: Verify That Quantities Make Intuitive Sense
severity: HIGH
tags: [financial-data, position-sizing, formulas, calculations, sanity-check]
source_project: stocks-analyzer
---

# R09 — Verify That Quantities Make Intuitive Sense

## Rule
After any formula change involving sizing, counts, rates, or financial values:
compute the output for a concrete example and check it makes intuitive sense.
A 50× error will not raise an exception.

## Why this matters
In stocks-analyzer, the paper trader's ATR-based position sizer used:
`denom = atr_used * entry_price`
where `atr_used` was already in price units (KES/share).

This silently squared the price in the denominator: `0.02 * price²` instead of `0.02 * price`.
Positions were 50–70× too small (< 1K KES per trade on a 250K portfolio).
The bot was running, opening positions, and logging trades — but effectively doing nothing.
No assertion caught it. The bug lived for weeks.

## Sanity check protocol for financial formulas
After implementing any quantity/size/rate calculation:

```python
# Plug in concrete numbers and check the output
# Example: position sizing
risk_kes = 5000          # 2% of 250K portfolio
atr = 1.50               # 1.50 KES per share ATR
entry_price = 35.0       # KES

# Correct formula
qty = risk_kes / atr     # = 3,333 shares → 116,666 KES notional (~46% of portfolio) ✓

# Wrong formula (squared price)
qty = risk_kes / (atr * entry_price)  # = 95 shares → 3,333 KES notional (~1.3%) ✗
```

**Expected range for a 10% position in a 250K portfolio: ~23,000–27,000 KES notional.**
If your formula produces < 5K or > 100K, something is wrong.

## General sanity check questions
- Is the result in the right order of magnitude?
- Does it pass the "does this make business sense" test?
- If the result is a percentage, is it between 0% and 100%?
- If the result is a count, is it non-negative and non-astronomically large?

## Apply this rule any time you touch
- Position sizing / quantity calculations
- Rate calculations (interest, return, spread)
- Conversion formulas (currency, unit changes)
- Aggregations that feed into decisions (averages, sums used as thresholds)
