---
id: R20
title: Use YAML Registries for Structured Lookups in Multi-Agent Codebases
severity: HIGH
tags: [registry, schema, routes, multi-agent, documentation, agent-design, collaboration]
source_project: rent-reconciliation
---

# R20 — YAML Registries for Structured Lookups in Multi-Agent Codebases

## Rule
In any project where multiple AI agents work simultaneously or sequentially, structured data that agents need to read precisely (DB schemas, route prefixes, job schedules, intent sets, environment variables) belongs in machine-readable YAML files — not embedded in prose markdown. Narrative, reasoning, and business rules belong in markdown. Facts that must be exact belong in YAML.

## Why this matters
In rent-reconciliation, CLAUDE.md grew to 400+ lines of dense mixed-format content. Agents reading it for precise facts (column names, route prefixes, variable names) had to extract them from prose. The failure modes:
- Agent writes a query omitting columns that were added in later migrations (covered by R17) — because the migration-added columns were described in a paragraph, not a column list
- Agent creates a route at `/inbound/sms` not knowing it conflicts with a planned route
- Agent invents an environment variable name slightly different from the actual one
- Two agents working simultaneously make inconsistent assumptions about the same table

YAML registries solve this by making structured data a precise, auditable lookup — not a reading comprehension exercise.

## What belongs in YAML vs markdown

**YAML (precise, structured, enumerable):**
- Database tables: columns, types, constraints, which migration adds each
- Routes: blueprint names, URL prefixes, auth mechanisms, file locations
- Scheduled jobs: function name, trigger, what it owns
- Intent classification set: intent names, roles, examples, actions
- Environment variables: names, types, required/optional, default values

**Markdown (narrative, reasoning, context):**
- Architecture decisions and why they were made
- Business rules and language requirements
- Code patterns and conventions
- Warning notes and failure modes
- References to YAML files ("see .agent/schema.yaml for column list")

## Recommended structure

```
.agent/
├── schema.yaml     # All tables and columns
├── routes.yaml     # All blueprints and URL prefixes
├── jobs.yaml       # All scheduled jobs
├── intents.yaml    # Intent classification set (if applicable)
└── env.yaml        # All environment variables
```

The narrative doc (CLAUDE.md or equivalent) references these files instead of duplicating the data.

## The registry drift problem
A registry is only useful if it stays current. The enforcement rule:
- Adding a table → update schema.yaml in the same commit
- Adding a route → update routes.yaml in the same commit
- Adding a job → update jobs.yaml in the same commit

This must be explicit in the project's "after completing work" protocol. An unregistered component is invisible to the next agent.

## Self-audit test
If an agent can answer "what columns does this table have?" by reading one file and getting an exact, complete answer — the registry is working. If the answer requires reading multiple markdown files, migrations, and model definitions — the registry is missing or stale.

## When to add this to a project
Any project where:
- Multiple AI agents (Cursor, Claude, ChatGPT, etc.) work on the same codebase
- The schema has 5+ tables with additive migrations
- The route count exceeds 15-20 routes across multiple blueprints
- Agent handoffs happen across sessions (context is lost between sessions)
