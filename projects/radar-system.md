# Revenue Intelligence (Radar)

A system that watches the sales pipeline, listens to call recordings and email threads, and surfaces deals at risk before the rep notices. The name comes from what it does: scans, sees what's drifting, calls it out.

## 1. What this system does

Pulls deal data from the CRM. Pulls call recordings (after auto-transcription) and email threads tied to each deal. Runs each conversation through an LLM that extracts: stated next step, sentiment shift, raised objections, decision-maker presence, mentioned competitors. Combines those signals with deal-stage history to score risk.

Output: a daily "deals at risk" view per rep, per manager, per region. Each flagged deal has a one-paragraph "why this is at risk" and a suggested next action.

It also produces a quarterly forecast number with a confidence interval, computed from rep-by-rep call-coverage and historical close rates by signal mix.

## 2. The problem it solves

Before this:

- Pipeline reviews were rep self-reporting. Reps were optimistic about their own deals.
- Managers found out a deal was lost when the customer stopped responding.
- Forecasts were a vibes-based number with no calibration.
- Coaching opportunities (a rep handling an objection poorly across multiple calls) were invisible.

Now: managers walk into reviews knowing which deals are quietly cooling, with evidence. Forecast accuracy improved measurably (calibration plot tightened around the diagonal).

## 3. How it works (step by step)

```
CRM sync (every 15 min)
   │
   └─→ pull deals, contacts, activities
          │
          └─→ upsert into local pipeline store

Call recording sync (push from telephony provider)
   │
   ├─→ transcribe (provider-side or Whisper-class model)
   ├─→ diarize speakers (rep vs prospect)
   └─→ enrich with deal context, store

Conversation analysis (per call, per email thread)
   │
   ├─→ structured extraction (LLM):
   │      - stated next step
   │      - sentiment trajectory
   │      - raised objections
   │      - decision makers mentioned
   │      - competitors mentioned
   │      - timeline signals (urgency, delays)
   │      - red flags (silence, deflection, scope creep)
   │
   └─→ store as ConversationFacts row

Deal risk scoring
   │
   ├─→ aggregate facts across all activities for the deal
   ├─→ compare to deal-stage expectations (signals expected at this stage)
   ├─→ compute risk score 0-100 with breakdown
   └─→ generate human-readable reason

Forecast aggregation
   │
   └─→ per rep, per region, per product line:
          probability-weighted pipeline value
          confidence interval from historical calibration
```

## 4. System design

**CRM connector.** A pull-only adapter. Runs every 15 minutes, syncs deltas based on `modified_at`. Never writes back. (Some teams want write-back; experience says this is where data integrity goes to die.)

**Conversation store.** Calls and emails normalized into a single `Activity` table with a discriminator. Transcripts attached. Original audio retained for compliance, never re-streamed in product.

**Extraction pipeline.** Per-activity LLM call with a strict JSON schema covering ~15 fact types. The schema is the API. New analyzers can be added by extending the schema and replaying old activities through the new prompt.

**Risk model.** A weighted combination of features: count of red flags, time since last activity, sentiment slope, decision-maker engagement. Weights are fit on closed-won/lost outcomes from the last 12 months. Re-fit nightly.

**Calibration layer.** Predicted close probability is binned and compared to actual close rate. If the model says "70% likely to close," 70% of those deals should actually close. Re-calibration uses isotonic regression. The forecast number leans on this — without calibration, "weighted pipeline" is fiction.

**Storage.** PostgreSQL for everything. Embeddings for transcript clustering use pgvector. Object storage for raw audio.

**Output.** A dashboard for individual reps (just their book), one for managers (their team), one for execs (rolled-up forecast). Same data, different aggregations.

## 5. Key decisions

**Read-only on the CRM.** No write-back. The system observes; humans act. This avoids a class of "the AI changed my deal" trust problems.

**Facts are versioned.** When the extraction prompt or schema changes, old facts are tagged with the old version. The risk model only uses facts at or above its target schema version, regenerating older ones lazily.

**Risk score is a regression, not an LLM rating.** Asking an LLM "how risky is this deal 0-100" gave plausible but uncalibrated numbers. A regression on extracted features and historical outcomes gave numbers that actually matched reality.

**The "why" is LLM-generated, the "what" is not.** The score and the flags are deterministic. The one-paragraph human explanation is LLM-written from the same evidence. If the model goes down, the dashboard still works; it just shows bullet points instead of prose.

**Daily re-fit on an 18-month window.** Sales motions change. A model trained on year-old close rates miscalibrates by quarter-end of the next year.

## 6. What went wrong

- **Transcription quality varied wildly across telephony providers.** One provider's transcripts were good; another's missed half of what the prospect said. Risk scores for deals routed through the bad provider were systematically wrong.
- **Hallucinated decision-makers.** Early extraction prompt asked "who are the decision makers in this deal?" The LLM happily invented plausible-sounding C-level names that were never mentioned in the call.
- **Privacy concern from a customer.** A prospect on a recorded call was unaware their words were being analyzed. Compliance asked for a hard switch to disable Radar for specific accounts.
- **Risk scores oscillated wildly day-to-day.** The model was sensitive to a single new activity. A deal would be 30% risk one day, 80% the next, after one short email.
- **Forecast was wrong by 18% one quarter.** Investigation: a recently-promoted rep had a calibration that didn't match his current book. The aggregate forecast inherited his over-confidence.

## 7. How it was fixed

- **Per-provider transcript quality scoring.** Each transcript is rated for word-error-rate (sampled human review on a small subset). Risk scores from low-quality transcripts get a wider confidence interval and a flag in the UI.
- **Grounded extraction.** The new prompt requires the LLM to quote the exact span from the transcript supporting each fact. If the span doesn't appear in the source, the fact is dropped at validation time. Decision-makers must be quoted by name from the transcript.
- **Account-level exclusion.** A configuration flag lets compliance disable analysis for specific accounts. Audit log records who made the decision and when. Data already extracted is purged.
- **Smoothed risk score.** The displayed score is a rolling average over the last 7 days of activities, not the spot value. Spikes still get logged for debugging but don't show in the UI until they persist.
- **Per-rep recalibration.** Forecasts are now per-rep with their own calibration curves, then aggregated. New reps inherit their team average until they have enough closed deals.

## 8. What I'd improve today

- **Real-time alerts, not just dashboards.** When a deal crosses a risk threshold, ping the manager and rep. Today they have to look. Slack integration is a one-week project.
- **Coaching insights.** "Across the last 10 calls, you got asked about pricing 8 times and answered the same way each time. Here's what worked for top reps." The system has the data; it doesn't have the surface yet.
- **Explainability for skeptics.** When a manager doesn't believe a risk score, they should be able to drill into every contributing fact, with quotes and timestamps. Half-built today.
- **Better handling of long sales cycles.** A 9-month deal looks risky for 6 of those months by current logic. Stage-specific expectations help, but a more nuanced "no news is fine here" model is better.
- **Forecast intervals shown end-to-end.** Currently the headline is a point estimate; the interval is buried. Lead with the interval.

## 9. Screenshots

![Dashboard](../assets/radar/dashboard.png)
Manager view: pipeline value, deals at risk, forecast vs target, week-over-week change.

![Deal Detail](../assets/radar/deal-detail.png)
Per-deal page: risk score with breakdown, timeline of activities, extracted facts with source quotes, suggested next action.

![Conversation Analysis](../assets/radar/conversation.png)
Single call analysis. Transcript with speaker diarization on the left. Extracted facts with citations on the right. Sentiment trajectory plotted across the call.

![Forecast](../assets/radar/forecast.png)
Quarterly forecast with confidence interval. Calibration plot below shows historical accuracy by predicted-probability bucket.

![Coaching](../assets/radar/coaching.png)
Per-rep coaching surface: top objections raised against this rep, average response handling time, comparison against team peers.

![Risk Trends](../assets/radar/risk-trends.png)
Risk distribution across the pipeline over time. Helps managers see whether the book is healthier or sicker week to week.
