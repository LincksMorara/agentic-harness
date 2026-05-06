---
id: R16
title: Migration Idempotency
severity: HIGH
tags: [database, migrations, sqlite, deployment, startup, fly-io]
source_project: rent-reconciliation
---

# R16 — Migration Idempotency

## Rule
Every database migration function must be safe to run on every application startup.
Use `CREATE TABLE IF NOT EXISTS` for new tables. For new columns, check `PRAGMA table_info`
before issuing `ALTER TABLE ADD COLUMN` — skip if the column already exists.
Non-idempotent migrations crash the app on second startup and block all deployments.

## Why this matters
In rent-reconciliation, migrations run automatically inside `app.py` on every startup
(required for Fly.io, where there's no separate migration step). A `CREATE TABLE caretakers`
without `IF NOT EXISTS` crashed the app on the second deploy with "table already exists".
In Fly.io's auto-stop/wake deployment model, this means the machine wakes up to a request,
tries to start, fails the migration, and serves a 500 — permanently, until manually fixed.

## Why this happens
Cursor writes migrations the way you'd write a one-time schema script — clean, idiomatic SQL.
It doesn't model the fact that the function runs again on every process start.

## Correct pattern

**New table:**
```python
conn.execute("""
    CREATE TABLE IF NOT EXISTS caretakers (
        id TEXT PRIMARY KEY,
        property_id TEXT NOT NULL,
        name TEXT NOT NULL,
        password_hash TEXT,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
""")
```

**New column:**
```python
def migrate_add_language_preference():
    with get_connection() as conn:
        cols = [r[1] for r in conn.execute("PRAGMA table_info(tenants)").fetchall()]
        if 'language_preference' not in cols:
            conn.execute("ALTER TABLE tenants ADD COLUMN language_preference TEXT")
```

**New index:**
```python
conn.execute("CREATE INDEX IF NOT EXISTS idx_inbound_processed ON inbound_messages(processed_at)")
```

## Checklist before committing any migration
- [ ] Every `CREATE TABLE` has `IF NOT EXISTS`
- [ ] Every `ALTER TABLE ADD COLUMN` is guarded by a `PRAGMA table_info` check
- [ ] Every `CREATE INDEX` has `IF NOT EXISTS`
- [ ] No `DROP TABLE` or `DROP COLUMN` without explicit user instruction
- [ ] The function can be called 100 times on the same DB with no change after the first call

## What to do instead of DROP/RECREATE
Never drop and recreate a table to add a column. Add columns additively.
If a column needs to be removed, leave it in the schema (SQLite doesn't support DROP COLUMN
in older versions anyway) and stop selecting it in queries.

## Special case: table rebuild when you must restructure

If you genuinely need to restructure a table (change a column constraint, add NOT NULL, etc.),
the SQLite pattern is: CREATE new table → INSERT INTO new SELECT FROM old → DROP old → RENAME new.

**Critical:** `get_connection()` enables `PRAGMA foreign_keys = ON`. The `INSERT INTO new SELECT FROM old`
step will fail with `FOREIGN KEY constraint failed` if any row has an orphaned FK reference (common in dev DBs).
Wrap the entire rebuild block:

```python
conn.execute("PRAGMA foreign_keys = OFF")
conn.execute("DROP VIEW IF EXISTS dependent_view")  # drop any views that depend on the table
# ... CREATE TABLE new, INSERT INTO new SELECT FROM old, DROP TABLE old, ALTER TABLE new RENAME ...
conn.execute("PRAGMA foreign_keys = ON")
# Recreate any views you dropped
```

This is only for genuine structural rebuilds. The standard answer is still: add columns additively.
