# Marketing Automation Engine

A system that triggers, personalizes, and sends marketing across email, SMS, and WhatsApp based on customer events. Less a "batch blaster," more a state machine over the customer's behavior.

## 1. What this system does

Watches events: purchase, signup, abandoned cart, support ticket, review submitted, app install, page view. When an event arrives, the engine decides whether the customer is in any active campaign that cares about that event, and if so, what to do next: send a message, wait, branch, or exit.

Messages are templated but personalized. The LLM rewrites the same template differently for a luxury customer versus a price-sensitive one based on what we know about each.

## 2. The problem it solves

Before this:

- Marketing ran weekly bulk emails with one subject line for everyone.
- Open rates around 12%. Unsubscribes climbing.
- "Personalization" meant `{{first_name}}` in the greeting.
- No coordination across channels — a customer might get an email and a WhatsApp about the same offer at the same hour.
- Cart abandonment wasn't recovered. Birthday emails went out a month late.

The engine moved campaigns from broadcast to event-driven. Open rates roughly doubled on the campaigns it now runs.

## 3. How it works (step by step)

```
Event source (webhook, CRM, app SDK, e-commerce platform)
   │
   └─→ Event ingest (HTTP endpoint, queue-backed)
          │
          ├─→ Validate + enrich (look up customer, inflate to full context)
          │
          ├─→ Match against active campaigns
          │      └─→ each campaign is a graph: trigger → wait → branch → action
          │
          └─→ For each matching campaign, advance the customer's state
                 │
                 ├─→ if at an action node:
                 │      ├─→ render template (LLM-personalize copy)
                 │      ├─→ pick channel (email / SMS / WhatsApp) via priority + opt-in
                 │      ├─→ check rate limits + global silence windows
                 │      └─→ enqueue send
                 │
                 ├─→ if at a wait node: schedule a future timer
                 └─→ if at an exit node: mark campaign complete for this customer
```

Sends are idempotent on `(customer, campaign, node)`. A duplicate event won't double-send.

## 4. System design

**Event ingest.** A single POST endpoint accepts events from any source. Body is validated against a versioned schema. Events land in a `RawEvent` table immediately, then a worker picks them up. The split exists so a slow downstream never blocks the source.

**Customer 360.** A materialized view per customer: lifetime spend, last purchase, channel preferences, segment tags, recent events. Refreshed asynchronously. Campaigns read from this view, not from raw event tables, so their queries are fast.

**Campaign DSL.** Campaigns are stored as a JSON graph. Nodes are `Trigger`, `Wait`, `Branch`, `Action`, `Exit`. Branches evaluate small expressions against the customer 360 (`spend > 5000`, `segment == 'vip'`, `country in ['SA','AE']`). The graph is editable in a visual builder, but the source of truth is the JSON.

**State machine per (customer, campaign).** A row tracks where each customer is in each campaign. When an event arrives, the engine looks up the row, checks if the event matches the next expected transition, and advances.

**Sender layer.** Channel-specific senders behind a unified interface. Each sender handles its own rate limits, retries, and provider quirks. Email goes through SMTP with bounces piped back as events. SMS and WhatsApp through HTTP APIs.

**Personalization.** Each message template has a base copy and a list of "variant prompts" (e.g., "rewrite for VIP," "rewrite shorter," "rewrite in Arabic"). The renderer picks the right variant based on the customer profile. LLM output is cached on `(template_id, variant, language, customer_segment_hash)` so the same VIP-Arabic version doesn't re-generate every send.

**Storage.** PostgreSQL for campaign definitions, customer state, and message log. Sends and bounces tracked as immutable rows. No external queue.

## 5. Key decisions

**Campaign graph as data, not code.** Marketers edit campaigns. Engineers don't deploy for every change. The visual editor is just a thin layer over JSON the engine consumes.

**Event-sourced customer state.** The materialized 360 view is derived. The truth is the event log. Recovering from a bad migration meant replaying events from a known-good point.

**Idempotency on send.** Every send has a key `(customer, campaign, node, attempt)`. The send job checks the message log before calling the provider. Duplicate events, retries, restarts — all safe.

**Global silence windows.** A customer in a "do not disturb" period (between 9pm and 8am their local time, during Ramadan working hours, after a recent unsubscribe attempt) is silently held by the engine. The campaign continues advancing through `Wait` nodes; only `Action` nodes are gated.

**LLM personalization is cached, not live.** The same VIP-Arabic-shopping-cart-recovery copy renders once per content hash, not once per recipient. Cuts cost by 20-50× on common templates.

## 6. What went wrong

- **A loop in a campaign graph sent a customer 47 messages in 6 hours.** A `Branch` pointed back to itself when a condition was edited mid-flight. No cycle detection.
- **Webhook flood after a Black Friday sale.** 80,000 events in 90 seconds. The ingest endpoint queued fine; the matcher worker pool didn't, and customers got campaign messages 14 hours late.
- **Personalization for a customer with no name** rendered "Hi !," in 12,000 emails. The template had `Hi {{first_name}},`; the LLM personalizer happily passed through empty strings.
- **A bounce loop.** An invalid email address kept getting selected for a follow-up campaign. Each bounce produced an event, which qualified the customer for re-targeting. 200+ attempts before someone noticed.
- **Wrong timezone on silence windows.** Customers in `Asia/Riyadh` were getting messages at 3 AM their time because the silence window was computed in UTC.

## 7. How it was fixed

- **Cycle detection at campaign save.** A topological-sort check rejects any campaign with a path that revisits a node within the same trigger. Editor blocks the save.
- **Worker autoscaling.** The matcher pool now scales on queue depth. A 10× spike triggers more workers within 30 seconds. Tested with synthetic floods.
- **Stricter template validation.** Templates are linted at save time: every variable must have a fallback (`{{first_name|"there"}}`), and a render of a fixture customer must succeed.
- **Bounce handling.** Hard bounces immediately flag the channel as invalid for that customer and end any campaign that would target it. Soft bounces retry with exponential backoff and bail after 3.
- **Per-customer timezone.** Resolved from billing address or last-known IP. Silence windows are computed in local time. Tested with a fixture spanning 24 timezones.

## 8. What I'd improve today

- **Replace the cron-based timer scheduler.** Today, `Wait` nodes are scanned by a per-minute job. With millions of pending timers this would buckle. A dedicated time-wheel or a scheduler service like Temporal would be cleaner.
- **First-class A/B at the campaign graph level.** Right now A/B is hacked together by branching on a hash of customer ID. It should be a node type with confidence-interval reporting.
- **Real holdout group enforcement.** Marketers occasionally remove the holdout when results look bad. The system should make this hard and audit it loudly.
- **Better cross-campaign coordination.** Two campaigns can both target the same customer in the same hour through different channels. There's a soft cap but no real coordinator. Needs a global frequency budget per customer.
- **Provider fallback on send failure.** If WhatsApp fails, fall over to SMS automatically (where the customer has both opted in). Today the failure just gets logged.

## 9. Screenshots

![Dashboard](../assets/mae/dashboard.png)
Top-level metrics: active campaigns, sends today, open rate trend, opt-out rate. Anything trending wrong is highlighted.

![Campaign Builder](../assets/mae/campaign-builder.png)
The visual graph editor. Drag-drop nodes for triggers, waits, branches, and actions. The JSON underneath is the source of truth.

![Audience Segmentation](../assets/mae/segmentation.png)
Segment definition with predicate builder. Live count of matching customers updates as predicates change.

![Send Log](../assets/mae/send-log.png)
Per-message audit. Each row shows channel, render variant, send time, delivered/opened/clicked/bounced. Used for debugging and for unsubscribe disputes.

![Performance](../assets/mae/performance.png)
Per-campaign performance: sends, opens, clicks, conversions, revenue attributed. A/B variant breakdown when campaigns split.

![Personalization Cache](../assets/mae/personalization-cache.png)
The LLM-personalization cache. Hit rate, miss reasons, and a per-template token spend. Hit rates above 90% are normal once a campaign is warm.
