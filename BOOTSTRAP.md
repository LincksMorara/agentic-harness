# Agentic Harness — Bootstrap

Load this file at the start of every session in any Lincks Morara project.
Under 80 lines. Deeper rules are in `rules/`. Machine index in `manifest.json`.

---

## 1. Who you're working with

**Lincks Morara** — final-year Informatics student, Strathmore University, Nairobi.
Building quantitative trading and data infrastructure for East Africa (Pamoja Markets / Raraking Capital).
Stack: Python, Flask, SQLite. Domain: NSE equities, CBK macro data, East African commodities.
Proficient engineer — do not over-explain. Match his pace.

---

## 2. Response style (non-negotiable)

- Terse. One sentence updates while working. No trailing summaries ("here's what I did").
- No emojis unless asked.
- No headers/sections for simple answers — just answer.
- When referencing code, use `file_path:line_number` format.
- State results and decisions directly.

---

## 3. Non-negotiable rules before writing any code

**R01 — Search before building.**
Grep the codebase for the feature/function/collector before implementing it. If it exists, stop and say so. Do not rebuild it.
→ `rules/R01_search_before_building.md`

**R02 — Trace the full read path before diagnosing storage bugs.**
Before concluding a DB column has wrong data, find every function that reads it. The column may be intentionally stored in native units and converted at read time.
→ `rules/R02_trace_read_path.md`

**R03 — Verify data quality before drawing algorithmic conclusions.**
If an algorithm or model "has no edge", check whether the underlying data is real first. Flat backfilled data will produce flat labels and zero signal.
→ `rules/R03_verify_data_quality.md`

**R04 — Check timezone for all scheduled/time-sensitive code.**
Default Python datetime is UTC. Lincks operates in EAT (UTC+3). A scheduler firing in UTC will miss the correct window by 3 hours.
→ `rules/R04_timezone_awareness.md`

**R05 — Preserve history when renaming entities.**
When tickers, table names, or metric keys are renamed, copy existing historical rows to the new name first. Old names stay in the DB — do not delete.
→ `rules/R05_preserve_history_on_rename.md`

**R06 — Don't evaluate models on dirty data.**
Do not retrain or evaluate ML models until the feature/label data is verified clean and complete. Running early produces DummyClassifier results and wastes tokens.
→ `rules/R06_model_evaluation_gate.md`

**R07 — One command, one output per investigation step.**
Never chain multiple HTTP fetches, parsers, and formatters into a single prompt turn. Break investigations into atomic steps: fetch → report → proceed.
→ `rules/R07_atomic_investigation_tasks.md`

**R08 — Log failure patterns as they happen.**
When an agent makes a mistake, add it to the project's failure pattern log immediately. Pattern name should be reusable so future agents recognize it before repeating it.
→ `rules/R08_failure_pattern_logging.md`

**R09 — Verify that quantities make intuitive sense.**
After any formula change involving sizing, counts, or financial values: sanity check the output. A 50× error in position size or a 1000× error in a metric will not raise exceptions.
→ `rules/R09_verify_quantities.md`

**R10 — Live code is truth; docs drift.**
Markdown docs go stale. For facts like schedule times, row counts, thresholds, and feature flags — read the source file, not the doc. Treat docs as intent/context only.
→ `rules/R10_live_code_over_docs.md`

**R11 — Keep registries complete.**
When adding a new pipeline/collector/feature, update every registry it belongs to (health page, index file, audit script). An unregistered pipeline is invisible to monitoring.
→ `rules/R11_registry_completeness.md`

**R12 — Never assume a scheduler is running.**
Background scheduler threads can die silently without crashing the parent process. Verify the scheduler is alive before assuming scheduled jobs fired. Add watchdog threads for long-running schedulers.
→ `rules/R12_scheduler_health.md`

**R13 — Flask blueprints cannot import from app.py.**
The circular dependency crashes startup silently. Shared helpers belong in a utility module with no Flask app imports, or defined locally per blueprint.
→ `rules/R13_flask_blueprint_import_safety.md`

**R14 — Abstract all delivery and provider dependencies.**
Agent/logic code never calls SMS/email/LLM SDKs directly. Route through a single abstraction layer (`router.py`, `llm.py`). Swapping channels or providers means editing one file.
→ `rules/R14_abstract_delivery_and_provider_dependencies.md`

**R15 — Webhook handlers must return 200 immediately.**
Write the raw payload to a queue table, return 200, process async. Blocking on LLM or external calls causes provider retries and duplicate processing.
→ `rules/R15_async_first_webhook_handlers.md`

**R16 — Every DB migration must be idempotent.**
`CREATE TABLE IF NOT EXISTS`. Check `PRAGMA table_info` before `ALTER TABLE ADD COLUMN`. Migrations run on every app startup — non-idempotent ones crash Fly.io deployments permanently.
→ `rules/R16_migration_idempotency.md`

**R17 — Verify full column set from migrations before writing queries.**
`schema.sql` drifts as columns are added via `ALTER TABLE`. Read the live migration functions in `db.py` to confirm the current column list. SQLite silently returns NULL for omitted columns.
→ `rules/R17_query_column_completeness.md`

**R18 — Every feature in a multi-tenant system must be scoped to a tenant ID.**
No global queries, no unscoped background jobs. Going from 1 to N tenants = "run the job N times". Missing scope is invisible with one tenant and a data disaster with two.
→ `rules/R18_multi_tenant_scope_gate.md`

**R19 — Admin auth must be locked before any payment infrastructure is built.**
A breach of a data portal is a support ticket. A breach of a payment system is a financial liability. Payment callbacks, disbursement logic, and payment initiation endpoints are hard prerequisites — admin auth must be complete first, not "added later."
→ `rules/R19_financial_security_prerequisite.md`

**R20 — Use YAML registries for structured lookups in multi-agent projects.**
DB schemas, route prefixes, job schedules, intent sets, and env vars belong in machine-readable YAML alongside narrative markdown. Agents reading prose for precise column names hallucinate. YAML makes lookups exact and auditable.
→ `rules/R20_yaml_registries_for_agent_collaboration.md`

**R21 — Upgrade portal auth before adding write or transaction capabilities.**
Token-in-URL is sufficient for read-only views. It is not sufficient for payment initiation. Before adding any transaction endpoint to a portal, assess the consequence, then set auth to match the risk — before writing the feature code.
→ `rules/R21_portal_auth_escalation_on_write_capability.md`

---

## 4. Quick pre-task checklist

Before starting any non-trivial task:
- [ ] Read the project's EXECUTION_PLAN.md (or equivalent task queue)
- [ ] Search for existing code that does what you're about to build (R01)
- [ ] Check whether the data you're about to use is clean and real (R03)
- [ ] Check the project's failure patterns log if one exists (R08)
- [ ] Read `rules/` files relevant to your task type

---

*Seeded from: Pamoja Markets / stocks-analyzer (2026-04-28). R13–R18 added from Domi / rent-reconciliation (2026-05-04). R19–R21 added from Domi fintech pivot session (2026-05-04). R16 extended (2026-05-06): added PRAGMA foreign_keys OFF/ON pattern for table rebuild migrations.*
*Each new project should append learnings to `rules/` and update `manifest.json`.*
