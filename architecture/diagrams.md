# Architecture Overview

High-level diagrams for each system. Drawn in ASCII so they survive on GitHub without rendering hassles.

## Common patterns across all five systems

```
                 ┌────────────────┐
                 │   Source of    │   inbound: emails, webhooks, CRM,
                 │   truth (API)  │   uploads, telephony provider
                 └───────┬────────┘
                         │
                  ingest worker
                         │
                         ▼
        ┌────────────────────────────────┐
        │  Postgres (one DB)             │
        │  ──────────────────────────    │
        │  raw events / inbox            │
        │  job queue (FOR UPDATE SKIP)   │
        │  domain tables                 │
        │  caches (with TTL)             │
        │  audit log                     │
        └────────────────────────────────┘
                         │
                ┌────────┼────────┐
                │        │        │
            workers   workers   workers
                │        │        │
                ▼        ▼        ▼
            classify  match    enrich
                │        │        │
                └────────┼────────┘
                         │
                         ▼
                ┌────────────────┐
                │ Operator UI    │  Next.js, server-rendered,
                │ (decisions)    │  one canonical view per role
                └────────────────┘
                         │
                         ▼
                  outbound action
                  (email, message, PDF, ERP-read)
```

Five things repeat in every system:

1. **One Postgres for everything operational.** Job queue, app state, embeddings (pgvector or JSON), caches, audit log.
2. **Workers claim jobs with `SELECT ... FOR UPDATE SKIP LOCKED`.** No external broker.
3. **Every LLM call is wrapped.** Typed input, validated output, cache, token counter, retry budget.
4. **Caches with explicit invalidation.** Nothing stale lives forever.
5. **A dashboard whose only job is to surface silent failures.** Not "everything is green." "These 14 things failed yesterday and nobody noticed."

---

## 1. AI Recruitment

```
   resume upload                JD upload
        │                          │
        ▼                          ▼
   ┌─────────┐               ┌─────────┐
   │ parse   │ PDF/OCR/DOCX  │ extract │
   │ stages  │ + cleanup     │ reqs    │
   └────┬────┘               └────┬────┘
        │                          │
        ▼                          ▼
   ┌─────────┐               ┌─────────┐
   │ profile │ JSON-schema   │ hard +  │
   │ extract │ LLM           │ soft    │
   └────┬────┘               │ rules   │
        │                    └────┬────┘
        ▼                         │
   ┌─────────┐                    │
   │ embed   │  pgvector          │
   │ resume  │  (whole + per-     │
   │         │   experience)      │
   └────┬────┘                    │
        │                         │
        └──────────┬──────────────┘
                   ▼
            ┌────────────┐
            │ score      │  embedding sim ×0.25
            │ (weighted) │  + hard gate (binary)
            │            │  + soft scoring (LLM)
            │            │  + experience match
            └─────┬──────┘
                  │
                  ▼
          recruiter dashboard
                  │
                  ▼
        override decisions feed
        back into weight calibration
```

---

## 2. Auto Quotation

```
  inbound email
       │
       ▼
  ┌─────────────┐
  │ classify    │ "is this an RFQ?"
  │ (LLM)       │
  └──────┬──────┘
         │
       yes
         │
         ▼
  ┌─────────────┐
  │ extract     │ structured: customer,
  │ (LLM,JSON)  │ lines, project, due
  └──────┬──────┘
         │
         ▼
  ┌──────────────────────────┐
  │ for each line item:      │
  │   exact-SKU heuristic    │
  │   embedding top-K        │
  │   LLM rerank (20 cand.)  │
  │   score 0-100, lock ≥ 85 │
  └──────────────┬───────────┘
                 │
                 ▼
   ┌─────────────────────────┐
   │ ERP linker              │
   │ (search recent quotes,  │
   │  heuristic + LLM)       │
   └─────────────┬───────────┘
                 │
                 ▼
        operator dashboard
                 │
                 ▼
       PDF + email send
```

Read-only XML-RPC into ERP. No writes. Sync every 6 hours.

---

## 3. Marketing Automation Engine

```
  events: webhook / CRM / app SDK / e-commerce
                  │
                  ▼
            ┌──────────┐
            │ ingest   │  validate, dedupe, enrich
            │          │
            └────┬─────┘
                 │
                 ▼
         ┌──────────────┐
         │ active       │
         │ campaigns    │  graph: trigger → wait → branch → action
         │ (JSON DSL)   │
         └──────┬───────┘
                │
                ▼
       ┌────────────────┐
       │ per-customer   │  state machine
       │ campaign state │  (customer × campaign → current node)
       └────────┬───────┘
                │
        ┌───────┼───────┐
        ▼       ▼       ▼
      action  wait   branch
        │
        ▼
   ┌──────────┐
   │ render   │  template + LLM personalize
   │ + send   │  (cached on content hash)
   └────┬─────┘
        │
        ▼
   channel-specific senders
   (email / SMS / WhatsApp)
        │
        ▼
   provider APIs / SMTP
```

Idempotency on `(customer, campaign, node, attempt)`.
Silence windows enforced in the customer's local time.

---

## 4. Revenue Intelligence (Radar)

```
   CRM             Telephony provider
    │                    │
    │ delta sync         │ webhook (recordings)
    │ (15 min)           │
    ▼                    ▼
  ┌───────┐         ┌──────────┐
  │ deals │         │ activity │
  │ store │         │ store    │
  └───┬───┘         └────┬─────┘
      │                  │
      │     ┌────────────┘
      │     ▼
      │   ┌──────────────┐
      │   │ transcribe + │
      │   │ diarize      │
      │   └──────┬───────┘
      │          │
      │          ▼
      │   ┌──────────────┐
      │   │ extract      │
      │   │ (LLM, JSON,  │
      │   │  cited)      │
      │   └──────┬───────┘
      │          │
      │          ▼
      │   ConversationFacts
      │   (versioned)
      ▼          │
  ┌────────────────────┐
  │ risk model         │  weighted regression on facts
  │ (re-fit nightly,   │
  │  18-mo window)     │
  └─────────┬──────────┘
            │
            ▼
   ┌──────────────────┐
   │ calibration      │  isotonic regression
   │ (predicted vs    │
   │  actual close)   │
   └─────────┬────────┘
             │
             ▼
       dashboards:
       rep / manager / exec
       + forecast number
```

LLM does extraction and the human-readable "why."
Score and flags are deterministic regression on extracted features.

---

## 5. WhatsApp AI Chatbot

```
  customer message (WhatsApp Business API)
            │
            ▼
       ┌────────┐
       │webhook │ verify signature, dedupe by msgID
       └───┬────┘
           │
           ▼
   ┌──────────────┐
   │ session load │  Postgres (JSONB), 24h TTL
   │              │  rolling summary + last 5 turns
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ pre-process  │  language detect, content filter
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ LLM turn     │  function-calling
   │              │  tools: lookup_order, check_stock,
   │              │         schedule_call, escalate,
   │              │         send_payment_link
   └──────┬───────┘
          │
   ┌──────┼─────────────┐
   ▼      ▼             ▼
  reply  tool call    escalate
          │             │
          │             ▼
          │      ┌──────────────┐
          │      │ human queue  │
          │      │ + summary    │
          │      └──────────────┘
          │
   ┌──────▼──────┐
   │ execute tool│  → result fed back to LLM
   │ + validate  │  (max 3 tool rounds per turn)
   └──────┬──────┘
          │
          ▼
   ┌──────────────┐
   │ send reply   │  WhatsApp API
   │              │  + log turn + update session
   └──────────────┘
```

Outbound is async. Webhook returns 200 immediately.
Session state in Postgres, not Redis.

---

## Why these five systems share a stack

Different domains, same shape. Each one is:
- An ingest path that copes with messy inputs.
- A processing pipeline with LLM steps wrapped in deterministic code.
- A storage layer that's mostly Postgres.
- A human-facing decision surface.
- A feedback loop that uses overrides as labels.

The boring parts (job queues, idempotency, caches, audit logs) are responsible for everything actually working in production. The interesting parts (LLM matching, conversation analysis, personalization) are where the value lives. Both need to be solid.
