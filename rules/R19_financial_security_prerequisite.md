---
id: R19
title: Financial Security Prerequisite Gate
severity: CRITICAL
tags: [fintech, payments, security, auth, prerequisites, architecture]
source_project: rent-reconciliation
---

# R19 — Financial Security Prerequisite Gate

## Rule
Before writing any code that handles, processes, or routes real money — payment callbacks, disbursement logic, payment initiation endpoints — verify that admin authentication is fully locked down. A breach of a data portal is a support ticket. A breach of a payment system is a financial liability and potentially a criminal matter.

## Why this matters
In rent-reconciliation, the admin portal had full CRUD access with no login gate (known gap, deferred for convenience during solo development). When the product pivoted to a money-in-transit fintech model — tenants paying rent through the platform, Domi holding and disbursing funds — this gap changed character entirely. Code that was "acceptable for now" on a data tool is not acceptable on a payment system.

The rule exists because the transition from "we're building a tool" to "we're handling other people's money" often happens mid-project, and the security posture needs to step up before the first line of payment code is written — not after.

## The prerequisite check
Before implementing any of the following, confirm admin auth is complete:
- Payment callback endpoints (`POST /inbound/payment/*`)
- Disbursement calculation or execution
- Tenant payment initiation UI
- Any route that reads or writes payment transaction records

If admin auth is not in place: stop. Build auth first.

## What "admin auth in place" means
- Login route with password checked against env var
- `before_request` hook enforcing session check on all admin routes
- Explicit exempt list for webhook and public routes
- Dev mode: no auth when password env var is unset (preserves local dev flow)
- Tested: login required, exempt paths work, dev mode works

## Why this is different from general security hygiene
General security advice says "add auth eventually." This rule says: **payment infrastructure has a hard prerequisite**. The order is not negotiable. You cannot "add auth later" when the payment system is already live — by then you have active financial exposure.

## The same pattern applies to
- Any integration that sends real money (B2C disbursements, refunds)
- Any endpoint that receives money callbacks from Safaricom or card processors
- Any tenant-facing portal that gains write/transaction capabilities
