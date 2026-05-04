---
id: R14
title: Abstract All Delivery and Provider Dependencies
severity: HIGH
tags: [architecture, sms, whatsapp, email, llm, abstraction, multi-channel, agent-design]
source_project: rent-reconciliation
---

# R14 — Abstract All Delivery and Provider Dependencies

## Rule
In any system with pluggable outputs (SMS / WhatsApp / email / push) or pluggable AI providers
(Claude / OpenAI / Gemini), calling code must go through a single abstraction layer. Never
import the delivery SDK or LLM SDK directly in business logic modules.

## Why this matters
In rent-reconciliation, agent modules (`coordinator.py`, `detector.py`, `briefings.py`) were
written with direct `from src.messaging.delivery import send_sms` calls. When WhatsApp was added
as a channel, every agent file needed editing. The abstraction (`src/agent/router.py`) already
existed — Cursor just bypassed it. Same pattern with `import anthropic` appearing in non-`llm.py`
files — swapping or upgrading the model required touching every file that imported the SDK.

## Why this happens
The direct call (`send_sms(...)`, `anthropic.Anthropic()`) is the most obvious path. Cursor
reaches for it without checking whether a routing layer already exists. It doesn't anticipate
that delivery channels or LLM providers will change.

## Correct pattern

**Delivery abstraction:**
```python
# Wrong — agent module calling SMS directly
from src.messaging.delivery import send_sms
send_sms([phone], message)

# Right — agent module calls router; router decides channel
from src.agent.router import route_message
route_message({
    'recipient_phone': phone,
    'recipient_role': 'caretaker',
    'property_id': property_id,
    'message_type': 'daily_briefing',
    'body': message
})
```

**LLM abstraction:**
```python
# Wrong — direct SDK import in business logic
import anthropic
client = anthropic.Anthropic()
response = client.messages.create(...)

# Right — thin wrapper; SDK imported only in llm.py
from src.agent.llm import call_llm
result = call_llm(prompt, model='fast')   # 'fast' = haiku, 'smart' = sonnet
```

## Before writing any message-sending or LLM call
1. Search for an existing router/wrapper module: `grep -ri "route_message\|call_llm" src/`
2. If it exists, use it. Do not bypass it.
3. If it doesn't exist, create one before writing the first caller — not after.

## Why the abstraction is worth the indirection
- Channel swap (SMS → WhatsApp): change `router.py` only, zero agent files touched
- Provider upgrade (Haiku → Sonnet, Claude → Gemini): change `llm.py` only
- Mock for tests: patch the router/wrapper, not 8 different direct call sites
