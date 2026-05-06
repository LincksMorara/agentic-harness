---
id: R21
title: Upgrade Portal Auth Before Adding Write or Transaction Capabilities
severity: HIGH
tags: [auth, portals, payments, fintech, security, tenant-facing, api-design]
source_project: rent-reconciliation
---

# R21 — Upgrade Portal Auth Before Adding Write or Transaction Capabilities

## Rule
When a read-only portal gains the ability to initiate actions with real-world consequences — submitting payments, triggering M-Pesa prompts, creating records — the authentication model must be upgraded before the feature is built. Token-in-URL is sufficient for viewing a balance. It is not sufficient for initiating a financial transaction.

## Why this matters
In rent-reconciliation, the tenant portal (`/tenant/<token>`) uses a token in the URL as the sole auth mechanism. This is appropriate for a read-only view: tenant sees their balance, charges, and messages. No action they can take causes financial consequences.

When the portal was extended to include payment initiation (M-Pesa STK Push, card checkout), this model became insufficient:
- Anyone with the URL (shared in screenshots, cached in browsers) can trigger an STK Push to any phone number they supply
- Token-in-URL provides no protection against CSRF or session fixation for write operations
- There's no way to distinguish "tenant is present and authorizing this payment" from "someone else has the link"

## The rule in practice
Before implementing any of the following in a portal that previously only had token/shared-password auth:
- Payment initiation (STK Push, card checkout)
- Data submission with financial consequences
- Account changes (phone number, email)
- Instruction submission (maintenance requests with consequences)

First: upgrade the auth model to require something the legitimate user knows or has — not just the URL.

## Recommended upgrade pattern (tenant portal)
- Token in URL remains the primary access mechanism for read-only views
- Payment tab requires a 4-digit PIN in addition to the token
- PIN is set by the tenant on first access to the payment tab
- PIN stored as bcrypt hash on the tenant record
- PIN prompt blocks the payment form, not the entire portal
- First-time flow: "Create a 4-digit PIN for payment security" → set and store

## What "sufficient auth" looks like by risk level

| Operation | Auth required |
|---|---|
| View balance, charges, messages | Token in URL |
| Submit maintenance request | Token in URL (low consequence) |
| Initiate M-Pesa STK Push | Token + PIN |
| Card payment checkout | Token + PIN (Pesapal also has own auth) |
| Change contact details | Token + PIN + OTP to existing phone |

## The wider pattern
This rule applies to any portal that starts read-only and gains write capabilities over time:
- Admin portals that gain "delete" actions need stronger session management
- Caretaker portals that gain "submit payment" need named account auth (already done in rent-reconciliation)
- Owner portals that gain "approve disbursement" need MFA or at minimum a separate confirmation step

The pattern: **assess the consequences of the new capability, then set auth to match the risk, before writing the feature code**.
