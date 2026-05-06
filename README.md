# AI Systems Portfolio

Real production systems I designed, built, and operate. This repo documents architecture, decisions, and lessons — not source code.

## Who I am

I build AI systems that run unattended in production. Most of my work sits at the boundary where messy real-world input (emails, PDFs, voice notes, free-text from sales reps) has to become structured action: a quotation, a candidate ranking, a routed message, a forecast.

I work in TypeScript, Python, and SQL. I deploy on Linux VMs, not magic platforms. I write the cron jobs, the migrations, the rollback scripts.

## What this repo shows

- Five systems running in production with real users and real failure modes.
- Architecture diagrams, data flow, and storage choices.
- The bugs I shipped and what I changed.
- What I would build differently if I started today.

No source code, no credentials, no client identities. Everything is sanitized.

## What I do well

- **AI pipelines that survive in production** — retry logic, budget gates, dead-letter queues, idempotent jobs, cache invalidation. The boring infrastructure that keeps things from quietly drifting.
- **Document and conversation extraction** — PDFs, OCR, mixed-language email, structured output from LLMs with validation.
- **Matching and ranking systems** — embeddings, hybrid retrieval, LLM rerankers, calibrated scoring, override-aware learning loops.
- **Decision systems with humans in the loop** — auto-suggest, lock-confirm, override-and-learn patterns.
- **Operational visibility** — dashboards that surface what is silently broken, not what is loudly green.

## Projects

| # | System | One-liner |
|---|--------|-----------|
| 1 | [AI Recruitment Platform](projects/recruitment-ai.md) | Resume → role match → ranked shortlist with rationale |
| 2 | [Auto Quotation System](projects/auto-quotation.md) | Inbound RFQ email → catalog match → priced quotation |
| 3 | [Marketing Automation Engine](projects/marketing-automation.md) | Event-driven multi-channel campaigns with LLM-personalized copy |
| 4 | [Revenue Intelligence (Radar)](projects/radar-system.md) | Pipeline + call analysis → at-risk deals + forecast confidence |
| 5 | [WhatsApp AI Chatbot](projects/whatsapp-chatbot.md) | Multi-turn business chatbot with tool-calling and session memory |

## How I build systems

Five rules I follow without exception.

**Boring stack first.** PostgreSQL, a job queue table, cron. I reach for Redis or Kafka only when measurements demand it.

**LLM is a function call, not the architecture.** The prompt sits behind a typed wrapper that validates output, caches results, tracks tokens, and falls back deterministically when the model is unavailable.

**Idempotency at every boundary.** Re-running the same job with the same input must not double-charge, double-send, or double-write. The number of times I've been saved by this is large.

**Cache + invalidate.** Anything an LLM produces gets cached with a TTL and an invalidation rule tied to upstream changes. Nothing makes a customer angrier than seeing yesterday's stale answer.

**Make the silent failures loud.** Most production AI bugs aren't crashes. They're "we silently skipped 1,300 emails because of a daily budget cap nobody knew existed." Every system here has a dashboard whose only job is to surface those.

## Architecture overview

See [architecture/diagrams.md](architecture/diagrams.md) for component diagrams across all five systems.

## Contact

If you're hiring or evaluating: open an issue on this repo with what you'd like to dig into and I'll respond.
