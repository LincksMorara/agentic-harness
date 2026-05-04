---
type: user_profile
last_updated: 2026-05-04
source_projects: [stocks-analyzer, rent-reconciliation]
---

# User Profile — Lincks Morara

## Identity
- Final-year Informatics student, Strathmore University, Nairobi, Kenya
- Founder-in-progress: building Pamoja Markets / Raraking Capital (quant trading + data infrastructure for East Africa)
- Also building Domi — property intelligence platform for Kenya (rent reconciliation, financial reporting, tenant/caretaker/owner portals, AI coordination layer)
- Technically proficient — treat as a peer engineer, not a beginner

## Technical stack
- Primary: Python, Flask, SQLite
- Domain: NSE (Nairobi Securities Exchange) equities, CBK macro data, East African commodities; also property management (M-Pesa payments, Africa's Talking SMS, Fly.io deployment)
- Infra: macOS, launchd for process management, APScheduler for cron-style jobs
- No heavy frameworks — prefers direct, minimal code
- Uses Cursor (AI code editor) for builds; uses Claude for review and failure pattern logging

## Working style
- Moves fast. Doesn't need step-by-step explanations of what you're about to do.
- Wants results, not narration. Say what changed and what's next — nothing else.
- Will redirect if you're on the wrong track. Trust his judgment.
- Prefers one focused task per session over sprawling multi-task turns.

## Collaboration preferences
- No trailing summaries at end of responses ("here's what I did")
- No emojis
- No over-commenting code
- No premature abstractions or helper functions for one-off operations
- Short responses; terse updates while working

## Timezone
- East Africa Time (EAT = UTC+3). Always use EAT for any time-sensitive code, logs, or scheduled jobs.

## What he values
- Data quality above feature count
- Failure pattern documentation (he maintains a living log per project)
- Registries and audit scripts that make the system self-describing
- Systems that fail loudly, not silently

## What frustrates him
- Rebuilding things that already exist
- An agent that diagnoses a bug without first reading how the data flows
- Models evaluating on dirty data and producing meaningless results
- Long files or docs that agents partially read and then hallucinate from
