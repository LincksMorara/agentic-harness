---
id: R07
title: Atomic Investigation Tasks — One Command, One Output
severity: MEDIUM
tags: [investigation, debugging, agent-design, prompting]
source_project: stocks-analyzer
---

# R07 — Atomic Investigation Tasks

## Rule
Each investigation step must be one command with one clear expected output.
Never chain multiple fetches, parsers, and formatters into a single agent turn.

## Why this matters
In stocks-analyzer, Cursor was given one prompt block with three chained HTTP fetches,
three different HTML parsers, conditional filtering, and formatted output. The model entered
a repeating output loop and the session crashed. No data corruption — but the session was lost.

This is a known failure mode for any model (fast or slow) when given long branching tasks
with no intermediate checkpoints.

## Safe investigation pattern

**Do this:**
```bash
# Step 1: fetch, report, stop
curl -sL "https://example.com/page/" | grep -oP 'href="[^"]*\.pdf[^"]*"' | head -20
```
Wait for result. Then decide what to do next.

**Not this:**
```python
# Three URLs, three parsers, conditional logic, format output, then build the collector
for url in urls:
    r = requests.get(url)
    links = parse(r)
    if condition:
        ...
```

## When to apply this rule
- Scraping/HTTP investigation: one URL at a time
- Database investigation: one query at a time
- Multi-file search: one pattern at a time, report before searching more

## Model capability note
Faster/cheaper models (GPT-4o-mini, Claude Haiku, Cursor fast mode) are more susceptible
to repeating loops on complex multi-branch tasks. Reserve those for simple edits.
Use Sonnet/Opus/GPT-4o for architecture, multi-step investigation, and long reasoning chains.

## Signs you're violating this rule
- Your prompt contains "and then", "for each", "for all three" more than once
- You're asking the model to produce both investigation output AND a code implementation in one turn
- The task has more than two decision branches
