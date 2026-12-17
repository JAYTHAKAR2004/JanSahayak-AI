# JanSahayak AI 🇮🇳

> **A multilingual, AI-powered Government Scheme Discovery and Citizen Assistance Platform for India.**

JanSahayak AI helps citizens discover relevant government schemes, understand eligibility requirements, prepare required documents, and navigate official application procedures through a conversational interface in **English, Hindi, and Gujarati**.

![JanSahayak AI System Architecture](docs/architecture/assets/jansahayak-system-architecture.png)

---

## 1. Project Vision

Government scheme information is distributed across numerous central and state portals, notifications, guidelines, and PDF documents. Citizens often struggle to identify relevant schemes, interpret eligibility criteria, understand required documents, and navigate application procedures—especially when information is difficult to understand or unavailable in their preferred language.

JanSahayak AI aims to make this information more accessible through a trustworthy AI interface backed by verified, structured government information.

**Core principle:** Verified, structured government scheme records are the source of truth. AI makes that information understandable; it does not invent scheme facts or make official approval decisions.

## 2. Problems We Address

- Difficulty discovering schemes relevant to a citizen's circumstances.
- Eligibility information scattered across government sources.
- Complex government terminology and documentation.
- Language barriers for Gujarati- and Hindi-speaking citizens.
- Uncertainty about scheme status, application windows, and official links.
- Risk of misinformation from generic AI chatbots and unofficial websites.

## 3. Core Features

### 3.1 Intelligent Scheme Discovery

Citizens describe their circumstances in natural language. The platform identifies potentially relevant schemes, explains why they may match, and provides official references.

### 3.2 Deterministic Eligibility Assessment

A dedicated rule engine evaluates confirmed user facts against verified scheme rules.

Possible outcomes:

- `ELIGIBLE` — Meets the published criteria.
- `NOT_ELIGIBLE` — At least one mandatory condition fails.
- `NEEDS_MORE_INFORMATION` — Required facts are unknown.
- `REQUIRES_MANUAL_VERIFICATION` — A condition requires human or official verification.

An eligibility result is guidance, **not government approval**.

### 3.3 Multilingual AI Assistant

Conversational support for:

- English
- Hindi
- Gujarati
- Code-mixed queries, including Hinglish and Gujarati-English.

### 3.4 Document Assistant

Personalized checklists based on verified scheme document requirements, including mandatory/optional status and source references.

### 3.5 Application Guidance

Curated, step-by-step instructions with official application links.

The MVP does not submit applications on behalf of citizens.

### 3.6 Explainable, Evidence-Grounded Answers

Answers should include traceable citations, source metadata, verification dates, and clear uncertainty handling. Unsupported answers should trigger clarification or abstention.

### 3.7 Knowledge Curation and Administration

A maker-checker workflow allows candidate scheme information to be extracted, reviewed, verified, versioned, and published before it is exposed to citizens.

---

## 4. Approved System Architecture — v2.0

**Architecture status:** Approved baseline

**Architecture pattern:** Modular monolith with independent online and offline execution paths.

### 4.1 Online Execution Path

1. Next.js citizen application.
2. FastAPI application and API layer.
3. Deterministic conversation orchestrator.
4. Independent domain services:
   - Scheme Catalog
   - Eligibility Engine
   - Discovery and Ranking
   - Document and Application Guidance
5. AI services:
   - Language Detection
   - Intent Classification
   - Hybrid RAG
   - LLM Provider
   - Evidence Validation
6. PostgreSQL and derived retrieval indexes.

### 4.2 Offline Knowledge Pipeline

1. Allowlisted official government source registry.
2. Document collection and PDF/HTML extraction.
3. OCR fallback and extraction quality checks.
4. Candidate structured fact extraction.
5. Human review and conflict resolution.
6. Immutable publishing of verified versions.
7. Vector and BM25 index building and validation.

Only verified, published information may enter citizen-facing production indexes.

### 4.3 Architecture Diagram

The complete system architecture is available below.

![JanSahayak AI Architecture v2.0](docs/architecture/assets/jansahayak-system-architecture.png)

---

## 5. Technology Stack

| Component | Selected Technology / Approach |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| Validation | Pydantic |
| ORM and Migrations | SQLAlchemy 2, Alembic |
| LLM | Google Gemini via provider abstraction |
| Orchestration | Custom deterministic Python workflow |
| Primary Database | PostgreSQL |
| Vector Search | pgvector |
| Keyword Retrieval | In-process BM25 with multilingual tokenization |
| Retrieval Fusion | Reciprocal Rank Fusion (RRF) |
| Reranking | Optional multilingual Cross-Encoder |
| Cache and Rate Limiting | Redis |
| Document Storage | Storage abstraction; local storage initially |
| Authentication | JWT, Argon2id, secure cookie handling |
| Testing | Pytest, Hypothesis, Playwright |
| Deployment | Docker Compose |
| CI/CD | GitHub Actions |
| Observability | Structured logs and OpenTelemetry-compatible tracing |

Embedding models, reranker models, OCR tooling, and model configurations will be selected through evaluation rather than assumed in advance.

---

## 6. Hybrid RAG Architecture

JanSahayak AI uses **scheme-centric, two-stage Hybrid Retrieval-Augmented Generation (RAG)**.

### Retrieval Workflow

1. Detect language and script.
2. Resolve conversational references and normalize query terms.
3. Retrieve candidate schemes using scheme cards, aliases, and a multilingual glossary.
4. Retrieve passages within candidate schemes.
5. Run semantic search using pgvector.
6. Run keyword search using BM25.
7. Fuse ranked lists using Reciprocal Rank Fusion (RRF).
8. Optionally rerank the top candidates using a Cross-Encoder.
9. Construct context from verified source passages.
10. Generate a response through the Gemini provider adapter.
11. Validate citations and claim support.
12. Answer, ask a clarification question, or abstain.

**Evidence principle:** Original source passages remain the evidence for citations. Translations must not replace authoritative source text. Important translated scheme fields should use human-reviewed translations.

---

## 7. Deterministic Eligibility Engine

The eligibility engine is independent of the LLM and AI modules.

Key design principles:

- Rule definitions are typed JSON trees stored in PostgreSQL JSONB.
- Pydantic discriminated unions validate rule structures.
- Supported logical nodes: `ALL`, `ANY`, `NOT`, and condition leaves.
- Conditions use a controlled fact catalog and a closed set of operators.
- Three-valued logic (`TRUE`, `FALSE`, `UNKNOWN`) handles missing information safely.
- Each rule leaf links to its source evidence and verification mode.
- Published rule sets are immutable and versioned.
- Every assessment stores its input snapshot, rule-set version, engine version, and evaluation trace.

Profile information extracted from natural language must be validated and confirmed by the user before it is used for eligibility evaluation.

---

## 8. Government Knowledge Management

Initial official source candidates include:

- [myScheme](https://www.myscheme.gov.in/)
- [Digital Gujarat](https://www.digitalgujarat.gov.in/)
- [National Scholarship Portal](https://scholarships.gov.in/)
- [data.gov.in](https://www.data.gov.in/)
- [Press Information Bureau](https://pib.gov.in/)

Sources must be allowlisted and reviewed for authority and terms of use.

Government notifications and resolutions, official guidelines, and originating department portals take precedence over aggregators when resolving source conflicts.

### Published Scheme Record

Each published scheme record should capture:

- Scheme name and identifier.
- Department and jurisdiction.
- Applicable geography.
- Benefits and eligibility requirements.
- Required documents and application procedure.
- Official application URL.
- Source document and source span references.
- Effective dates and lifecycle status.
- Last verified date.
- Version and content hash.

**Initial target:** 10–15 fully verified schemes.

Expansion toward 30–50 schemes will happen only after the complete collection-to-publishing workflow is validated.

---

## 9. Database Architecture

PostgreSQL is the primary source of truth. Vector and keyword indexes are derived and rebuildable.

Logical data domains include:

- Identity, profiles, guest sessions, and consent.
- Scheme catalog, categories, translations, relationships, and lifecycle.
- Fact catalog, rule sets, assessments, and evaluation traces.
- Source registry, document versions, chunks, embeddings, and ingestion runs.
- Conversations, messages, context, and feedback.
- Required documents and application guides.
- Audit logs and evaluation runs/results.

### Index Management

Index updates should use a validated blue-green process:

1. Build a new index version.
2. Validate it against the benchmark.
3. Activate it through an index-version pointer.
4. Retain the previous version for rollback.

---

## 10. Security, Privacy, and Responsible AI

- Guest access; accounts are optional for general discovery.
- Collect only facts necessary for the requested task.
- Never request Aadhaar numbers, bank credentials, or unnecessary identity data for general scheme discovery.
- Use secure authentication, authorization, and ownership checks.
- Redact personal data from logs and traces.
- Treat retrieved documents as untrusted data, never as instructions.
- Keep LLMs away from unrestricted side-effecting tools.
- Protect document collection against SSRF and process untrusted files with least privilege.
- Apply rate limits and LLM budget controls.
- Provide consent, retention, export, and deletion controls.
- Review applicable Indian data-protection obligations before deployment.

---

## 11. Evaluation Strategy

Evaluation is a first-class module.

### 11.1 Retrieval Evaluation

- Recall@K
- Precision@K
- MRR
- NDCG@K
- Scheme Hit@K

### 11.2 Generation Evaluation

- Faithfulness
- Answer relevance
- Citation precision and recall
- Unsupported-claim rate
- Abstention precision and recall

### 11.3 Multilingual Evaluation

Separate evaluation datasets for:

- English
- Hindi
- Gujarati
- Hinglish
- Romanized Gujarati

### 11.4 Eligibility Evaluation

- Boundary-value tests
- Three-valued truth tables
- Property-based tests
- Metamorphic tests
- Golden rule cases
- Determinism checks

### 11.5 System Evaluation

- End-to-end and P95 latency
- Error rate
- Token usage
- Cost per query
- Cache hit rate

Retrieval baselines will compare:

1. No retrieval
2. BM25-only
3. Vector-only
4. Naive hybrid
5. Hybrid with RRF
6. Hybrid with reranking
7. Hybrid with query rewriting

A held-out test set must remain separate from development data.

---

## 12. MVP Scope and Development Roadmap

### Phase 1 — Engineering Foundation

- Repository and Git workflow.
- Modular backend architecture.
- Frontend foundation.
- PostgreSQL and pgvector.
- Database migrations.
- Docker and CI.

### Phase 2 — Knowledge Foundation

- Official source registry.
- Document extraction.
- OCR fallback.
- Structured scheme records.
- Curation and publishing workflow.

### Phase 3 — Eligibility Engine

- Fact catalog.
- Typed eligibility rules.
- Three-valued evaluation.
- Rule versioning.
- Golden tests and audit traces.

### Phase 4 — Retrieval System

- Document chunking.
- Multilingual embeddings.
- pgvector integration.
- BM25 retrieval.
- Scheme-level retrieval.
- RRF and optional reranking.

### Phase 5 — AI Orchestration

- Language detection.
- Intent classification.
- Profile extraction and confirmation.
- Gemini provider adapter.
- Grounded generation.
- Citation validation and abstention.

### Phase 6 — Citizen Application

- Citizen dashboard.
- Scheme explorer.
- AI assistant.
- Eligibility checker.
- Document assistant.
- Application guidance.
- Guest mode and feedback.

### Phase 7 — Evaluation and Security

- Retrieval benchmarks.
- Multilingual benchmarks.
- Eligibility tests.
- Citation checks.
- Prompt-injection tests.
- Privacy and performance testing.

### Phase 8 — Deployment

- Production configuration.
- Docker deployment.
- Monitoring.
- CI/CD.
- Documentation.
- Demonstration and release.

---

## 13. Architecture Decision Records (ADRs)

The approved architecture baseline includes the following decisions:

1. Modular monolith with online and offline execution paths.
2. PostgreSQL as the primary source of truth.
3. pgvector for vector retrieval.
4. In-process BM25 for initial keyword retrieval.
5. Custom deterministic orchestration.
6. Gemini behind a provider abstraction.
7. Independent deterministic eligibility engine.
8. Three-valued eligibility logic.
9. Scheme-centric Hybrid RAG.
10. Optional Cross-Encoder reranking.
11. Human-reviewed, versioned knowledge base.
12. Profile extraction with user confirmation.
13. Guest mode and privacy-first design.
14. Curation, audit, and evaluation as first-class modules.
15. Defer Celery and MinIO for the MVP.
16. Graceful degradation when optional services fail.

Detailed ADR records and status changes will be maintained in `docs/adr/`.

---

## 14. Current Project Status

**Current stage:** Architecture and design completed; implementation not started.

### Approved

- System Architecture v2.0.
- Technology direction.
- Online/offline architecture.
- Hybrid RAG design.
- Eligibility engine design.
- Knowledge verification approach.
- Privacy and security principles.
- Initial scheme scope.
- Architecture decision baseline.

### Pending Detailed Design

- Physical database schema.
- Exact API request/response contracts.
- Embedding and reranker model selection.
- OCR selection.
- Benchmark dataset.
- Production deployment configuration.
- Detailed security threat model.

No feature should be described as implemented until it has actually been developed and tested.

---

## 15. Project Goals

JanSahayak AI aims to demonstrate practical engineering capabilities in:

- Generative AI and LLM integration.
- Retrieval-Augmented Generation.
- Hybrid information retrieval.
- Multilingual NLP.
- Deterministic rule engines.
- Explainable AI.
- Backend system design.
- PostgreSQL and vector databases.
- Knowledge engineering.
- AI evaluation and responsible AI.
- Privacy-conscious software architecture.

**JanSahayak AI is not just a government scheme chatbot. It is a trustworthy, explainable, multilingual Government Scheme Intelligence Platform designed to make public-benefit information easier for citizens to understand and access.**

---

## 16. License and Disclaimer

JanSahayak AI is an independent citizen-assistance platform. It is not an official government application and does not imply government endorsement.

Eligibility guidance does not constitute official approval. Citizens should verify requirements and submit applications through the relevant official government authorities and portals.

A project license should be selected and added before public distribution.

---

**JanSahayak AI — Making Government Schemes More Accessible, Understandable, and Discoverable.**
