# AI-Assisted Development Disclosure

This repository showcases a unified customer feedback aggregation and intelligence pipeline. This document discloses the development methodology used.

## Methodology: Human-in-the-Loop AI Engineering

This project was architected, directed, and verified by me, while implementation was accelerated using AI pair programming tools (**Claude Code**, **Claude 3.5 Sonnet**).

### 🛠 My Responsibilities (The Specialist)
*   **System Architecture**: Multi-source ingestion → normalization → PII redaction → theme extraction → semantic clustering → business scoring → delivery.
*   **Business Impact Scoring Formula**: Designed the weighted ARR/user/enterprise/sentiment/urgency formula and prioritization thresholds.
*   **Clustering Strategy**: Specified HDBSCAN over k-means for variable-density theme discovery; defined embedding model selection criteria.
*   **PII & Compliance**: Architected redaction-before-LLM pipeline with audit logging; GDPR/CCPA deletion workflows.
*   **Deduplication Logic**: Defined exact, near-duplicate (MinHash), and semantic (embedding) deduplication tiers.
*   **Documentation**: Requirements, data flow, security, cost analysis, and scoring model rationale.

### 🤖 AI Agent Responsibilities (The Accelerator)
*   **Boilerplate**: Project scaffolding, requirements, Docker, CI/CD configs.
*   **Integration Clients**: Intercom, Typeform, G2, App Store, Gong API wrappers.
*   **Processing Modules**: Deduplicator, PII redactor (Presidio wrapper), clusterer (HDBSCAN wrapper).
*   **Delivery Adapters**: Slack, Email, Productboard, Linear/Jira sync clients.
*   **Prompt Templates**: Initial extraction prompts refined by me for atomic theme output.
*   **Test Scaffolding**: Unit test structure for deduplication, scoring, clustering stability.

---
*All code reviewed, tested, and validated by me prior to commit.*