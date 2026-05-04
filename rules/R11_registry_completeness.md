---
id: R11
title: Keep Registries Complete — Unregistered = Invisible
severity: MEDIUM
tags: [registry, monitoring, pipelines, health-checks, data-pipelines]
source_project: stocks-analyzer
---

# R11 — Keep Registries Complete

## Rule
When adding any new pipeline, collector, feature, endpoint, or component that belongs
to a registry or index: update the registry as part of the same task. It is not optional.

## Why this matters
In stocks-analyzer, four collectors (retail_fx, cbk_sectoral_credit, rba_reports, agriculture)
were built, scheduled, and running — but never added to the `DATA_PIPELINES` list in database.py.
The health monitoring page showed 21 pipelines when 25 existed. An operator seeing a green board
would have no idea 4 collectors were silently failing. The gap went unnoticed until manual audit.

## What counts as a "registry"
Any list, dict, index, or dashboard that is the authoritative source for "what exists":
- Health monitoring pages
- Feature/collector index files (FEATURES.md, COLLECTORS.md)
- Audit scripts
- API route registrations
- Database enum tables
- Config manifests

## Checklist when adding a new X
- [ ] Is there a list of all Xs somewhere? (grep for where existing Xs are listed)
- [ ] Did I add the new X to that list?
- [ ] Is there an audit script that checks completeness? Did I run it?
- [ ] Is there a health/status page? Does the new X appear on it?

## How to make registries self-auditing
Add a script or check that compares "what's in the registry" vs "what exists in the code/files".
In stocks-analyzer: `scripts/check_redundancy.py --audit-registry` cross-references
REGISTRY comments in collectors/ against DATA_PIPELINES in database.py.

A registry that can't self-audit will drift. A registry that can be checked in one command won't.
