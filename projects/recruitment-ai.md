# AI Recruitment Platform

A pipeline that turns raw resumes and job descriptions into a ranked shortlist with explanations. Recruiters open it, see candidates ordered by fit, read the rationale, and act.

## 1. What this system does

Ingests resumes (PDF, Word, image scans, or plain text). Parses each one into a structured candidate profile: contact, education, experience, skills, certifications, location. For any open role, it scores every candidate against the job description across multiple dimensions and produces a ranked list with reasons.

The recruiter sees: the score, the top three reasons this candidate fits, the top three concerns, and a one-paragraph summary. They can override the ranking, mark a candidate as not-a-fit, or push to the next stage.

## 2. The problem it solves

Before this:

- HR teams looked at 200-500 resumes per role manually.
- Spreadsheet tracking. Comments lost in email threads.
- Senior candidates buried under junior ones with louder buzzwords.
- No structured record of why someone was rejected.
- Recruiter time spent on first-pass triage instead of interviews.

A role that took 5 days to shortlist now takes 30 minutes once the resumes are uploaded.

## 3. How it works (step by step)

```
Resume upload (drag-drop or bulk import)
   │
   ├─→ File pre-processing
   │      ├─→ PDF text extraction (PyMuPDF for native, OCR fallback for scans)
   │      ├─→ DOCX → plain text
   │      └─→ image OCR (Tesseract + LLM cleanup pass)
   │
   ├─→ Structured extraction (LLM with JSON schema)
   │      └─→ name, email, phone, education[], experience[], skills[], summary
   │
   ├─→ Embedding generation
   │      ├─→ resume-level embedding (full text)
   │      └─→ section-level embeddings (each role, each skill cluster)
   │
   ├─→ Job description ingest
   │      ├─→ extract must-have / nice-to-have requirements
   │      └─→ generate JD embedding
   │
   ├─→ Match scoring (per candidate × per role)
   │      ├─→ embedding cosine similarity
   │      ├─→ rule-based filters (years of experience, location, language)
   │      ├─→ LLM rationale: pros / cons / overall verdict
   │      └─→ weighted aggregate score 0-100
   │
   └─→ Recruiter dashboard: ranked candidates with rationale
```

## 4. System design

**Ingestion.** Files land in object storage with a content hash. Duplicates are detected by hash; the same resume uploaded twice becomes one candidate record.

**Parsing.** A multi-stage pipeline: native text extraction first, OCR if the document is image-only or low-confidence, LLM cleanup for OCR garbage. Each stage records confidence so downstream consumers know how much to trust the output.

**Profile extraction.** One LLM call per resume with a strict JSON schema. The schema is the contract — output that doesn't validate gets retried with the validation error appended to the prompt. After 3 failures the resume goes to a manual review queue.

**Embedding store.** Postgres with pgvector. Resume embedding, JD embedding, per-experience embedding. Indexed for cosine retrieval.

**Scoring.** Per-candidate score is a weighted blend of:
- Embedding similarity (resume↔JD)
- Hard requirements coverage (binary, gates the score)
- Soft requirements coverage (LLM-judged 0-1 per requirement)
- Years-of-experience match (penalty for far over or under)
- Location/language match

The LLM does only the soft part. The arithmetic is deterministic.

**Audit trail.** Every score, every override, every recruiter action is logged. This becomes training data for re-tuning the rubric.

## 5. Key decisions

**Schema-first LLM extraction.** No free-form prompts. The LLM gets a JSON schema and must produce conformant output. Validation failures are treated as transient errors and retried with error context.

**Embedding alone is not the score.** Two resumes with similar embeddings can be radically different fits. Embeddings are a recall mechanism, not a ranking. The actual rank uses the structured rubric.

**Override is a first-class signal.** When a recruiter overrides the AI rank, that pair (candidate, role, recruiter decision) becomes a labeled training example. Used to calibrate the rubric weights weekly.

**Hard filters before soft scoring.** A senior role with "10+ years required" doesn't waste LLM tokens scoring 2-year candidates. They're filtered first.

**Per-section embeddings, not just resume-level.** A candidate with one perfect job and four irrelevant ones used to score badly because the average drowned the signal. Per-section gives finer-grained matching.

## 6. What went wrong

- **OCR garbage produced confidently wrong profiles.** A scanned resume with low DPI got OCR'd as gibberish. The LLM extracted plausible-looking but completely fabricated data. Names invented, employers hallucinated.
- **Embedding drift after schema change.** When the candidate schema added a "certifications" field, old embeddings (built without it) suddenly scored worse against new JDs. Months of cached embeddings became inconsistent.
- **Recruiters disagreed with the rank order.** Early version sorted by raw embedding cosine. Recruiters' actual decisions correlated only ~0.3 with that ranking. The product looked smart but wasn't useful.
- **PII leak risk in logs.** Resume content was being logged at info-level for debugging. Stopped immediately. Logs were redacted retroactively from the DB; the export pipeline that fed them to a third-party tool was disabled.
- **Same candidate, two roles, conflicting scores.** A candidate was a 95% fit for Role A and a 30% fit for Role B. The dashboard showed only the latest scoring run. Recruiters saw whichever number was last computed.

## 7. How it was fixed

- **OCR confidence threshold.** Documents with OCR confidence below 70% are flagged "needs human review" rather than silently parsed. The LLM extraction prompt now also explicitly asks to return `null` if the input looks corrupted.
- **Embedding versioning.** Every embedding is tagged with a schema version. When a schema change ships, embeddings are regenerated lazily on next access. The score computation gates on matching versions.
- **Override-trained rubric.** The weight of each scoring dimension is fit weekly against recruiter overrides using a simple regression. Embedding cosine alone now contributes ~25% of the score instead of 100%.
- **PII handling.** No raw resume text in any log line. Structured profile fields are logged only at debug level. The third-party export was replaced with redacted aggregates.
- **Score keyed by (candidate, role).** A candidate has many scores, one per role. The dashboard shows the score for the role being viewed, not the latest computed.

## 8. What I'd improve today

- **Replace per-resume LLM extraction with a fine-tuned model.** At scale this would cost a fraction of GPT-4-class API calls and run faster.
- **Skill normalization layer.** "JS," "JavaScript," "Node.js," "ES6" should collapse into one canonical skill before any matching. The system half-does this; it should be a separate, testable component.
- **Calibrated probability, not just a score.** A score of 80 should mean "80% chance this candidate gets to second interview." Currently it's an ordinal. With enough labeled data this is straightforward.
- **Bias audits as a CI step.** Test fixtures with paired resumes (same content, different names/genders/locations) and assert the rank doesn't move. Caught problems early in pilots; should be permanent.
- **Active learning queue.** When two candidates score within 5 points of each other, surface them as a head-to-head for the recruiter. Their tie-break decision is high-value training data.

## 9. Screenshots

![Dashboard](../assets/recruitment/dashboard.png)
Recruiter home: open roles, candidate count per role, fresh applications today, action items.

![Candidate Match](../assets/recruitment/candidate-match.png)
Per-role candidate ranking. Score, fit summary, top reasons, top concerns. Override controls in the right rail.

![Resume Parse](../assets/recruitment/resume-parse.png)
Side-by-side: original resume on the left, structured profile on the right with confidence indicators. Click any field to see the source span.

![Pipeline](../assets/recruitment/pipeline.png)
Per-role pipeline: shortlist → screen → interview → offer → hired. Each stage shows count and average days-in-stage.

![Analytics](../assets/recruitment/analytics.png)
Hiring funnel analytics. Time-to-hire, source effectiveness, agreement rate between AI rank and recruiter decision (the calibration metric that actually matters).
