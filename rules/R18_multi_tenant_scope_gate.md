---
id: R18
title: Multi-Tenant Scope Gate
severity: HIGH
tags: [multi-tenant, architecture, database, agent-design, background-jobs, scaling]
source_project: rent-reconciliation
---

# R18 — Multi-Tenant Scope Gate

## Rule
In any multi-tenant system, every feature, query, scheduled job, and agent action must be
scoped to a tenant/property/org ID. No global queries. No unscoped background jobs.
Going from 1 to N tenants must be "run the job N times" — not a rewrite.

## Why this matters
In rent-reconciliation, Domi started with one property (Mowin Apartments, PROP-45ED445A).
Several early agent jobs were written without `property_id` parameters — they queried the
full `units`, `rent_charges`, and `payments` tables globally. When a second property is
onboarded, every global query starts returning mixed data. Agent briefings and anomaly
detection fire for the wrong property. The fix is a complete audit and rewrite of every
unscoped job — expensive and risky with live tenant data.

## Why this happens
With only one tenant in the system, global queries return the same result as scoped ones.
Cursor sees no failing test, no error, and no visible symptom. The bug is architectural —
it only manifests when a second tenant is added.

## Correct pattern

**Wrong — unscoped job:**
```python
def take_daily_snapshots():
    with get_connection() as conn:
        units = conn.execute("SELECT * FROM units WHERE status='occupied'").fetchall()
        for unit in units:
            _snapshot(conn, unit)
```

**Right — every job is parameterized by property_id:**
```python
def take_daily_snapshots():
    with get_connection() as conn:
        properties = conn.execute("SELECT id FROM properties").fetchall()
    for prop in properties:
        take_daily_snapshots_for_property(prop['id'])

def take_daily_snapshots_for_property(property_id: str):
    with get_connection() as conn:
        units = conn.execute(
            "SELECT * FROM units WHERE property_id = ? AND status = 'occupied'",
            (property_id,)
        ).fetchall()
        for unit in units:
            _snapshot(conn, unit, property_id)
```

## Schema enforcement
Every new table must include `property_id TEXT NOT NULL` (or equivalent tenant scope column).
This is enforced at the DB layer — missing `property_id` is a schema design error, not a
query error.

## Checklist before committing any agent feature
- [ ] Every new table has a `property_id` (or equivalent) column
- [ ] Every background job is parameterized: `job(property_id)`, called once per property
- [ ] No `SELECT * FROM <table>` without `WHERE property_id = ?`
- [ ] Briefings, digests, anomaly alerts, and notifications are all scoped per property
- [ ] Adding property #2 requires zero code changes — only data

## Auth layer enforcement
Multi-tenant scoping is also a security requirement. Any route that returns data must
verify the requesting user has access to the `property_id` in the URL. An unscoped route
that accepts any `property_id` without an ownership check is a data leak.

```python
# Always verify ownership before serving data
row = conn.execute(
    "SELECT 1 FROM property_owners WHERE property_id=? AND owner_id=?",
    (property_id, session['owner_id'])
).fetchone()
if not row:
    abort(403)
```
