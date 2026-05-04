---
id: R03
title: Verify Data Quality Before Drawing Algorithmic Conclusions
severity: HIGH
tags: [ml, signals, backtesting, data-ingestion, evaluation]
source_project: stocks-analyzer
---

# R03 — Verify Data Quality Before Drawing Algorithmic Conclusions

## Rule
Before concluding that an algorithm, signal, or model "has no edge" or "doesn't work":
verify that the underlying data is real, live, and not backfilled/flat.

## Why this matters
In stocks-analyzer, a full signal quality audit concluded the engine had "zero edge".
The conclusion was wrong. All return labels were computed against flat backfilled prices
(pre-April 2026 NSE data). Every 5-day return fell below the cost threshold → single class
→ DummyClassifier regardless of features. The algorithm was fine. The data was broken.

The bot was paused and tasks were queued to fix a non-existent signal problem.

## Pre-evaluation checklist
Before running any backtest, ML training, or signal quality evaluation:

1. **Check for flat data:** Plot or sample the price series. Backfilled data has repeating values.
   ```sql
   SELECT date, close FROM prices WHERE ticker='X' ORDER BY date DESC LIMIT 20;
   ```

2. **Check label distribution:** If all labels are the same class, the data is broken — not the model.
   ```sql
   SELECT label, COUNT(*) FROM labels GROUP BY label;
   ```

3. **Check row count vs date range:** 100 rows over 2 years of daily data suggests sparse/missing data.

4. **Check data provenance:** Is this real collected data or a synthetic/placeholder backfill?

## What to do if data is broken
- Stop. Do not retrain. Do not conclude the algorithm has no edge.
- Fix the data source first.
- Document the dependency: "Do not evaluate X until data source Y is resolved."
- Set a re-evaluation date when real data will exist.

## Corollary: row count ≠ data quality
A table with 1,000 rows of flat or synthetic data is worse than 100 rows of real data.
Always inspect values, not just counts.
