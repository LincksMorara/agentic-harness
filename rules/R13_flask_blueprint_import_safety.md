---
id: R13
title: Flask Blueprint Import Safety
severity: HIGH
tags: [flask, blueprints, circular-imports, architecture, app-startup]
source_project: rent-reconciliation
---

# R13 — Flask Blueprint Import Safety

## Rule
Blueprints cannot import helpers from `app.py`. The circular dependency (blueprint registered
inside app.py, which is then imported back by the blueprint) crashes the app at startup with
no useful error message. Any helper shared across blueprints must live in a utility module
that has no Flask app imports — or be defined locally in each blueprint that needs it.

## Why this matters
In rent-reconciliation, `get_current_property(conn)` was defined in `app.py`. Cursor wrote
`from app import get_current_property` inside `messaging_routes.py` and `report_routes.py`.
App crashed at startup. The error surfaces as an `ImportError` or partial import with no
indication of where the cycle is.

## Why this happens
Cursor sees `app.py` as a module like any other and imports from it. It doesn't account for
the fact that blueprints are registered inside `app.py` — so importing `app` from a blueprint
triggers `app.py` to re-execute, which hits the blueprint registration again before the module
has finished loading.

## Correct pattern

**Wrong:**
```python
# messaging_routes.py
from app import get_current_property  # ← circular import
```

**Right — Option A (local copy):**
```python
# messaging_routes.py — define get_current_property locally, no import from app
def get_current_property(conn):
    property_id = session.get('property_id')
    if not property_id:
        return None
    return conn.execute("SELECT * FROM properties WHERE id = ?", (property_id,)).fetchone()
```

**Right — Option B (shared utility module):**
```python
# src/utils.py — no Flask app imports
def get_current_property(conn, session):
    ...

# messaging_routes.py
from src.utils import get_current_property
```

## Diagnosis checklist if app crashes at startup
1. Look for `from app import ...` in any blueprint file
2. Look for `import app` in any file under `src/routes/`
3. Run `python -c "import app"` and read the full traceback — the first file in the cycle is the problem
