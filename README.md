# Unified Customer Feedback Aggregator (UCFA) — Design Concept

**AI Automation Specialist Portfolio Project — Design Concept Only**

> **This is a design concept repository.** It contains system architecture, data models, and specifications for a customer feedback aggregation system. **No implementation code exists in this repository.** All metrics below are **illustrative estimates based on industry benchmarks**, not measured outcomes.

---

## The Concept

An end-to-end pipeline that ingests unstructured feedback from multiple channels (email, surveys, reviews, support tickets), clusters themes using LLM-powered semantic analysis, quantifies sentiment and urgency, and generates prioritized product roadmaps and executive summaries.

---

## The Problem (Illustrative)

Customer voice is fragmented across **7+ channels**: Intercom tickets, NPS surveys, G2 reviews, App Store reviews, sales call transcripts, churn surveys, and social media.

Product teams struggle with:
- **Volume**: 500-5000+ pieces of feedback/month
- **Bias**: Loudest customers drown out patterns
- **Latency**: Manual tagging takes 2-3 weeks; insights are stale
- **Actionability**: "Negative sentiment" isn't a roadmap item

---

## The Proposed Solution (Design)

An automated pipeline that normalizes feedback, extracts themes with semantic clustering, quantifies business impact, and delivers prioritized insights weekly.

### Illustrative Metrics (Estimates)

| Metric | Manual Baseline (Est.) | Automated Target (Est.) |
|--------|------------------------|------------------------|
| Feedback Processed | 200/mo (manual sample) | 5,000/mo (full corpus) |
| Theme Discovery | Biased manual tags | Semantic clustering |
| Insight Latency | 2-3 weeks | 6 hours (daily) / 24h (weekly) |
| PM Confidence | "Gut feel" | Revenue-weighted scoring |

> **Note:** These are illustrative estimates based on industry benchmarks for similar feedback aggregation automations. They have not been measured.

---

## System Architecture

```mermaid
flowchart TD
    A[Feedback Sources] --> B[Ingestion & Normalization]
    B --> C[Deduplication & PII Redaction]
    C --> D[LLM Theme Extraction]
    D --> E[Semantic Clustering & Embedding]
    E --> F[Theme Consolidation]
    F --> G[Business Impact Scoring]
    G --> H[Prioritization Engine]
    H --> I[Weekly Insight Report]
    H --> J[Slack Alert: New Urgent Themes]
    H --> K[Productboard / Jira Sync]
```

---

## Proposed Component Breakdown

| Component | Technology Options | Responsibility |
|-----------|-------------------|----------------|
| **Ingestion** | Intercom API, Typeform, G2 API, App Store Connect, Gong API, CSV upload | Pull feedback from all channels |
| **Normalization** | Python `pydantic`, `langdetect` | Unify schema: `text, source, user_id, timestamp, metadata` |
| **Deduplication** | MinHash LSH, embedding similarity | Remove duplicate submissions, same-user repeats |
| **PII Redaction** | Presidio, spaCy NER | Strip names, emails, accounts before LLM |
| **Theme Extraction** | Claude 3.5 Sonnet / GPT-4o | Extract atomic themes per feedback item |
| **Clustering** | Sentence Transformers + HDBSCAN / k-means | Group semantically similar themes |
| **Impact Scoring** | Weighted formula (see below) | Quantify business urgency |
| **Delivery** | Slack, Email, Notion, Productboard API, Linear API | Push insights to workflow tools |

---

## Proposed Data Schemas

### Unified Feedback Input
```json
{
  "feedback_id": "fb_abc123",
  "source": "intercom",
  "source_id": "conv_456",
  "user": {
    "id": "usr_789",
    "tier": "Enterprise",
    "arr": 45000,
    "tenure_months": 18,
    "segment": "B2B SaaS"
  },
  "submitted_at": "2024-06-15T10:30:00Z",
  "text": "The new dashboard loads so slowly that my team avoids it. We need bulk export to CSV which has been requested for 6 months.",
  "language": "en",
  "metadata": {
    "conversation_url": "https://app.intercom.com/...",
    "tags": ["dashboard", "performance"]
  }
}
```

### Theme Output
```json
{
  "theme_id": "thm_dashboard_performance",
  "label": "Dashboard Load Performance",
  "description": "Users report slow loading times on the new dashboard, causing avoidance and workflow disruption.",
  "feedback_count": 47,
  "unique_users": 31,
  "sentiment": {
    "avg_score": -0.72,
    "distribution": {"negative": 38, "neutral": 7, "positive": 2}
  },
  "urgency_signals": {
    "explicit_urgency": 12,
    "churn_risk_mentions": 5,
    "workaround_mentions": 18
  },
  "business_impact": {
    "affected_arr": 1420000,
    "affected_users": 31,
    "enterprise_count": 8,
    "score": 0.84
  },
  "representative_quotes": [
    "The new dashboard loads so slowly that my team avoids it...",
    "Dashboard takes 30+ seconds to render, unusable for daily standups"
  ],
  "related_themes": ["thm_bulk_export", "thm_dashboard_ux"],
  "trend": "increasing",
  "first_seen": "2024-04-01",
  "last_seen": "2024-06-15"
}
```

---

## Proposed Technical Approach

### 1. Theme Extraction (LLM) — Design
- **Atomic themes**: Each feedback → 1-5 granular themes (not broad categories)
- **Tool-use / JSON Schema**: Enforced structured output
- **Few-shot**: 5 examples covering feature requests, bugs, UX friction, pricing, churn
- **Temperature**: 0.1 for consistency

### 2. Semantic Clustering — Design
- **Embeddings**: `sentence-transformers/all-MiniLM-L6-v2` (fast, 384-dim)
- **Algorithm**: HDBSCAN (discovers variable-density clusters, handles noise)
- **Parameters**: `min_cluster_size=3, min_samples=2`
- **Post-processing**: LLM assigns human-readable label to each cluster

### 3. Business Impact Scoring Formula — Design

```
Impact_Score = 
  0.35 * (Affected_ARR / Max_Affected_ARR) +
  0.25 * (Affected_Users / Max_Affected_Users) +
  0.20 * (Enterprise_Count / Total_Enterprise_Users) +
  0.10 * (Churn_Risk_Mentions / Feedback_Count) +
  0.10 * (Sentiment_Negative_Weight)
```

**Thresholds:**
- `>= 0.75`: Critical (Slack alert + roadmap candidate)
- `0.50-0.75`: High (Weekly report highlight)
- `0.25-0.50`: Medium (Trend tracking)
- `< 0.25`: Low (Archive)

### 4. Trend Detection — Design
- **Week-over-week**: Compare theme volume, sentiment, affected ARR
- **Velocity**: `Δ(feedback_count) / Δ(time)` → accelerating/decelerating
- **Seasonality adjustment**: Rolling 4-week baseline

### 5. Deduplication Strategy — Design
- **Exact**: Same user + same text hash within 7 days
- **Near-duplicate**: MinHash LSH (Jaccard > 0.85) across all users
- **Semantic duplicate**: Embedding cosine > 0.95 + same theme cluster

### 6. PII Protection — Design
```python
# Redaction before LLM
entities = ["PERSON", "EMAIL", "PHONE", "CREDIT_CARD", "US_SSN", "ORG"]
text = presidio_analyzer.analyze(text, entities)
text = presidio_anonymizer.anonymize(text, entities)
```

---

## Repository Status

| Component | Status |
|-----------|--------|
| Architecture & system design | ✅ Documented |
| Data models & schemas | ✅ Specified |
| Scoring formula & clustering approach | ✅ Designed |
| Implementation code | ❌ **Not implemented** |
| Tests | ❌ **Not implemented** |
| Deployment configs | ❌ **Not implemented** |
| CI/CD | ❌ **Not implemented** |

---

## What Exists in This Repo

- `README.md` — This document
- `architecture.mmd` — Mermaid architecture diagram
- `AI_USAGE.md` — AI usage disclosure

---

## What Does Not Exist (But Was Previously Listed)

The following were listed in a previous version but **do not exist** in this repository:
- `code/` folder with implementation
- `docs/` folder with detailed specs
- `tests/` folder
- `requirements.txt`
- `sample_data/` folder
- Deployment configurations

---

## Next Steps to Implement

If you were to build this, the implementation would require:
1. Multi-source ingestion clients (Intercom, Typeform, G2, App Store, Gong APIs)
2. PII redaction pipeline (Presidio or spaCy NER)
3. LLM integration with structured output for atomic theme extraction
4. Embedding generation + HDBSCAN clustering pipeline
5. Business impact scoring engine with ARR-weighted formula
6. Trend detection and velocity calculation
7. Delivery integrations (Slack, Productboard, Linear, Jira APIs)
8. Evaluation harness for theme quality and scoring accuracy

---

## Author

**Darren Kyle G. Espino** — Mechanical Engineering Graduate, aspiring AI Automation Specialist  
[GitHub](https://github.com/chainsup4-collab) | [Portfolio Index](https://github.com/chainsup4-collab/ai-automation-portfolio-index)

---

## License

MIT License