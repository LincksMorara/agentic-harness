---
id: R10
title: Live Code Is Truth — Docs Drift
severity: MEDIUM
tags: [documentation, configuration, feature-flags, schedules, debugging]
source_project: stocks-analyzer
---

# R10 — Live Code Is Truth; Docs Drift

## Rule
For facts about system behavior (schedule times, thresholds, feature flags, row counts,
live state), read the source file — not the markdown doc. Treat docs as intent and context.
Never assert a live fact you read from a doc without verifying it in the code.

## Why this matters
In stocks-analyzer, FEATURES.md had a daily summary at 16:45 — the scheduler said 16:30.
COLLECTORS.md had a Hass property index row count that was months stale.
EXECUTION_PLAN.md had task 44 marked "NCE deferred" — NCE was actually working.

An agent reading docs and asserting live facts without checking the source will:
- Debug the wrong schedule time
- Give wrong answers about system state to the user
- Skip building something that needs building (or rebuild something that's done)

## What drifts fast
| Fact type | Authoritative source |
|-----------|---------------------|
| Schedule times | scheduler.py / cron config |
| Feature flags / toggles | governance.py / config.py / .env |
| Row counts | direct DB query |
| Collector status (working/broken) | run the collector, check logs |
| Paper trade state | DB query |
| Thresholds and parameters | source file where they're defined |

## What docs are good for
- Understanding WHY a decision was made
- Knowing what a module is supposed to do (intent)
- Historical context and architecture decisions
- Onboarding into a new area of the codebase

## Freshness warning
If a doc hasn't been updated in > 2 weeks, treat every specific number or state claim in it
as potentially stale. Cross-reference before acting on it.

## Pattern to apply
Before asserting any live fact:
1. Read the actual source file
2. If there's a discrepancy with the doc, trust the code
3. Update the doc if it's materially misleading
