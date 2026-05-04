---
id: R12
title: Never Assume a Scheduler Is Running
severity: HIGH
tags: [scheduler, cron, apscheduler, background-jobs, health-monitoring]
source_project: stocks-analyzer
---

# R12 — Never Assume a Scheduler Is Running

## Rule
Background scheduler threads can die silently without crashing the parent process.
Never assume scheduled jobs fired just because the process is alive.
Always add a watchdog or health check for long-running schedulers.

## Why this matters
In stocks-analyzer, APScheduler's background thread died silently on 2026-04-17 after
macOS woke from sleep with a 2.5-hour clock jump. Flask kept serving HTTP requests normally —
launchd didn't restart because the process didn't crash. No scheduled jobs fired for 4 days.
Signal engine, data collectors, and paper trader were all dead. Invisible without explicit monitoring.

## Why this happens
`BackgroundScheduler` runs in a daemon thread. If the thread dies (any unhandled exception,
clock jump, or OS signal during sleep), it exits silently. The parent process has no idea.

## Mitigation pattern: watchdog thread

```python
import threading
import logging

def _scheduler_watchdog(scheduler, start_fn, interval_seconds=300):
    """Restarts scheduler if it dies silently."""
    def _watch():
        while True:
            time.sleep(interval_seconds)
            if not scheduler.running:
                logging.warning("scheduler_watchdog: scheduler dead — restarting")
                try:
                    start_fn()
                except Exception as e:
                    logging.error(f"scheduler_watchdog: restart failed: {e}")
    t = threading.Thread(target=_watch, daemon=True)
    t.start()
```

Start the watchdog inside `start_scheduler()` so it re-fires on every app restart.

## Missed cron window problem
APScheduler's CronTrigger does not backfill missed windows. If the process was down at
15:35 EAT, that trigger is permanently missed — the next fire is tomorrow.
Solution: implement startup catchup logic that checks each job's last run time against
its expected frequency and fires it if overdue.

## Debug checklist if "data looks stale"
1. Check scheduler.running in the running process
2. Check scheduler logs for "missed by X seconds" — indicates the thread was briefly dead
3. Check last_run timestamps for all jobs — compare to expected cadence
4. Check for macOS sleep/wake events around the time data went stale
