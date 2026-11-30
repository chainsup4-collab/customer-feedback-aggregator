# Unified Customer Feedback Aggregator (UCFA)

**AI Automation Specialist Portfolio Project**

> An end-to-end pipeline that ingests unstructured feedback from multiple channels (email, surveys, reviews, support tickets), clusters themes using LLM-powered semantic analysis, quantifies sentiment and urgency, and generates prioritized product roadmaps and executive summaries.

---

## 🎯 Business Problem

Customer voice is fragmented across **7+ channels**: Intercom tickets, NPS surveys, G2 reviews, App Store reviews, sales call transcripts, churn surveys, and social media.

Product teams struggle with:
- **Volume**: 500-5000+ pieces of feedback/month
- **Bias**: Loudest customers drown out patterns
- **Latency**: Manual tagging takes 2-3 weeks; insights are stale
- **Actionability**: "Negative sentiment" isn't a roadmap item

## 💡 Solution Overview

An automated pipeline that normalizes feedback, extracts themes with semantic clustering, quantifies business impact, and delivers prioritized insights weekly.

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Feedback Processed | 200/mo (manual sample) | 5,000/mo (full corpus) | **25x coverage** |
| Theme Discovery | Biased manual tags | Semantic clustering | **Unbiased, emergent themes** |
| Insight Latency | 2-3 weeks | 6 hours (daily) / 24h (weekly) | **50x faster** |
| PM Confidence | "Gut feel" | Revenue-weighted scoring | **Data-driven prioritization** |

---

## 🏗️ System Architecture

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

### Component Breakdown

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

## 📋 Unified Feedback Schema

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

### Theme Output Schema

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

## ⚙️ Technical Implementation Details

### 1. Theme Extraction (LLM)
- **Atomic themes**: Each feedback → 1-5 granular themes (not broad categories)
- **Tool-use / JSON Schema**: Enforced structured output
- **Few-shot**: 5 examples covering feature requests, bugs, UX friction, pricing, churn
- **Temperature**: 0.1 for consistency

### 2. Semantic Clustering
- **Embeddings**: `sentence-transformers/all-MiniLM-L6-v2` (fast, 384-dim)
- **Algorithm**: HDBSCAN (discovers variable-density clusters, handles noise)
- **Parameters**: `min_cluster_size=3, min_samples=2`
- **Post-processing**: LLM assigns human-readable label to each cluster

### 3. Business Impact Scoring Formula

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

### 4. Trend Detection
- **Week-over-week**: Compare theme volume, sentiment, affected ARR
- **Velocity**: `Δ(feedback_count) / Δ(time)` → accelerating/decelerating
- **Seasonality adjustment**: Rolling 4-week baseline

### 5. Deduplication Strategy
- **Exact**: Same user + same text hash within 7 days
- **Near-duplicate**: MinHash LSH (Jaccard > 0.85) across all users
- **Semantic duplicate**: Embedding cosine > 0.95 + same theme cluster

### 6. PII Protection
```python
# Redaction before LLM
entities = ["PERSON", "EMAIL", "PHONE", "CREDIT_CARD", "US_SSN", "ORG"]
text = presidio_analyzer.analyze(text, entities)
text = presidio_anonymizer.anonymize(text, entities)
```

---

## 🚀 Deployment Options

| Environment | Compute | Est. Monthly Cost (5k feedback/mo) |
|-------------|---------|-----------------------------------|
| **Lightweight** | GitHub Actions daily + SQLite + sentence-transformers local | $0-10 |
| **Serverless** | Cloud Run daily + Vertex AI embeddings + Cloud SQL | $20-50 |
| **Managed** | Snowflake Cortex / Databricks + LLM endpoint | $100-300 |

---

## 📁 Repository Structure

```
customer-feedback-aggregator/
├── README.md
├── architecture.mmd
├── docs/
│   ├── requirements.md
│   ├── data_flow.md
│   ├── security.md
│   ├── cost_analysis.md
│   └── scoring_model.md
├── code/
│   ├── config/
│   │   └── sources.yaml
│   ├── ingestion/
│   │   ├── intercom_client.py
│   │   ├── survey_client.py
│   │   ├── review_client.py
│   │   └── normalizer.py
│   ├── processing/
│   │   ├── deduplicator.py
│   │   ├── pii_redactor.py
│   │   ├── theme_extractor.py
│   │   └── clusterer.py
│   ├── intelligence/
│   │   ├── prompts.py
│   │   ├── scorer.py
│   │   └── trend_detector.py
│   ├── delivery/
│   │   ├── report_generator.py
│   │   ├── slack_notifier.py
│   │   └── productboard_sync.py
│   └── pipeline/
│       ├── orchestrator.py
│       └── scheduler.py
├── tests/
│   ├── test_deduplication.py
│   ├── test_scoring.py
│   └── test_clustering.py
├── sample_data/
│   ├── raw_feedback.jsonl
│   ├── themes_output.json
│   └── weekly_report.md
├── requirements.txt
└── AI_USAGE.md
```

---

## 📊 Sample Weekly Insight Report (LLM-Generated)

```markdown
# Weekly Customer Insights — Week 24 (Jun 10-16)

## 🔴 Critical Themes (Action This Week)

### 1. Dashboard Load Performance (Score: 0.84 ↗️ +12%)
- **31 users, $1.42M ARR affected** (8 Enterprise)
- **Sentiment**: -0.72 avg; 5 churn-risk mentions
- **Top quote**: "Dashboard takes 30+ seconds to render, unusable for daily standups"
- **Related**: Bulk Export Request (0.71), Dashboard UX (0.43)
- **Recommendation**: Eng team to profile dashboard queries; PM to scope quick-win caching

### 2. SSO/SAML Configuration Failures (Score: 0.79 NEW ↗️)
- **12 users, $890K ARR** — all Enterprise trials
- **Pattern**: New trial users hit SAML config errors → block activation
- **Recommendation**: Urgent fix before Q3 renewals; add to sprint

## 🟡 High Themes (Roadmap Candidates)

### 3. Bulk Export to CSV (Score: 0.71 ↗️ +8%)
- **18 users, $620K ARR** — consistent request for 6+ months
- **Workaround mentions**: 18 users manually copying data
- **Recommendation**: Scope for Q3; high willingness-to-pay signal

### 4. Mobile App Push Notifications (Score: 0.63)
- **42 users** — growing from mobile-first segments
- **Trend**: 3x mentions vs. 4 weeks ago

## 🟢 Emerging / Trending

### 5. AI Summary Accuracy (Score: 0.41 ↗️ +45% WoW)
- **New theme**: Users report hallucinations in auto-summaries
- **Watch**: Could escalate quickly if accuracy drops further

## 📈 Strategic Trends (4-Week View)
- **Performance complaints** up 34% (dashboard + API latency)
- **Enterprise onboarding friction** (SSO, provisioning) — 3 new themes
- **AI feature feedback** shifting from "excitement" → "reliability concerns"

## 🎯 Recommended PM Actions
1. **This sprint**: Dashboard performance + SSO fixes (protect $2.3M ARR)
2. **Q3 Planning**: Bulk export + mobile notifications (high ARR, clear scope)
3. **Research**: AI summary quality audit (emerging risk)
```

---

## 🛠️ Getting Started

```bash
git clone <repo-url>
cd customer-feedback-aggregator
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m code.pipeline.orchestrator --config code/config/sources.yaml --dry-run
```

---

## 🔐 Security & Compliance

- **PII Redaction**: Before any LLM call; audit logged
- **Data Residency**: Process in-region; no cross-border without consent
- **Retention**: Raw feedback 30 days; themes 2 years; user identifiers hashed
- **Access Control**: Role-based (PM: full, Eng: themes only, Exec: summary only)
- **GDPR/CCPA**: Deletion pipeline for user data requests

---

## 🧪 Testing Strategy

| Test Type | Focus |
|-----------|-------|
| Unit | Deduplication logic, scoring math, clustering stability |
| Integration | Mocked source → normalize → extract → cluster → score |
| Regression | Theme label consistency across runs (embedding drift) |
| Load | 10k feedback items in < 15 min |

---

## 📈 Future Enhancements

- [ ] Sales call transcript ingestion (Gong/Chorus API)
- [ ] Competitive mention detection ("I wish we had X like Competitor")
- [ ] Churn prediction model (theme trajectory + usage data)
- [ ] Auto-generated release notes from resolved themes
- [ ] Customer health score integration

---

## 👤 Author

**Darren** — AI Automation Specialist  
[GitHub](https://github.com/chainsup4-collab)

---

*This repository demonstrates production-grade NLP pipeline design: multi-source ingestion, PII-safe LLM processing, semantic clustering, business-weighted prioritization, and stakeholder-ready delivery.*