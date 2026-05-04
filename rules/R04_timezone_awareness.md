---
id: R04
title: Timezone Awareness for Scheduled and Time-Sensitive Code
severity: HIGH
tags: [scheduler, cron, datetime, time-sensitive, data-collection]
source_project: stocks-analyzer
---

# R04 — Timezone Awareness for Scheduled and Time-Sensitive Code

## Rule
Never use naive `datetime.now()`, `date.today()`, or UTC-defaulting libraries for
time-sensitive operations without explicitly handling the project's local timezone.

## Lincks's timezone
**EAT = UTC+3** (East Africa Time, Africa/Nairobi)
NSE trading hours: ~09:00–15:30 EAT
CBK data publishes: typically after 15:00 EAT

## Common failure modes

**1. Scheduler fires at wrong time**
`date.today()` on a system configured in UTC returns yesterday's date at 09:00–12:00 EAT.
A "collect today's prices at 15:35 EAT" job fires against the wrong date key.

Fix:
```python
from datetime import datetime
import pytz
EAT = pytz.timezone('Africa/Nairobi')
today = datetime.now(EAT).date()
```

**2. APScheduler CronTrigger without timezone**
`CronTrigger(hour=15, minute=35)` fires at 15:35 UTC = 18:35 EAT — 3 hours late.

Fix:
```python
from apscheduler.triggers.cron import CronTrigger
import pytz
CronTrigger(hour=15, minute=35, timezone=pytz.timezone('Africa/Nairobi'))
```

**3. "Previous trading day" calculation on Monday**
`date.today() - timedelta(days=1)` on Monday = Sunday (not a trading day).
Must skip weekends when computing "previous trading day".

## Debug checklist
If a scheduled job "didn't fire at the right time" or data shows wrong date:
1. Print `datetime.now()` and `datetime.now(EAT)` — are they 3 hours apart?
2. Check all CronTriggers for explicit `timezone=` parameter
3. Check any `date.today()` calls near schedule logic
