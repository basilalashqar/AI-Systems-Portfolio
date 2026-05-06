# Auto Quotation System

A pipeline that turns an inbound RFQ email into a priced, ready-to-send quotation. The operator's job goes from "type everything from scratch" to "review and send."

## 1. What this system does

Watches a shared sales inbox. When an email arrives, it decides whether the email is actually a Request For Quotation. If it is, it parses the customer, the line items (description, quantity, specs), matches each line to a product variant in the local catalog, prices it, and prepares a draft quotation. The operator opens a dashboard, scans the matches, fixes any that look wrong, and sends.

It also links each new RFQ to any existing quotation in the company's ERP for the same customer, so the operator can see "we already quoted this customer two weeks ago for similar items."

## 2. The problem it solves

Before this:

- Sales reps copy-pasted item descriptions from emails into spreadsheets.
- Looking up the right product SKU took minutes per line. Some RFQs had 80 line items.
- Customers waited 2-7 days for a quote. Many gave up and bought elsewhere.
- Nobody had visibility into the backlog. Stuck RFQs were forgotten until the customer chased them.

Median time-to-quote went from days to under 30 minutes per RFQ for the cases the system handles cleanly.

## 3. How it works (step by step)

```
Inbound email
   │
   ├─→ Classify: is this an RFQ? (LLM, gpt-4o-mini)
   │      │
   │      ├─→ no → mark skipped, stop
   │      └─→ yes → continue
   │
   ├─→ Extract: customer, lines, project name, due date (LLM, structured output)
   │      │
   │      └─→ store as RFQ + RFQVersion + line items
   │
   ├─→ For each line item:
   │      ├─→ Heuristic: exact SKU match in catalog
   │      ├─→ Vector search: top-K candidates by embedding similarity
   │      ├─→ LLM rerank: score 20 candidates with structured rubric
   │      └─→ Pick best, record score 0-100, lock if score ≥ 85
   │
   ├─→ Link to ERP: search recent quotations for same customer
   │      └─→ heuristic match (name, ref, products) + LLM confirmation
   │
   └─→ Operator dashboard: review matches, override if needed, send
```

Every override an operator makes is recorded and used the next time a similar description arrives.

## 4. System design

**Ingestion.** Inbox is polled by a worker every 30 seconds. New messages get an `InboundEmail` row. A job is enqueued for classification.

**Job runner.** Postgres-backed job table with leases, heartbeats, and max-attempts. Workers claim jobs via `SELECT ... FOR UPDATE SKIP LOCKED`. No Redis, no Kafka. The job table is the queue.

**Storage.** PostgreSQL for everything operational. JSONB columns for line-item constraints (matched variant, score, locked flag, AI rationale). Separate cache tables for embeddings, ERP linkage results, and match results, all with TTLs.

**Matching pipeline.** Embeddings stored as JSON arrays (1,536 dims, cosine in JS). Catalog has ~3,500 product variants. For each RFQ line: tag-based filter, embedding top-K, LLM rerank.

**ERP integration.** Read-only XML-RPC into the company's ERP. Pulls quotations and customers nightly. Never writes.

**Output.** A Next.js dashboard for operators. Quotations rendered as PDFs from a templated component. Email-send is a separate background job with idempotency.

## 5. Key decisions

**One Postgres for everything.** Job queue, app state, embeddings, caches, audit log. One backup, one connection pool, one set of metrics. Scales fine to the load this system actually has.

**LLM as ranker, not retriever.** Embeddings are fast and cheap and find the right neighborhood. LLMs are slow and expensive but good at picking the right answer from 20 candidates. Putting them in series gives both.

**Score everything, gate on score.** Every match has a 0-100 score. Auto-select fires only above 85. Below 30 the line is flagged "no match." Operators sort by score and triage from the bottom up.

**Cache LLM output aggressively.** A 30-minute cache on classification, 24 hours on ERP linkage, 7 days on embeddings. Saved roughly 70% of token spend. Daily cost runs around $0.15-0.40.

**READ-ONLY against the ERP.** Never write. The cost of a wrong write into the ERP would be far higher than any benefit. Sync runs every 6 hours; staleness is acceptable.

**Idempotency keys on every job.** Re-running a classification, a match, or a send must not duplicate work. The job table enforces this with a unique index.

## 6. What went wrong

Real bugs from real days:

- **Daily budget caps silently dropped 1,300+ emails.** A safety cap on the AI feature was set when daily volume was 5 calls. Volume grew to 250+. Emails started getting marked SKIPPED with reason "AI usage limit exceeded: RFQ_EMAIL daily." Nobody noticed for weeks because the dashboard counted them as "processed."
- **OpenAI quota exhausted mid-day.** 14 RFQs sat unprocessed for 8 hours one day. The lock-after-call mechanism worked correctly (no retry storm), but no alert fired.
- **Two false-positive linker matches.** "Jabal United" matched "United Materials" because both contained the token "united." Six other RFQs got matched to wrong but plausible-looking ERP quotations.
- **Cached embeddings went stale after a catalog rename.** Old SKU descriptions were being embedded for matching against the renamed catalog. Match scores collapsed.
- **A 78-line RFQ took 65 minutes to process.** Each line ran a 20-candidate LLM rerank. No batching. The job ran fine but blocked the worker for an hour.

## 7. How it was fixed

- **Budget cap blast radius reduced.** The cap is now per-feature (not global), with a dashboard widget showing "today's used / cap" in red when above 80%. Caps were raised 5× after measuring actual cost.
- **Quota errors get auto-retried after 1 hour** instead of locking permanently. The lock now has a TTL and a "reason: quota" tag.
- **Linker stop-words list.** "Limited," "Co.," "Trading," "Establishment," "Saudi," "International," "United" no longer count as identifying tokens. Matching now requires at least one ≥4-character non-stopword token to overlap. Verified against 10 known-good and 2 known-bad pairs.
- **Embeddings invalidate on `Product.updatedAt` change.** A trigger sets a flag; the next embedding job for that variant repopulates.
- **Concurrency on the LLM rerank step** with a small connection-pool limit. The 78-line RFQ now finishes in ~12 minutes.

## 8. What I'd improve today

- **Drop the JSON-array embeddings, move to pgvector.** Cosine in JS for 3,500 vectors is fine, but the matching path would be 10-20x faster and more memory-efficient.
- **Replace the per-line rerank with a single batched call.** 80 lines → 1 LLM call instead of 80, using a structured table format. Costs less, finishes faster, more globally consistent.
- **Operator UX with a "ready-to-quote" filter.** Today the dashboard shows everything. The operator wastes time on RFQs with no good matches. Filter to "≥70% of lines auto-matched" and prioritize those.
- **A reminder cron that actually runs.** The schema supports per-RFQ reminders but only ~2% of RFQs ever got one. The cron exists; the thresholds are wrong.
- **Stop using gpt-4o-mini for classification.** Replace with a small fine-tuned classifier or even a regex+heuristic gate for the obvious cases (auto-replies, newsletters, ariba notifications). 60% of LLM calls are deciding things a 100-line ruleset would decide for free.

## 9. Screenshots

![Dashboard](../assets/quotation/dashboard.png)
The main operator view. Each row is an RFQ with status, customer, line count, and an aggregate match score. Color-coded badges flag stale items, missing matches, and recent inbound activity.

![Match Detail](../assets/quotation/match-detail.png)
Line-item match view. For each row in the customer's RFQ, the system shows the chosen variant, alternate candidates, the AI's rationale, and an override button. Locked decisions feed back into the matching model.

![ERP Linker](../assets/quotation/erp-linker.png)
ERP quotation linker. Surfaces existing quotations from the same customer with confidence scores and the reasons they matched (customer name, product overlap, date proximity).

![Catalog Gaps](../assets/quotation/catalog-gaps.png)
Aggregate view of items customers asked for but the catalog couldn't match. Used by the product team to decide what to add.

![AI Usage](../assets/quotation/ai-usage.png)
Daily AI cost and call breakdown. The flat line near zero is the point — gpt-4o-mini is functionally free at this volume.

![Funnel](../assets/quotation/funnel.png)
End-to-end conversion: emails → RFQs → matched → quoted → won. The narrowing from "matched" to "quoted" is where the real-world bottleneck lives.
