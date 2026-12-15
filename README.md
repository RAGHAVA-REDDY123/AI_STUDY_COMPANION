# AI Study Companion — Grounded RAG, Adaptive Mastery & Agentic Tutoring Platform

> **Full-Stack Production AI System** combining **Project-Isolated Hybrid RAG**, **SSE Token Streaming**, **Controlled Agentic Tool Calling**, **Adaptive Knowledge Tracing**, **Automated Repeated-Mistake Remediation**, and **End-to-End AI Observability & Evaluation**.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-pgvector_HNSW-4169E1?logo=postgresql&logoColor=white)
![Gemini](https://img.shields.io/badge/LLM-Google_Gemini_Flash-4285F4?logo=google&logoColor=white)
![FastEmbed](https://img.shields.io/badge/Embeddings-BGE--small--en--v1.5_(384d)-FF6F00)
![Celery](https://img.shields.io/badge/Workers-Celery_%2B_Redis-37814A?logo=celery&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions_%2B_Docker-2088FF?logo=githubactions&logoColor=white)

---

## WATCH THE DEMO VIDEO OF THE APPLICATION : [CLICK_HERE](https://drive.google.com/file/d/1sf-_cbnv-mlz15gTbFaws9qWUKDpqKH1/view?usp=sharing)
## Executive Summary

Most AI study tools are stateless prompt wrappers that suffer from **context loss**, **ungrounded hallucinations**, **cross-document leakage**, and **zero visibility into cost, latency, or retrieval quality**.

**AI Study Companion** is engineered as a **closed-loop AI learning system** that unifies document ingestion, evidence-grounded tutoring, adaptive assessment, longitudinal mastery modeling, and automated remediation into a single, observable pipeline:

```mermaid
flowchart LR
    A["Create Space and Project"] --> B["Upload PDF Material"]
    B --> C["Async PyMuPDF + BGE-small Indexing"]
    C --> D["Hybrid RAG Tutor (SSE + Citations + Tools)"]
    D --> E["Adaptive Quiz (MCQ + Open-Ended Rubric)"]
    E --> F["Damped EMA Mastery Update"]
    F -->|"2+ Consecutive Mistakes"| G["Async Cognitive Diagnosis Worker"]
    F --> H["Growth Trajectory & Next-Step Recommendations"]
    G --> H
    H --> I["Personalized Exam Cheat Sheet"]
    I --> D
```

### What Makes This System Production-Grade (AI Engineering Highlights)

* **Strict Multi-Tenant Vector Isolation:** Every vector and full-text query enforces `WHERE project_id = CAST(:project_id AS uuid)` at the SQL layer *before* top-$K$ ranking—mathematically preventing cross-project leakage even when another project holds semantically closer chunks.
* **Hybrid Dense + Sparse Retrieval with RRF:** Combines local CPU-optimized `BAAI/bge-small-en-v1.5` (384-dim) cosine similarity via `pgvector` HNSW indexes with PostgreSQL Full-Text Search (`ts_rank_cd`), fused via **Reciprocal Rank Fusion** ($k = 60$).
* **Zero-Hallucination Guardrails:** Enforces an evidence sufficiency threshold ($\text{sim} \ge 0.35$ or $\text{fts} > 0.05$) for **calibrated refusal**, XML prompt-boundary isolation against prompt injection, and post-generation regex + metadata cross-verification (`CitationService`) so cited page numbers always match retrieved chunks.
* **Controlled Agentic Tool Calling:** Streams structured tool executions (`check_concept_mastery`, `search_study_materials`, `trigger_remedial_quiz`, `record_learner_preference`) over Server-Sent Events (SSE) with real-time interactive UI widgets.
* **Resilient LLM Abstraction & FinOps Telemetry:** Unified `AIProvider` / `AIService` layer with prioritized model fallback, bounded exponential backoff with jitter, error taxonomy (`AIErrorType`), secret redaction, token/USD cost tracking, and `request_id`-correlated `AIUsageLog` + `RetrievalLog` traces.
* **Automated Evaluation & Regression Suite:** 44 curated benchmark cases across Tutor, Retrieval, Assessment, and Recommendation domains with Recall@K, Precision@K, MRR, Groundedness, Citation Correctness, and run-to-run regression detection ($> 2\%$ drop alerts).

---

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Core AI Pipelines & Data Flows](#core-ai-pipelines--data-flows)
3. [AI Engineering & Reliability Patterns](#ai-engineering--reliability-patterns)
4. [Evaluation & Regression Framework](#evaluation--regression-framework)
5. [Core Product Capabilities](#core-product-capabilities)
6. [Architectural Decisions & Trade-offs](#architectural-decisions--trade-offs)
7. [Tech Stack](#tech-stack)
8. [Repository Structure](#repository-structure)
9. [Quickstart Setup](#quickstart-setup)
10. [Testing, CI/CD & Production Deployment](#testing-cicd--production-deployment)
11. [API & SSE Endpoints Reference](#api--sse-endpoints-reference)
12. [Documentation & Production Roadmap](#documentation--production-roadmap)

---

## System Architecture

The platform follows a decoupled, container-ready **3-Tier Architecture** designed for asynchronous ingestion, low-latency SSE streaming, and ACID-consistent relational + vector storage.

```mermaid
flowchart TB
    subgraph Client["Presentation Layer (Port 3000)"]
        NextUI["Next.js 14 App Router + TypeScript + Tailwind + Recharts"]
        PDFModal["In-Browser PDF & Grounded Proof Viewer"]
    end

    subgraph Ingress["Reverse Proxy / Ingress"]
        Nginx["Nginx (proxy_buffering off for SSE, Gzip, Security Headers)"]
    end

    subgraph Backend["Application & AI Orchestration Layer (Port 8000)"]
        FastAPI["FastAPI Async ASGI + Pydantic v2 + JWT RBAC"]
        AISvc["AIService & GeminiProvider (Fallback, Retry, Cost & Telemetry)"]
        RAG["RetrievalService (Hybrid pgvector + FTS + RRF)"]
        Tutor["TutorService (SSE Stream + Tools + CitationService)"]
        QuizEng["AdaptiveEngine + QuestionGenerator + AnswerEvaluator"]
        CheatEng["CheatSheetService (Personalized Exam Synthesizer)"]
    end

    subgraph AsyncPool["Asynchronous Worker Pool"]
        Redis["Redis 7 (Broker & Result Backend)"]
        Celery["Celery Workers / FastAPI BackgroundTasks"]
        Remediation["RemediationService (Repeated-Mistake Diagnosis)"]
    end

    subgraph Data["Persistence & Model Layer"]
        PG["PostgreSQL 16 + pgvector HNSW (m=16, ef_construction=64)"]
        FastEmbed["Local ONNX FastEmbed (BAAI/bge-small-en-v1.5, 384-dim)"]
        Gemini["Google Gemini Flash API (Text, Structured JSON, SSE)"]
    end

    NextUI --> Nginx
    PDFModal --> Nginx
    Nginx --> FastAPI
    FastAPI --> Tutor
    FastAPI --> QuizEng
    FastAPI --> CheatEng
    Tutor --> RAG
    Tutor --> AISvc
    QuizEng --> RAG
    QuizEng --> AISvc
    CheatEng --> AISvc
    FastAPI --> Redis
    Redis --> Celery
    Celery --> FastEmbed
    Celery --> PG
    QuizEng -->|"consecutive_mistakes >= 2"| Remediation
    Remediation --> RAG
    Remediation --> AISvc
    RAG --> FastEmbed
    RAG --> PG
    AISvc --> Gemini
    AISvc --> PG
```

---

## Core AI Pipelines & Data Flows

### 1. Asynchronous PDF Ingestion & Vector Indexing Pipeline

Uploaded PDFs are processed asynchronously with stage-level observability (`QUEUED` -> `EXTRACTING` -> `CHUNKING` -> `EMBEDDING` -> `INDEXING` -> `READY` / `FAILED`), idempotent chunk replacement, and SHA-256 deduplication.

```mermaid
flowchart LR
    U["PDF Upload"] --> H["SHA-256 File Hash Check"]
    H -->|"Duplicate READY"| R["Reuse Existing Material"]
    H -->|"New File"| E["PyMuPDF Page Extractor\n(Hyphenation Repair + Scanned Detection)"]
    E --> C["Semantic Chunking\n(Target: 400 chars, Min: 80, Max: 1000, Overlap: 50)"]
    C --> EM["FastEmbed BGE-small-en-v1.5\n(Batch 32, SHA-256 Cache, 384-dim Assertion)"]
    EM --> DB["PostgreSQL Bulk Upsert\n(AsyncpgVector + HNSW vector_cosine_ops)"]
    DB --> CON["Concept Seeding & BackgroundJob Log"]
    CON --> RD["Status: READY + ActivityEvent"]
```

* **Idempotency & Concurrency Safety:** `_active_ingestion_ids` prevents duplicate in-flight worker execution per `material_id`, while `BackgroundJob.idempotency_key` (`ingest_{material_id}`) and pre-insert chunk deletion guarantee clean retries without duplicate vectors.
* **Custom `AsyncpgVector` Type:** Subclasses `pgvector.sqlalchemy.Vector` to pass native Python lists directly to `asyncpg`'s binary vector codec, avoiding stringification overhead and enforcing strict 384-dimensionality.

### 2. Hybrid RAG & Grounded Streaming Tutor Sequence

The Tutor combines multi-turn conversational continuity with project-isolated hybrid retrieval, prompt-injection defense, SSE token streaming, tool execution, and citation verification.

```mermaid
sequenceDiagram
    autonumber
    actor Learner
    participant UI as Next.js Tutor UI
    participant API as FastAPI /tutor/chat (SSE)
    participant Ret as RetrievalService
    participant DB as PostgreSQL + pgvector
    participant LLM as AIService / Gemini Flash
    participant Cit as CitationService

    Learner->>UI: Submit query (+ conversation_id)
    UI->>API: POST /projects/{id}/tutor/chat
    API->>DB: Load last 6 messages + LearnerContext + weak concepts
    Note over API: Augment query if follow-up (< 10 words)
    API->>Ret: retrieve(project_id, query, top_k=20, final_k=6)
    Ret->>DB: SQL Vector Cosine (WHERE project_id = :id) + SQL FTS (ts_rank_cd)
    Ret->>Ret: Reciprocal Rank Fusion (k=60) + Evidence Gate
    Ret->>DB: Persist RetrievalLog (RRF scores, latencies, request_id)
    API-->>UI: event: init {conversation_id, request_id}

    alt Insufficient Evidence (best_sim < 0.35 and best_fts <= 0.05)
        API-->>UI: event: chunk (Calibrated Refusal)
        API-->>UI: event: citations [] & event: done
    else Sufficient Evidence Found
        API-->>UI: event: citations (preliminary retrieved sources)
        API->>LLM: Stream prompt with XML boundaries (<context_evidence>, <conversation_history>, <user_query>)
        loop Token Streaming
            LLM-->>API: Token chunk
            API-->>UI: event: chunk {text}
        end
        opt Tool Marker Detected or Intent Matched
            API-->>UI: event: tool_call {tool, arguments}
            API->>DB: Execute project-scoped tool (TutorToolsExecutor)
            API-->>UI: event: tool_result {tool, result}
        end
        API->>Cit: validate_citations_detailed(response, retrieved_metadata)
        API-->>UI: event: done {tokens, latency_ms}
        API->>DB: Persist Message, AIUsageLog & ActivityEvent
    end
```

### 3. Adaptive Assessment, Mastery & Automated Remediation Loop

Rather than static quizzes or naive "wrong answer -> easier question" logic, the assessment loop computes a multi-factor pedagogical priority score, grades open-ended answers with a 4-dimension rubric, updates mastery via damped EMA/Bayesian logic, and dispatches an async cognitive diagnosis worker on repeated errors.

```mermaid
flowchart TB
    Start["Start / Next Question"] --> Priority["AdaptiveEngine Priority Scoring\n0.35*mastery_gap + 0.25*error_signal + 0.15*recency\n+ 0.15*uncertainty + 0.10*importance - session_penalty"]
    Priority --> Diff["Difficulty Selection\n(EASY < 45% or >=2 errors | HARD >= 75% & >=70% acc | MEDIUM)"]
    Diff --> Gen["QuestionGenerator\n(Project RAG -> Gemini JSON -> Pydantic + Jaccard Dedup > 0.85)"]
    Gen --> Submit["Learner Submits Answer"]
    Submit --> Type{"Question Type?"}
    Type -->|"MCQ"| Det["Deterministic Exact Match\n(Zero LLM Latency/Cost)"]
    Type -->|"OPEN_ENDED"| Rubric["4-Factor AI Rubric Grader\n(Understanding, Accuracy, Relevance, Reasoning)"]
    Det --> Mastery["MasteryIntegration\nDamped EMA Update (Step bounded [-18, +18])\nAsymptotic Confidence + MasteryHistoryPoint"]
    Rubric --> Mastery
    Mastery --> Check{"consecutive_mistakes >= 2?"}
    Check -->|"Yes"| Worker["Async RemediationService\nDiagnoses Misconception -> Anchors PDF Citation\nUpdates LearnerContext & Emits Recommendation"]
    Check -->|"No"| Next["Advance Quiz / Update GrowthState\n(IMPROVING | STABLE | REQUIRING_ATTENTION)"]
```

---

## AI Engineering & Reliability Patterns

| Engineering Domain | Implementation in Codebase | Technical Details |
| :--- | :--- | :--- |
| **LLM Provider Abstraction** | [`provider.py`](backend/app/services/ai/provider.py), [`service.py`](backend/app/services/ai/service.py) | Abstract `AIProvider` decoupled from domain logic via `AIService`. `GeminiProvider` supports prioritized model fallback (`[configured_model, gemini-3.8-flash, gemini-3.6-flash, gemini-flash-latest]`), SSE stream parsing, and offline deterministic mocks when `GEMINI_API_KEY` is unset. |
| **Retry & Fault Taxonomy** | [`error_handler.py`](backend/app/services/ai/error_handler.py) | Classifies failures into `AIErrorType` (`RATE_LIMIT`, `QUOTA_EXCEEDED`, `TIMEOUT`, `PROVIDER_ERROR`, `STRUCTURED_OUTPUT_ERROR`, etc.). Applies bounded exponential backoff with jitter (`2.0s, 5.0s, 10.0s + U(0.1, 0.5)`) and redacts API keys/Bearer tokens before logging. |
| **Prompt Security & Versioning** | [`prompts.py`](backend/app/ai/prompts.py), [`context_builder.py`](backend/app/services/context_builder.py), [`config.py`](backend/app/core/config.py) | Wraps retrieved chunks and user inputs inside `<context_evidence>`, `<conversation_history>`, and `<user_query>` passive-data boundaries with explicit anti-injection directives. Tracks `PROMPT_VERSION_TUTOR` (`tutor_v1.0`), `PROMPT_VERSION_QUIZ` (`quiz_gen_v2.0`), `PROMPT_VERSION_EVAL` (`assessment_rubric_v1.0`), and `RETRIEVAL_VERSION` (`hybrid_rrf_v1.0_bge384`). |
| **Structured Output Guardrails** | [`question_validator.py`](backend/app/services/quiz/question_validator.py) | Strips markdown fences/brace noise, parses JSON via Pydantic (`RawMCQSchema`, `RawOpenEndedSchema`), normalizes A–D keys, rejects near-duplicate prompts (Jaccard similarity $> 0.85$), and retries up to 2 times with validation-error feedback before deterministic fallback. |
| **Citation Cross-Verification** | [`citation_service.py`](backend/app/services/citation_service.py) | Extracts `[Source: <Title> — Page <X>]` citations via regex and cross-checks every `(document_title, page_number)` pair against retrieved chunk metadata, computing `citation_correctness_score` and flagging any fabricated citations. |
| **Local Embedding Engine** | [`embedding_service.py`](backend/app/services/embedding_service.py) | Uses `fastembed` (ONNX Runtime) for `BAAI/bge-small-en-v1.5` (batch size 32) with SHA-256 content-hash caching, `sentence-transformers` fallback, deterministic 384-dim offline fallback, and strict dimension assertions. |
| **FinOps & AI Observability** | [`cost_calculator.py`](backend/app/services/ai/cost_calculator.py), [`context.py`](backend/app/services/ai/context.py), [`observability.py`](backend/app/models/observability.py) | `ai_request_scope` propagates `request_id`, `user_id`, `project_id`, and version tags across `AIUsageLog` and `RetrievalLog`, recording prompt/completion/total tokens, latency (ms), and per-model USD cost estimates. |

---

## Evaluation & Regression Framework

The `backend/evaluations/` subsystem treats LLM and retrieval quality as testable, versioned software components with persisted run history (`AIEvaluationRun`, `AIEvaluationResult`) and automated regression detection.

| Benchmark Suite | Dataset Size | Core Metrics & Assertions | Evaluator Module |
| :--- | :--- | :--- | :--- |
| **Tutor Evaluation** | 12 cases (`tutor_cases.json`) | **Accuracy** (keyword recall), **Citation Correctness**, **Groundedness** ($0.6 \cdot \text{Accuracy} + 0.4 \cdot \text{Citation}$), and **Calibrated Refusal** on out-of-scope/adversarial prompts | [`tutor_evaluator.py`](backend/evaluations/services/tutor_evaluator.py) |
| **Retrieval Evaluation** | 12 cases (`retrieval_cases.json`) | **Recall@K**, **Precision@K**, **Mean Reciprocal Rank (MRR)**, composite score ($0.5 \cdot \text{Recall@K} + 0.3 \cdot \text{MRR} + 0.2 \cdot \text{Precision@K}$), and negative evidence gating | [`retrieval_evaluator.py`](backend/evaluations/services/retrieval_evaluator.py) |
| **Assessment Evaluation** | 10 cases (`assessment_cases.json`) | MCQ & Open-Ended Pydantic schema validation, 4-dimension rubric reliability, and adaptive difficulty transition verification | [`assessment_evaluator.py`](backend/evaluations/services/assessment_evaluator.py) |
| **Recommendation Evaluation** | 10 cases (`recommendation_cases.json`) | Weak-concept targeting alignment (`REVIEW_MATERIAL` when mastery $< 60\%$) and non-generic actionability | [`recommendation_evaluator.py`](backend/evaluations/services/recommendation_evaluator.py) |
| **Regression Analysis** | Run A vs Run B | Compares aggregate metrics and per-case pass/fail deltas across prompt and retrieval versions; flags regressions when metric drops exceed $2\%$ or previously passing cases fail | [`regression_service.py`](backend/evaluations/services/regression_service.py) |

### Running Benchmarks
```bash
cd backend

# Run the complete 44-case benchmark suite and persist results to PostgreSQL
python -m evaluations.runners.run_evaluations --type all

# Run an individual domain suite
python -m evaluations.runners.run_evaluations --type tutor
python -m evaluations.runners.run_evaluations --type retrieval
python -m evaluations.runners.run_evaluations --type assessment
python -m evaluations.runners.run_evaluations --type recommendation
```
*Evaluations and Run A vs Run B regression comparisons can also be triggered live from the Admin Operations Portal (`/admin`).*

---

## Core Product Capabilities

* **Multi-Tenant Spaces & Projects:** Hierarchical learning workspaces (`Space` -> `Project` with explicit `learning_goal`) protected by JWT RBAC (`ADMIN`, `LEARNER`, `VIEWER`) and `verify_project_access` guards.
* **In-Browser PDF & Evidence Proof Viewer:** Clickable citation badges open [`DocumentViewerModal.tsx`](frontend/src/components/DocumentViewerModal.tsx) directly to the cited `#page=X` of the raw PDF alongside a JSON chunk reader and highlighted evidence snippet.
* **Persistent `LearnerContext` Memory:** Tracks learner goals, tutor formatting preferences, strengths, weaknesses, and the top 10 diagnosed misconceptions across sessions.
* **Personalized Exam Revision & Cheat Sheet Generator:** [`CheatSheetService`](backend/app/services/cheat_sheet_service.py) synthesizes student `QuizMistake` history, diagnosed misconceptions, mastery scores, and document chunks into a cached, printable cheat sheet containing *Exam Trap Warnings*, *Core Formulas with Page Citations*, *High-Yield Concepts*, *Rapid-Fire Q&A*, and a *Cramming Checklist*.
* **Project & Global Analytics:** Recharts visualizations for mastery timelines, quiz score trends, 14-day study streaks, cognitive mistake distributions, and cross-project leaderboards.
* **Admin Operations & AI Telemetry Portal (`/admin`):** Platform-wide `ActivityEvent` audit feeds, learner journey drill-downs, background job status (`QUEUED`/`PROCESSING`/`COMPLETED`/`FAILED`), token & USD spend breakdowns, `request_id` retrieval traces, and evaluation/regression triggers.

---

## Architectural Decisions & Trade-offs

| Decision | Alternative Considered | Rationale |
| :--- | :--- | :--- |
| **PostgreSQL 16 + `pgvector` HNSW** | Dedicated Vector DB (Pinecone / Qdrant / Weaviate) | Keeps relational tenant/user/citation metadata and vector embeddings in one ACID database, guaranteeing atomic deletes/upserts and zero cross-store sync drift. |
| **Local `BAAI/bge-small-en-v1.5` (384-dim ONNX)** | OpenAI `text-embedding-3-small` (1536-dim) | 4x smaller memory & HNSW index footprint, sub-millisecond local CPU batch inference via `fastembed`, zero embedding API cost, and no vendor lock-in for retrieval. |
| **Hybrid Vector + FTS with RRF ($k=60$)** | Pure Dense Vector Search | Dense embeddings capture semantic paraphrases while PostgreSQL FTS (`ts_rank_cd`) preserves exact matches on formulas, acronyms, and technical terms; RRF merges rankings without fragile score-scale normalization. |
| **Server-Sent Events (SSE)** | WebSockets / Polling | Unidirectional token streaming + structured `event: citations`, `event: tool_call`, `event: tool_result`, and `event: done` frames map cleanly onto HTTP/1.1+ without stateful socket management. |
| **Damped EMA Mastery + Async Diagnosis** | Naive +/- Percentage Adjustments | Decaying learning rate ($\alpha \propto 1/\sqrt{\text{attempts}+1}$) and difficulty weighting prevent erratic score swings, while offloading LLM misconception diagnosis to async tasks keeps quiz feedback snappy. |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 14.2 (App Router, Standalone Build), React 18, TypeScript 5.4, Tailwind CSS 3.4, Recharts 2.12, Lucide React |
| **Backend API** | Python 3.11, FastAPI 0.111, Uvicorn, Pydantic v2 (`pydantic-settings`), SQLAlchemy 2.0 Async, `asyncpg`, `httpx` |
| **AI, RAG & NLP** | Google Gemini Flash (`gemini-2.5-flash` / `gemini-3.8-flash`), `fastembed` (`BAAI/bge-small-en-v1.5`), PyMuPDF (`fitz`), Tesseract OCR (containerized) |
| **Data & Queue** | PostgreSQL 16 + `pgvector` (HNSW `vector_cosine_ops`), PostgreSQL FTS (`tsvector`), Redis 7, Celery 5.4 |
| **Security** | OAuth2 Password Flow, HS256 JWT (`python-jose`), `bcrypt` password hashing, SQL project-ID isolation |
| **Testing & Quality** | `pytest` (41 tests across 10 modules), `pytest-asyncio`, `flake8`, `tsc --noEmit`, custom 44-case AI eval suite |
| **Infra & CI/CD** | Docker, Docker Compose (dev & prod), Nginx reverse proxy, GitHub Actions (CI + GHCR CD), Render Blueprint (`render.yaml`) |

---

## Repository Structure

```text
AI_PROF_ASSIGNMENT/
├── .github/workflows/
│   ├── ci.yml                      # Backend (pgvector + Redis + flake8 + pytest), Frontend (tsc + build), Docker build checks
│   └── cd.yml                      # Multi-stage Docker publish to GHCR + optional Render deploy webhook
├── backend/
│   ├── app/
│   │   ├── ai/                     # Gemini client & versioned system prompt templates (prompts.py)
│   │   ├── api/v1/                 # FastAPI routers (auth, spaces, projects, materials, tutor, quizzes, mastery, analytics, cheat_sheet, admin)
│   │   ├── core/                   # Pydantic settings, async SQLAlchemy engine, JWT security, DB seed (init_db.py)
│   │   ├── models/                 # ORM models (User, Space, Project, Material, DocumentChunk, Concept, ConceptMastery, Quiz, LearnerContext, AIUsageLog, RetrievalLog, AIEvaluationRun, BackgroundJob)
│   │   ├── schemas/                # Strict Pydantic request/response contracts
│   │   ├── services/
│   │   │   ├── ai/                 # AIProvider, GeminiProvider, AIService, CostCalculator, AIErrorHandler, AIRequestContext
│   │   │   ├── quiz/               # AdaptiveEngine, QuestionGenerator, QuestionValidator, AnswerEvaluator, MasteryIntegration, MistakeService
│   │   │   ├── pdf_service.py      # PyMuPDF text extraction & scanned-page detection
│   │   │   ├── chunking_service.py # Semantic boundary chunking with overlap & SHA-256 content hashes
│   │   │   ├── embedding_service.py# FastEmbed BGE-small-en-v1.5 (384-dim) + hash cache
│   │   │   ├── retrieval_service.py# Project-isolated pgvector HNSW + PostgreSQL FTS + RRF fusion
│   │   │   ├── context_builder.py  # Token-budgeted, deduplicated XML context assembly
│   │   │   ├── citation_service.py # Regex extraction & retrieved-chunk metadata verification
│   │   │   ├── tutor_service.py    # Streaming SSE Tutor + multi-turn memory + calibrated refusal
│   │   │   ├── tutor_tools.py      # Project-authorized tool executor (4 tools)
│   │   │   ├── remediation_service.py # Async repeated-mistake cognitive diagnosis workflow
│   │   │   └── cheat_sheet_service.py # Personalized exam cheat sheet synthesizer
│   │   ├── workers/                # Celery app & idempotent ingestion task pipeline
│   │   └── main.py                 # FastAPI app entrypoint, lifespan init & schema sync
│   ├── evaluations/
│   │   ├── datasets/               # 44 curated JSON test cases (tutor, retrieval, assessment, recommendation)
│   │   ├── services/               # Domain evaluators, EvaluationService, RegressionService
│   │   └── runners/run_evaluations.py # CLI evaluation runner
│   ├── tests/                      # 41 automated tests (isolation, RAG, citations, embeddings, adaptive quiz, observability, evals)
│   ├── Dockerfile                  # Non-root Python 3.11 + Tesseract + FastAPI image
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── app/                    # Next.js 14 App Router ((auth)/login, (dashboard)/*, /admin)
│   │   ├── components/             # DocumentViewerModal (PDF + JSON reader + Grounded Proof banner)
│   │   ├── lib/api.ts              # Typed REST & SSE API client
│   │   └── types/index.ts          # TypeScript domain contracts
│   ├── Dockerfile                  # Multi-stage non-root Next.js standalone image
│   └── package.json
├── docs/                           # Deep-dive technical documentation (Architecture, Evaluation, Prompts, AI Usage, Deployment, Limitations)
├── nginx/nginx.conf                # SSE-tuned reverse proxy configuration
├── docker-compose.yml              # Local full-stack orchestration (Postgres+pgvector, Redis, API, Celery, Next.js)
├── docker-compose.prod.yml         # Production stack with Nginx ingress
└── render.yaml                     # Render Infrastructure-as-Code Blueprint
```

---

## Quickstart Setup

### Option A: Docker Compose (Recommended)

Runs PostgreSQL 16 (`pgvector`), Redis 7, FastAPI backend, Celery worker, and Next.js 14 frontend:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/RAGHAVA-REDDY123/AI_STUDY_COMPANION.git
   cd AI_STUDY_COMPANION
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   # Set GEMINI_API_KEY in .env (or export in shell; offline deterministic fallback runs if unset)
   ```

3. **Start all services:**
   ```bash
   docker compose up --build
   ```

4. **Access the platform:**
   * **Web Application:** [http://localhost:3000](http://localhost:3000)
   * **Interactive OpenAPI Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)
   * **Health Endpoint:** [http://localhost:8000/health](http://localhost:8000/health)

### Option B: Local Manual Setup

**Prerequisites:** Python 3.11+, Node.js 20+, PostgreSQL 16 with `pgvector` extension enabled (`CREATE EXTENSION IF NOT EXISTS vector;`), and optionally Redis 7.

```bash
# 1. Backend
cd backend
python -m venv venv
# Windows: venv\Scripts\activate  |  Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # Configure DATABASE_URL, GEMINI_API_KEY, SECRET_KEY
uvicorn app.main:app --reload --port 8000

# 2. Optional Celery Worker (for Redis-backed async ingestion)
celery -A app.workers.celery_app.celery_app worker --loglevel=info --concurrency=2

# 3. Frontend (in a separate terminal)
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

### Default Demo Credentials (Auto-Seeded on Startup)

| Role | Email | Password | Capabilities |
| :--- | :--- | :--- | :--- |
| **Learner** | `learner@aiprof.com` | `Learner123!` | Spaces, Projects, PDF Ingestion, Grounded Tutor, Adaptive Quizzes, Mastery & Cheat Sheet |
| **Admin** | `admin@aiprof.com` | `AdminPassword123!` | Full Learner Access + Admin AI Observability, Cost Analytics, User Journeys & Eval Studio (`/admin`) |

---

## Testing, CI/CD & Production Deployment

### Automated Verification

```bash
# 1. Backend Pytest Suite (41 tests covering tenant isolation, embeddings, citations, adaptive quiz, observability, evals)
cd backend
python -m pytest tests/ -v

# 2. Backend Lint Check
flake8 backend --count --select=E9,F63,F7,F82 --show-source --statistics

# 3. Frontend Typecheck & Production Build
cd frontend
npx tsc --noEmit
npm run build
```

### CI/CD & Deployment Options

* **GitHub Actions CI ([`ci.yml`](.github/workflows/ci.yml)):** Provisions live `pgvector/pgvector:pg16` and `redis:7-alpine` service containers on every push/PR to `main`, runs `flake8` + `pytest`, verifies `tsc --noEmit` + `next build`, and validates both production Dockerfiles.
* **GitHub Actions CD ([`cd.yml`](.github/workflows/cd.yml)):** Builds and pushes multi-stage backend and frontend images to **GitHub Container Registry (GHCR)** and optionally triggers a Render deployment webhook.
* **Production Reverse Proxy ([`docker-compose.prod.yml`](docker-compose.prod.yml)):** Adds Nginx (`proxy_buffering off`, `proxy_read_timeout 300s`) for uninterrupted SSE token streaming.
* **Render IaC Blueprint ([`render.yaml`](render.yaml)):** One-click provisioning for managed PostgreSQL (`pgvector`), Redis, FastAPI backend, and Next.js frontend.

---

## API & SSE Endpoints Reference

All API routes are mounted under `/api/v1` and protected by OAuth2 Bearer JWT (with `verify_project_access` tenant isolation on project-scoped routes).

| Domain | Method | Endpoint | Purpose |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/api/v1/auth/register` | Register new learner account |
| **Auth** | `POST` | `/api/v1/auth/login` | OAuth2 password login returning HS256 JWT |
| **Auth** | `GET` | `/api/v1/auth/me` | Fetch authenticated user profile |
| **Spaces & Projects** | `GET`, `POST` | `/api/v1/spaces` | List and create learning spaces |
| **Spaces & Projects** | `GET`, `POST` | `/api/v1/spaces/{space_id}/projects` | List and create goal-scoped projects |
| **Spaces & Projects** | `GET` | `/api/v1/projects/{project_id}/summary` | Project KPI summary and top pending recommendation |
| **Materials** | `POST` | `/api/v1/projects/{project_id}/materials` | Upload PDF and enqueue async ingestion (`202 Accepted`) |
| **Materials** | `GET` | `/api/v1/projects/{project_id}/materials/{material_id}/raw` | Stream raw PDF for in-browser citation viewer |
| **Materials** | `GET` | `/api/v1/projects/{project_id}/materials/{material_id}/reader` | Page-by-page indexed chunk reader |
| **Materials** | `GET` | `/api/v1/projects/{project_id}/concepts` | List extracted project concepts ranked by importance |
| **AI Tutor** | `POST` | `/api/v1/projects/{project_id}/tutor/chat` | SSE streaming tutor (`init`, `citations`, `chunk`, `tool_call`, `tool_result`, `done`) |
| **AI Tutor** | `GET` | `/api/v1/projects/{project_id}/tutor/conversations` | List project-scoped conversation threads |
| **Adaptive Quiz** | `POST` | `/api/v1/projects/{project_id}/quizzes` | Start adaptive quiz and generate Question 1 |
| **Adaptive Quiz** | `POST` | `/api/v1/quizzes/{quiz_id}/questions/{question_id}/answer` | Evaluate MCQ (deterministic) or Open-Ended (4-factor rubric) & update mastery |
| **Adaptive Quiz** | `POST` | `/api/v1/quizzes/{quiz_id}/next` | Recompute adaptive priorities and generate next question |
| **Adaptive Quiz** | `POST` | `/api/v1/quizzes/{quiz_id}/complete` | Finalize quiz, growth states, and recommendations |
| **Mastery & Cheat Sheet** | `GET` | `/api/v1/projects/{project_id}/mastery`, `/growth`, `/recommendations` | Concept mastery scores, growth buckets, and next-step actions |
| **Mastery & Cheat Sheet** | `GET`, `POST` | `/api/v1/projects/{project_id}/cheat-sheet`, `/cheat-sheet/regenerate` | Generate or refresh personalized exam revision cheat sheet |
| **Analytics** | `GET` | `/api/v1/projects/{project_id}/analytics`, `/api/v1/analytics/global` | Project & global Recharts velocity, streaks, and mistake distributions |
| **Admin & Evals** | `GET` | `/api/v1/admin/ai/overview`, `/ai/usage`, `/ai/usage/{request_id}`, `/ai/retrieval`, `/ai/errors` | Real-time AI FinOps, latency, error breakdown, and `request_id` RAG traces |
| **Admin & Evals** | `GET`, `POST` | `/api/v1/admin/ai/evaluations`, `/ai/evaluations/run`, `/ai/evaluations/compare` | List, execute, and regression-compare AI benchmark suites |
| **Admin & Evals** | `GET` | `/api/v1/admin/users`, `/users/{user_id}/journey`, `/activity` | Platform user metrics, learner drill-downs, and filterable audit logs |

---

## Documentation & Production Roadmap

### Technical Documentation

* [**Architecture & System Design**](docs/ARCHITECTURE.md) — Modular monolith design, database schema dictionary, and trade-off analysis.
* [**AI Evaluation & Regression Methodology**](docs/EVALUATION.md) — Scoring formulas, dataset specs, and regression alerting rules.
* [**Production Prompt Catalog**](docs/PROMPTS.md) — System prompts for Grounded Tutoring, Concept Extraction, Rubric Grading, and Misconception Diagnosis.
* [**Deployment & Infrastructure Guide**](docs/DEPLOYMENT.md) — Render Blueprint, Docker + Nginx VPS, and Vercel/Neon split deployment guides.
* [**AI Usage Breakdown**](docs/AI_USAGE.md) — Runtime product AI components vs. development workflow tooling.
* [**Known Limitations**](docs/LIMITATIONS.md) — Prototype constraints and engineering scope boundaries.

### Production Scaling Roadmap (Planned Enhancements)

1. **Cross-Encoder Neural Reranking:** Add a lightweight cross-encoder stage (e.g., `ms-marco-MiniLM`) on top-$20$ RRF candidates to sharpen precision before context assembly.
2. **Multi-Modal Diagram & Chart Ingestion:** Route visual/scanned PDF pages through multimodal VLM transcription to index equations, tables, and architecture diagrams cleanly.
3. **Object Storage Migration:** Replace local filesystem PDF storage (`backend/storage/uploads`) with pre-signed S3 / Cloudflare R2 buckets for horizontal multi-node worker scaling.
4. **OpenTelemetry (OTel) & Semantic Caching:** Export `request_id` traces to OTel/Langfuse and add Redis semantic similarity caching for recurring curriculum queries.
5. **Spaced Repetition (SM-2) & Concept Knowledge Graph:** Schedule active-recall flashcards from weak concepts and visualize prerequisite dependencies interactively.
