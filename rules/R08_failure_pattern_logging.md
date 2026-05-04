---
id: R08
title: Log Failure Patterns as They Happen
severity: MEDIUM
tags: [documentation, failure-patterns, agent-design, project-hygiene]
source_project: stocks-analyzer
---

# R08 — Log Failure Patterns as They Happen

## Rule
When an agent makes a mistake — especially one that wasn't caught until after the fact —
add it to the project's failure pattern log immediately, in a reusable format.

## Why this matters
Agents have no memory across sessions. Without a living failure log, every new agent
session starts with zero institutional knowledge of what has gone wrong before.
In stocks-analyzer, 10 failure patterns were logged across ~3 weeks of building.
Multiple future mistakes were avoided because the log was searchable.

## Template for a new failure pattern entry

```markdown
## N. Pattern Name

**Date:** YYYY-MM-DD
**Agent:** Claude Code / Cursor / GPT / other
**Severity:** Low / Medium / High

### What happened
[2-3 sentences: the concrete action that failed]

### Root cause
[Why the agent did this — context gap, prompt ambiguity, model limitation]

### Why this is dangerous for autonomous agents
[What could go wrong in an automated pipeline]

### Mitigation
[What was changed or should be checked to prevent recurrence]
```

## What makes a good pattern name
- Reusable: "Context-Blindness Hallucination" not "Claude got confused about CBK"
- Scannable: a future agent reading the index should recognize their situation from the name alone
- Action-oriented: prefer "Duplicate Collector Without Codebase Check" over "Duplicate collector"

## Where to put it
Each project should have a `AGENT_FAILURE_PATTERNS.md` (or equivalent) at the repo root.
The index table at the top (pattern name, agent, date, severity) lets agents scan it fast
without reading every entry.

## When to add an entry
- After any "undo" or "revert" caused by agent error
- After any silent failure that went undetected for more than one session
- After any data corruption, even if recovered
