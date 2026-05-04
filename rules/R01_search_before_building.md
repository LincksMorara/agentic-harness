---
id: R01
title: Search Before Building
severity: HIGH
tags: [collectors, functions, features, any-build-task]
source_project: stocks-analyzer
---

# R01 — Search Before Building

## Rule
Before implementing any function, collector, scraper, API endpoint, or feature:
search the existing codebase. If it already exists, stop and report it. Do not rebuild.

## Why this matters
In stocks-analyzer, a CBK sectoral credit collector was built from scratch inside `macro_collector.py`.
A complete standalone module `collectors/cbk_sectoral_credit.py` already existed with its own
scheduler job and API endpoint. The duplicate was only caught when the user noticed the file.
Net contribution: zero. Risk: silent data divergence from two collectors writing slightly different metric names.

## Pre-build checklist
Run these before writing a single line of code:

```bash
# 1. Search by keyword in all source files
grep -ri "<feature_keyword>" ./ --include="*.py" -l

# 2. Search for the data source URL or domain
grep -ri "<url_domain>" ./ --include="*.py"

# 3. Check any registry/index files the project maintains
# e.g. COLLECTORS.md, FEATURES.md, DATA_PIPELINES list

# 4. Check the database for existing metric names
# e.g. SELECT DISTINCT metric FROM macro_data WHERE metric LIKE '%keyword%'
```

If any step returns a hit — stop. Investigate before writing code.

## What to do if it already exists
1. Read the existing implementation
2. Check if it covers the full requirement
3. If yes: mark the task done, move on
4. If partial: extend the existing code, don't create a parallel one

## Residual risk
Passive instructions in docs can be ignored by eager models. The real guard is making
the codebase itself searchable — REGISTRY comments, index files, consistent naming conventions.
