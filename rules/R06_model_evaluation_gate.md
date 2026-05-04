---
id: R06
title: Model Evaluation Gate — Don't Evaluate on Dirty Data
severity: HIGH
tags: [ml, retraining, evaluation, backtest, signals]
source_project: stocks-analyzer
---

# R06 — Model Evaluation Gate

## Rule
Do not retrain, re-evaluate, or draw conclusions about an ML model until:
1. The feature data is verified real (not synthetic/backfilled)
2. The label data has meaningful distribution (not single-class)
3. The evaluation period contains enough live data to be representative

## Why this matters
In stocks-analyzer, the signal engine was evaluated against labels computed from flat
backfilled prices. All forward returns fell below the cost threshold → every label was
class 0 → DummyClassifier (predict majority class) regardless of any model changes.
Running retraining loops in this state wastes compute and produces no signal about
whether the model is good or bad.

## Pre-retraining gate (run these checks first)

```python
# 1. Label distribution
SELECT label, COUNT(*) FROM labels GROUP BY label;
# If one class > 95% of total: STOP. Data is broken.

# 2. Feature completeness  
SELECT COUNT(*) FROM training_features WHERE close IS NULL OR close = 0;
# Nulls or zeros in price features = backfill contamination.

# 3. Minimum real data period
# How many rows exist AFTER the known backfill cutoff date?
SELECT COUNT(*) FROM training_features WHERE date > '2026-04-13';
# Need at least ~60 rows (3 months of daily NSE data) for meaningful training.
```

## If the gate fails
- Do not retrain
- Document the blocker: "ML retrain blocked until [specific data source] has real data"
- Set a date to re-check
- The blocker is a data task, not an ML task

## Corollary: evaluation period matters
Even with real data, evaluating a mean-reversion signal on a trending market (or vice versa)
gives misleading results. Note the market regime when interpreting backtest results.
