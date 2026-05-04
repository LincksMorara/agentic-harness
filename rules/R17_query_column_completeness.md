---
id: R17
title: Query Column Completeness After Migrations
severity: MEDIUM
tags: [database, sqlite, migrations, queries, silent-bugs, schema]
source_project: rent-reconciliation
---

# R17 — Query Column Completeness After Migrations

## Rule
Before writing any query against a table that has received additive migrations, re-read the
current migration function in `db.py` (or equivalent) to confirm the full column set.
Never write a SELECT against a schema snapshot — always read the live migration state.
SQLite does not error when a template variable or route handler references a missing column:
it silently returns NULL, and the bug is invisible until someone looks at the UI.

## Why this matters
In rent-reconciliation, `owner_messages` was extended via multiple migrations to add
`template_body`, `sent_by`, `channel`, and `recipient_count`. Cursor read the original
`schema.sql` (which only had `id, subject, body, message_type, read_at, created_at`) and
wrote queries against that snapshot. Owner portal inbox silently showed blank `sent_by`
badges and missing broadcast template text — no errors, just invisible missing data.

## Why this happens
Cursor reads the schema definition file (often `schema.sql`) once and treats it as ground truth.
It doesn't scan `db.py` for `ALTER TABLE ADD COLUMN` calls that postdate the schema file.
The schema file and the actual DB state diverge every time a migration adds a column.

## The gap to close
```
schema.sql (original)        →  owner_messages: id, subject, body, message_type, read_at
db.py migrate_owner_messages →  + template_body, sent_by, channel, recipient_count
```

Any SELECT written against `schema.sql` is missing 4 columns. SQLite won't tell you.

## Correct approach

Before writing any query against an existing table:
```bash
# 1. Search for all ALTER TABLE calls on that table
grep -n "ALTER TABLE owner_messages" src/database/db.py

# 2. Read the migration function(s) found — not just the schema file
# 3. Build the column list from schema.sql PLUS all additive migrations
```

For tables with complex migration histories, prefer explicit column lists in SELECT:
```sql
-- Wrong (misses migrated columns):
SELECT id, subject, body, message_type, read_at FROM owner_messages

-- Right (confirms all columns from schema + migrations):
SELECT id, subject, body, template_body, message_type, channel,
       recipient_count, sent_by, read_at, created_at FROM owner_messages
```

## When SELECT * is acceptable
Only if you immediately verify in the template/handler that all expected keys are present.
In practice: always use explicit column lists for any table with a migration history.

## Tables most likely to have this problem
Any table documented in CLAUDE.md under "New Columns (additive migrations)" — these are
explicitly called out because they diverge from the schema file.
