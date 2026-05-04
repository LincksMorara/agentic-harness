---
id: R15
title: Async-First for Webhook Handlers
severity: HIGH
tags: [webhooks, sms, whatsapp, async, background-jobs, llm, api-design]
source_project: rent-reconciliation
---

# R15 — Async-First for Webhook Handlers

## Rule
Webhook handlers (SMS callbacks, WhatsApp inbound, payment notifications) must return 200
immediately. Any processing that could take more than ~1 second must be written to a queue
and handled by a background worker. Never block a webhook handler on LLM inference, external
API calls, or multi-step DB operations.

## Why this matters
In rent-reconciliation, the Africa's Talking SMS webhook was implemented with synchronous
`classify_intent()` calls (LLM-backed, 1–5s latency) before returning. Africa's Talking has a
short timeout window (~5s). On a slow LLM response, AT marks delivery failed and retries —
the same message gets processed 2–3 times, creating duplicate actions (duplicate charges,
duplicate notifications). Retry storms compound under load.

## Why this happens
Cursor implements the "full flow" in one place because it's the logical sequence: receive →
classify → act → respond. It doesn't model the timeout constraint or the retry behavior of
the external provider sending the webhook.

## Correct pattern

```python
# Wrong — blocking full pipeline in webhook handler
@bp.route('/inbound/sms', methods=['POST'])
def inbound_sms():
    raw = request.form.get('text')
    intent = classify_intent(raw)      # ← LLM call, 1-5s
    action_result = handle_intent(intent)
    send_response(action_result)
    return '', 200

# Right — write and return; worker handles the rest
@bp.route('/inbound/sms', methods=['POST'])
def inbound_sms():
    with get_connection() as conn:
        conn.execute(
            "INSERT INTO inbound_messages (raw_body, sender_phone, channel, received_at) VALUES (?,?,?,?)",
            (request.form.get('text'), request.form.get('from'), 'sms', datetime.utcnow())
        )
    return '', 200   # ← immediate return, no processing

# Background worker (APScheduler job, runs every 30s)
def process_inbound_queue():
    with get_connection() as conn:
        pending = conn.execute(
            "SELECT * FROM inbound_messages WHERE processed_at IS NULL LIMIT 10"
        ).fetchall()
    for msg in pending:
        intent = classify_intent(msg['raw_body'])
        handle_intent(intent, msg)
        mark_processed(msg['id'])
```

## The two-table pattern
- `inbound_messages` — raw write, immediate, webhook-safe
- Background worker — reads `WHERE processed_at IS NULL`, processes, marks done

This also gives you a natural audit trail and makes replaying failed messages trivial.

## Other webhook types that need this treatment
- Payment gateway callbacks (M-Pesa, Stripe)
- Bank statement upload completion hooks
- Any third-party event that triggers heavy downstream logic

## Deduplication guard
Always check for duplicate webhook deliveries: store the provider's message ID and skip if
already processed. AT and WhatsApp both retry on timeout.
