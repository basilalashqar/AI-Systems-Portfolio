# WhatsApp AI Chatbot

A chatbot that talks to customers on WhatsApp. Multi-turn, tool-using, session-aware. Lives on a public landing page where teams can try it before plugging it into their own number.

## 1. What this system does

Receives WhatsApp messages from customers via the WhatsApp Business API. Maintains conversation state per phone number. Calls an LLM with a curated tool set: look up an order, check inventory, schedule a call, escalate to a human, send a payment link. The LLM decides which tools to use based on the conversation.

When something is outside its competence (a complaint, a complex change), it hands off cleanly to a human operator with full conversation context. The handoff is seamless: the customer sees one conversation, not two.

## 2. The problem it solves

Before this:

- Customer service teams answered the same 20 questions all day. "Where's my order?" "Do you have this in stock?" "What are your hours?"
- After-hours messages went unanswered until morning. Customers churned.
- Each handoff between human agents lost context. Customers repeated themselves.
- WhatsApp was a heavily-used channel that had no automation at all.

The bot now handles roughly 70% of inbound messages end-to-end. The remaining 30% reach a human with the full context summary already prepared.

## 3. How it works (step by step)

```
WhatsApp inbound message
   │
   └─→ Webhook receiver (validates signature, deduplicates by message ID)
          │
          ├─→ Load session for phone number
          │      ├─→ if new: create session, load customer profile
          │      └─→ if existing: load history, last 10 turns
          │
          ├─→ Pre-processing
          │      ├─→ language detection (Arabic / English / mixed)
          │      ├─→ sensitive content filter
          │      └─→ quick-replies routing (yes/no, menu choices)
          │
          ├─→ LLM turn (function-calling)
          │      ├─→ system prompt: persona, scope, tone, language rules
          │      ├─→ tools available: lookup_order, check_stock,
          │      │                    schedule_call, escalate, send_payment_link
          │      └─→ output: either a message to the user, or a tool call
          │
          ├─→ if tool call: execute, feed result back to LLM, continue
          │
          ├─→ if escalation: hand off to human queue with summary + transcript
          │
          └─→ Send response via WhatsApp API
                  │
                  └─→ log turn, update session state
```

## 4. System design

**Webhook.** A signed HTTPS endpoint registered with the WhatsApp Business API provider. Handles inbound messages, status callbacks (delivered, read, failed), and template approval events. Messages are deduplicated by message ID to handle provider retries.

**Session store.** Postgres. One row per phone number with a JSONB blob containing recent turns, customer context, active tool calls, and escalation status. Sessions auto-expire after 24 hours of silence (or per WhatsApp's 24-hour customer-care window).

**LLM layer.** A wrapper around the chosen provider's chat-completions API. Function-calling enabled. The wrapper handles: prompt construction, response parsing, tool execution, retries, token accounting, and latency budgets.

**Tool runtime.** Each tool is a typed function with a JSON schema. The LLM selects, the runtime validates and executes. Tools that touch external systems (CRM, inventory, payment) have their own retry and circuit-breaker logic.

**Human handoff.** When the bot escalates, it generates a 3-5 line summary, attaches it to the conversation thread, and assigns to the next available human agent. The human sees the summary first, then the transcript on demand. Replying as the human goes back through the same outbound channel — the customer sees one continuous conversation.

**Knowledge base.** A small RAG layer over product docs and FAQs. Retrieved context is injected into the system prompt for relevant turns. Embeddings indexed in Postgres with pgvector.

**Rate limiting.** Per-customer (max 60 messages/hour) and global (concurrent LLM calls capped). Prevents spam loops and runaway costs.

**Storage.** Conversation logs are retained for 90 days for analytics, redacted of PII for longer. WhatsApp media (images, audio) stored in object storage with signed URLs.

## 5. Key decisions

**Function-calling, not freeform.** Early versions had the LLM generate text describing what to do, then a parser extracted intent. Brittle and slow. Modern function-calling lets the LLM produce structured tool calls that execute deterministically.

**Session state in Postgres, not Redis.** The session payload is small (a few KB) and read once per turn. Postgres is fine and removes a moving part. If turn-rate ever exceeds 1000/sec, this becomes worth revisiting.

**Single LLM per turn, with up to 3 tool-call rounds.** Loops are capped. If the model keeps wanting to call tools, the bot replies "let me get a human for you" rather than spinning forever.

**Language-aware system prompts.** Arabic and English customers get different prompts (not just translated — different tone rules, formality, examples). Mixed-language messages route to the prompt of the dominant language; the response is in the customer's most-used language.

**Outbound is async.** The webhook returns 200 immediately, then sends asynchronously. WhatsApp considers a slow webhook a failed delivery and retries; idempotency comes from the deduplication layer.

**The customer's history is summarized, not concatenated.** The full session history is stored, but each turn the LLM sees a rolling summary plus the last 5 raw turns. Stops the prompt from ballooning.

## 6. What went wrong

- **A loop of tool calls drained the budget.** The LLM kept calling `check_stock` for the same SKU, getting the same answer, and re-asking. Hit 40 tool calls in one turn before a circuit breaker tripped.
- **Mixed-language disasters.** Customers writing "أين order ID 5523؟" got answered fully in English. Customers said the bot was "ignoring Arabic."
- **Escalation summary was sometimes a hallucination.** When asked to summarize a confused 30-turn conversation, the LLM filled in plausible-sounding details that didn't happen.
- **Lost context after a 24-hour silence.** WhatsApp's customer-care window expires after 24 hours. The bot's session expired at the same time. A returning customer felt like a stranger.
- **A bug sent a payment link to the wrong number.** A failed lookup returned an error object that included another customer's phone. The next message used that phone in the payment link.

## 7. How it was fixed

- **Tool-call budget per turn.** Maximum 3 rounds. After that, the bot replies with what it has and offers escalation. Saves cost and prevents loops.
- **Language detection per turn, not per session.** Each message is classified, and the response language matches the message language. Mixed messages get a mixed response.
- **Grounded escalation summary.** The summarizer prompt requires citations from the actual transcript. The output is parsed; any line without a quoted source is dropped before the human sees it.
- **Customer profile persists across sessions.** Session expiry clears short-term memory but keeps long-term: name, language preference, recent orders. New session, same customer.
- **Strict output sanitation on PII.** Any tool output is filtered through a redaction pass before the LLM sees it. The wrong-number bug was a tooling-side bug; the redaction layer is the second line of defense.

## 8. What I'd improve today

- **Voice notes.** WhatsApp users send voice messages. Today they're skipped with "please type your question." A transcription pass with auto-language-detect would close this gap.
- **Image understanding.** Customers send screenshots of issues, photos of products. A vision model integration would handle a meaningful chunk of these.
- **Better long-term memory.** A customer who asked about a product last month should be remembered when they ask again. Today only the rolling summary inside an active session is used.
- **Smarter escalation routing.** Right now escalations go to "next available." They should go to the agent best suited (language, product knowledge, prior history with this customer).
- **A/B prompts as a first-class feature.** Trying a new system prompt today means manual rollout and manual measurement. Should be a controlled experiment with a confidence-interval result.

## 9. Screenshots

![Chat UI](../assets/chatbot/chat-example.png)
A conversation with the bot. Multi-turn. Tool calls visible inline as collapsed panels. Language switches mid-conversation.

![Operator Console](../assets/chatbot/operator-console.png)
Where humans pick up escalated chats. Summary at the top, full transcript below, customer profile in the side rail.

![Workflow](../assets/chatbot/workflow.png)
Visual representation of the LLM-tool loop. Each turn shows the model's decision: reply, call a tool, or escalate.

![Analytics](../assets/chatbot/analytics.png)
Daily metrics: handled-end-to-end vs escalated rate, average response latency, tool-call success rate.

![Session Browser](../assets/chatbot/session-browser.png)
Search and replay any past session. Filter by escalated, by language, by tool failure. Used for QA and prompt tuning.

![Knowledge Base](../assets/chatbot/knowledge-base.png)
The RAG corpus. Each document has a freshness timestamp and a "used in N answers" counter. Stale or unused docs surface for cleanup.
