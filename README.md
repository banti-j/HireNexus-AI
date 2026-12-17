# HireNexus AI

> **Enterprise AI-Powered Technical Interview and Assessment Platform**  
> *Intelligent Interviews. Evidence-Driven Hiring.*  
> **Version:** `v0.1.0` (Phase 1 In Progress — Foundation & Database Setup) | **Repository:** `HireNexus AI`

> [!NOTE]
> **Project Status:** **Phase 0** (Architecture & Blueprint) is complete, and **Phase 1** is actively in progress (`.gitignore`, `.env.example`, `docker-compose.yml`, `backend/requirements.txt`, `backend/app/core/config.py`, and `backend/app/db/session.py` are implemented). All remaining modules, services, and phases described below are planned specifications.

---

## Table of Contents

1. [Project Name and Introduction](#1-project-name-and-introduction)
2. [Executive Summary](#2-executive-summary)
3. [What I Am Going to Build](#3-what-i-am-going-to-build)
4. [Business Problem Statement](#4-business-problem-statement)
5. [Importance of the Project](#5-importance-of-the-project)
6. [Aim and Objectives](#6-aim-and-objectives)
7. [Target Users](#7-target-users)
8. [Scope and Out-of-Scope Features](#8-scope-and-out-of-scope-features)
9. [Functional Requirements](#9-functional-requirements)
10. [Non-Functional Requirements](#10-non-functional-requirements)
11. [Stepwise Engineering Thinking](#11-stepwise-engineering-thinking)
12. [Complete Technology Stack](#12-complete-technology-stack)
13. [Technology Selection Rationale & Alternatives](#13-technology-selection-rationale--alternatives)
14. [High-Level Architecture Diagram](#14-high-level-architecture-diagram)
15. [Low-Level Architecture Diagram](#15-low-level-architecture-diagram)
16. [HR Workflow Diagram](#16-hr-workflow-diagram)
17. [Candidate Workflow Diagram](#17-candidate-workflow-diagram)
18. [Interview State Machine](#18-interview-state-machine)
19. [AI Interview Sequence Diagram](#19-ai-interview-sequence-diagram)
20. [Recording Data Flow & Failure Recovery](#20-recording-data-flow--failure-recovery)
21. [AI Model Gateway & RAG Architecture](#21-ai-model-gateway--rag-architecture)
22. [Multi-Round Interview Workflow](#22-multi-round-interview-workflow)
23. [Database Design & ER Diagram](#23-database-design--er-diagram)
24. [Security, Privacy & Multi-Tenant Architecture](#24-security-privacy--multi-tenant-architecture)
25. [Proposed API Architecture](#25-proposed-api-architecture)
26. [Project Folder Structure](#26-project-folder-structure)
27. [Phase-Wise Implementation Roadmap (Phases 0–18)](#27-phase-wise-implementation-roadmap-phases-018)
28. [Testing Strategy](#28-testing-strategy)
29. [Deployment & Observability Strategy](#29-deployment--observability-strategy)
30. [Risks, Dependencies & Unresolved Decisions](#30-risks-dependencies--unresolved-decisions)
31. [Hardware and Software Prerequisites](#31-hardware-and-software-prerequisites)
32. [Cost Considerations](#32-cost-considerations)
33. [Future Enhancement Opportunities](#33-future-enhancement-opportunities)
34. [Expected Business Impact](#34-expected-business-impact)
35. [Definition of MVP](#35-definition-of-mvp)
36. [Initial Implementation Checklist](#36-initial-implementation-checklist)

---

## 1. Project Name and Introduction

- **Project Name:** HireNexus AI
- **Full Name:** Enterprise AI-Powered Technical Interview and Assessment Platform
- **Tagline:** *Intelligent Interviews. Evidence-Driven Hiring.*
- **Workspace / Repository Name:** `HireNexus AI`
- **Initial Version:** `v0.1.0`
- **Category:** Enterprise AI, HRTech, Recruitment Automation, and Technical Assessment Platform

**HireNexus AI** is an enterprise-grade technical interviewing platform designed for company recruitment teams. Unlike personal mock-interview chatbots or student practice tools, HireNexus AI is built for **real organizational hiring workflows**: HR teams define job openings, upload job descriptions and candidate resumes, configure multi-round interview schedules with strict start windows and deadlines, and issue secure invitation links. An AI technical interviewer conducts structured, human-like verbal interviews, automatically records consented sessions, and produces evidence-backed technical assessments for human reviewers.

---

## 2. Executive Summary

Technical hiring is bottlenecked by engineering interviewer availability, inconsistent questioning, scheduling delays, and incomplete documentation across interview rounds. **HireNexus AI** solves this by automating structured **Round 1 (Technical Screening)** and **Round 2+ (Advanced Technical / Architecture)** interviews using a real-time, voice-capable AI interviewer grounded in company knowledge, job descriptions, candidate resumes, and prior-round transcripts.

Every hiring decision remains strictly **human-in-the-loop**: the platform never auto-hires or auto-rejects candidates, never evaluates facial expressions or emotions, and enforces explicit informed consent before any audio or video recording begins.

---

## 3. What I Am Going to Build

HireNexus AI will be built as a multi-tenant, modular monolith (evolving into isolated worker services) consisting of:

1. **HR & Recruiter Portal:** Job creation, JD & skill configuration, resume upload & parsing, multi-round template setup, start-time/deadline scheduling, secure invite generation, and assessment review.
2. **Candidate Onboarding & Live Interview Portal:** Token-verified invitation landing, explicit AI/recording consent, hardware/network/WebRTC pre-flight checks, waiting room with countdown, and a real-time audio/video AI interview room.
3. **Technical Reviewer & Admin Portal:** Evidence-linked playback (video + timestamped transcript), rubric override & feedback tools, RBAC, AI provider configuration, knowledge base management, and audit logs.
4. **AI Orchestration, RAG & Recording Engine:** Provider-independent AI gateway (Gemini Live / OpenAI Realtime / Ollama), deterministic interview state machine, pgvector RAG pipeline, LiveKit WebRTC media server with Room Composite Egress, and Celery-based async evaluation workers.

---

## 4. Business Problem Statement

Enterprise technical recruitment currently faces critical operational challenges:

- **HR Dependency on Engineers:** Recruiters cannot screen technical depth without pulling senior engineers off product delivery.
- **Engineering Time Drain:** Repetitive Round 1 screening and resume verification consume hundreds of engineering hours per quarter.
- **Scheduling Friction:** Coordinating calendars across HR, engineers, and candidates delays time-to-hire by weeks.
- **Inconsistent Questions & Grading:** Different interviewers ask different questions and evaluate without standardized rubrics.
- **Poor Cross-Round Continuity:** Round 2 interviewers often lack structured visibility into what Round 1 covered, verified, or left unresolved.
- **Missing Audit Trail:** Verbal interviews rarely produce structured, timestamped evidence for calibration or compliance reviews.

---

## 5. Importance of the Project

- **Reclaims Engineering Bandwidth:** Automates repetitive screening and structured technical deep-dives while keeping humans in control of final decisions.
- **Standardizes Technical Bar:** Every candidate for a role is assessed against the same competency rubric, grounded in verifiable transcript evidence.
- **Accelerates Time-to-Hire:** Candidates complete interviews within HR-configured windows without multi-week calendar back-and-forth.
- **Preserves Multi-Round Context:** Round 2 automatically receives Round 1's transcript, demonstrated skills, and unresolved gaps.
- **Enterprise Governance:** Built-in consent, tenant isolation, audit logging, and non-discriminatory evidence-only evaluation.

---

## 6. Aim and Objectives

**Primary Aim:** Deliver a secure, reliable, human-like, enterprise-ready AI technical interviewing platform that automates structured technical interviews while preserving meaningful human oversight.

**Core Objectives:**
1. Enable HR to configure jobs, resumes, rubrics, multi-round plans, start windows, and hard deadlines without engineering help.
2. Enforce explicit informed consent and comprehensive browser/hardware/WebRTC pre-flight checks before any live session.
3. Conduct natural, low-latency, context-aware voice interviews that probe candidate answers with relevant follow-ups without hallucinating facts or leaking answers.
4. Automatically record consented audio/video sessions to protected object storage with failure recovery and timestamped transcripts.
5. Produce structured, evidence-linked technical assessments with explicit uncertainty flags for human reviewers.

---

## 7. Target Users

| Role | Primary Responsibilities in HireNexus AI |
| :--- | :--- |
| **HR / Recruiter** | Create job openings, upload JDs and resumes, define skills/experience levels, schedule rounds (start time + deadline), generate/share links, monitor status, review reports, trigger Round 2+. |
| **Candidate** | Open invite link, verify identity, review AI/recording disclosures, give/decline consent, pass camera/mic/speaker/WebRTC checks, wait for start window, complete AI interview. |
| **Technical Reviewer** | Watch recordings, inspect timestamped transcripts, verify AI rubric evidence, override/correct inaccurate AI scores, add technical notes, recommend next rounds. |
| **Administrator** | Manage organization users, RBAC roles/permissions, AI provider keys/routing, company knowledge sources, interview/retention policies, audit logs, and system health. |

---

## 8. Scope and Out-of-Scope Features

### In Scope (v0.1.0 – v1.0.0)
- Multi-tenant company workspaces with RBAC and OIDC/session authentication.
- HR job, resume (PDF/DOCX), skill, rubric, and multi-round configuration.
- Time-windowed, token-secured candidate invitations (`/i/<token>`).
- Candidate onboarding: Invitation validation → Consent → System Check → Waiting Room → Live Interview → Completion.
- Real-time voice AI interview (WebRTC/LiveKit + Gemini Live / OpenAI Realtime) with deterministic state machine and RAG context.
- Automatic consented audio/video recording (LiveKit Egress → S3/MinIO) and timestamped transcription.
- Evidence-based rubric evaluation with human review/override workflow.

### Explicitly Out of Scope
- **Automated hiring or rejection:** AI never makes final hire/no-hire decisions.
- **Biometric / emotion / facial scoring:** No evaluation of facial expressions, appearance, accent, perceived emotions, or personality traits.
- **Personal mock-interview or student coaching mode:** Built strictly for company recruitment.
- **Covert recording:** Zero audio/video capture prior to explicit candidate consent.

---

## 9. Functional Requirements

| ID | Category | Requirement |
| :--- | :--- | :--- |
| **FR-01** | HR Portal | HR can create job openings with JDs, mandatory/optional skills, experience level, and custom rubrics. |
| **FR-02** | Resume Engine | System extracts structured text, skills, and project history from uploaded PDF/DOCX resumes. |
| **FR-03** | Scheduling | HR can configure interview round, duration, `scheduled_at`, and `expires_at` deadline. |
| **FR-04** | Invitations | System generates cryptographically random, hashed, time-bound invite tokens. |
| **FR-05** | Consent | Candidate must explicitly accept AI disclosure and recording consent before any media capture; decline path offers HR contact route. |
| **FR-06** | System Check | Candidate browser verifies camera, mic level, speaker output, browser compatibility, internet, and WebRTC connectivity with individual pass/fail/retry states. |
| **FR-07** | Waiting Room | Start button unlocks only inside the authorized start window and locks after hard deadline. |
| **FR-08** | Live AI Interview | AI introduces itself, explains structure, asks one question at a time, handles interruptions, asks contextual follow-ups, tracks time, and concludes cleanly. |
| **FR-09** | Multi-Round | Round 2+ receives authorized Round 1 transcripts and evidence summaries without unnecessary question repetition. HR can add rounds without code changes. |
| **FR-10** | Auto-Recording | Consented sessions record candidate mic/cam + AI audio synchronously to object storage with status tracking and retry recovery. |
| **FR-11** | Assessment | Post-interview engine maps each Q&A turn to expected concepts, demonstrated knowledge, missing concepts, transcript evidence, timestamps, and uncertainty flags. |
| **FR-12** | Human Review | Technical reviewers can inspect recordings, transcripts, and override AI scores with audit logging. |

---

## 10. Non-Functional Requirements

- **Security & Privacy:** Tenant isolation at DB/API/Storage layers; encrypted data at rest and in transit (TLS 1.3); zero secret exposure; untrusted-input sanitization and prompt-injection defenses.
- **Reliability & Recovery:** Graceful degradation on WebRTC drop (session resume within window), recording failure detection with retry/recovery, idempotent background jobs.
- **Latency & Conversational Quality:** Benchmark STT, turn-detection (VAD), LLM first-token/audio latency, and interruption recovery under real network conditions rather than assuming fixed numbers.
- **Accessibility & Usability:** Responsive UI, clear pass/fail diagnostics, keyboard navigation, and accessible alternative contact routes when consent or hardware checks fail.
- **Observability:** End-to-end OpenTelemetry tracing across API, LiveKit worker, AI gateway, and Celery workers; Prometheus metrics and Grafana dashboards.
- **Compliance & Governance:** Configurable data retention/deletion policies, immutable administrative audit logs, and no unauthorized transmission of confidential data to external LLMs.

---

## 11. Stepwise Engineering Thinking

1. **Understand Boundaries First:** Separate **HR Control Plane** (authenticated RBAC), **Candidate Execution Plane** (token-scoped, time-bounded), and **Async Processing Plane** (document ingestion, recording finalization, evaluation).
2. **Prevent Failures Before Media Starts:** Gate expensive WebRTC/AI sessions behind **Consent** and **System Check** so missing permissions or blocked WebRTC ports are caught before the interview clock starts.
3. **Decouple AI Providers via a Gateway:** Wrap Gemini Live, OpenAI Realtime, and Ollama behind a provider-independent **AI Model Gateway** so models can be swapped or benchmarked without rewriting interview logic.
4. **Control the AI with a Deterministic State Machine:** Never rely on a single free-form prompt. Enforce phases (`warmup → technical → scenario → qa → conclude`) via explicit state transitions and tool calls, keeping the AI on-rubric and time-bound.
5. **Separate Evidence from Inference:** Tag every context chunk (`resume_claim`, `candidate_answer`, `company_doc`, `verified_evidence`, `ai_inference`) so the AI never fabricates candidate experience or company facts.
6. **Start Modular, Scale Later:** Build a clean **modular monolith** (FastAPI + Celery + PostgreSQL/pgvector + LiveKit) with strict module boundaries before splitting into microservices.

---

## 12. Complete Technology Stack

| Layer | Selected Stack | Purpose |
| :--- | :--- | :--- |
| **Frontend** | Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui | HR Portal, Candidate Onboarding, Live Interview Room, Reviewer Dashboard |
| **Backend API** | Python 3.12+, FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic | REST API, RBAC, state orchestration, migrations |
| **AI & LLM** | Gemini Live API, OpenAI Realtime API, Ollama (local dev) | Real-time speech-to-speech, structured JSON evaluation, local testing |
| **RAG & Docs** | PostgreSQL + `pgvector`, PyMuPDF (`fitz`), `python-docx` | Resume & company doc parsing, chunking, vector similarity search |
| **Real-Time Media** | LiveKit Server/Cloud, WebRTC, WebSocket, Silero VAD | Low-latency audio/video transport, turn detection, interruption handling |
| **Recording** | LiveKit Room Composite Egress → S3 / MinIO | Synchronized MP4/WebM recording directly to object storage |
| **Background Jobs** | Celery + Redis (or Valkey) | Async resume ingestion, recording finalization, evaluation reports |
| **Auth & Security** | OIDC (Keycloak/Auth0/Entra), HTTP-only sessions, RBAC | Enterprise SSO, tenant isolation, signed/hashed invite tokens |
| **DevOps & Monitoring** | Docker, Docker Compose, Nginx, GitHub Actions, OpenTelemetry, Prometheus, Grafana | Containerization, reverse proxy, CI/CD, metrics & tracing |
| **Testing** | Pytest, Playwright | Unit, integration, E2E browser/media, AI eval, security, load tests |

---

## 13. Technology Selection Rationale & Alternatives

| Domain | Chosen | Alternatives Considered | Why Chosen |
| :--- | :--- | :--- | :--- |
| **Backend** | FastAPI (Python) | Node.js (NestJS), Go | Python is native to AI/LLM SDKs, PyMuPDF, `livekit-agents`, and Pydantic structured outputs. |
| **Real-Time Transport** | LiveKit | Raw WebRTC, Daily.co, Twilio | Open-source SFU with built-in Room Composite Egress, Python agent SDK, and self-hostable Docker support. |
| **Voice AI** | Gemini Live / OpenAI Realtime (via Gateway) | Cascaded Deepgram + LLM + ElevenLabs | Native audio-to-audio reduces turn latency and handles interruptions naturally; gateway keeps cascaded fallback possible. |
| **Vector Store** | `pgvector` (PostgreSQL) | Pinecone, Qdrant, Weaviate | Keeps relational metadata, tenant isolation, and embeddings in one transactional DB—avoiding extra infrastructure early on. |
| **Task Queue** | Celery + Redis/Valkey | Temporal, RabbitMQ, ARQ | Mature Python ecosystem for retries, dead-letter handling, and scheduled recording/evaluation jobs. |
| **Object Storage** | S3 / MinIO | Azure Blob, GCS, DB BLOBs | S3-compatible API works identically in local dev (MinIO) and cloud prod (AWS S3/R2); never store raw video in PostgreSQL. |

---

## 14. High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph Users["1. Clients"]
        direction LR
        HR["HR & Reviewers (Next.js)"]
        Cand["Candidate Browser (Next.js + WebRTC)"]
    end

    subgraph Edge["2. Edge & Identity"]
        direction LR
        Nginx["Nginx (TLS + Rate Limit)"]
        OIDC["OIDC Provider"]
    end

    subgraph Core["3. Application Core (FastAPI)"]
        direction LR
        API["REST API & RBAC"]
        Orch["Interview State Machine"]
        AIGW["AI Model Gateway"]
        RAG["RAG & Doc Engine"]
    end

    subgraph Media["4. Real-Time Media (LiveKit)"]
        direction LR
        LK["LiveKit SFU"]
        Agent["AI Agent Worker"]
        Egress["Composite Egress (MP4)"]
    end

    subgraph Workers["5. Async Workers (Celery)"]
        direction LR
        DocW["Resume / Doc Worker"]
        EvalW["Evaluation Worker"]
        RecW["Recording Recovery"]
    end

    subgraph Store["6. Data & Storage"]
        direction LR
        PG["PostgreSQL + pgvector"]
        Redis["Redis / Valkey"]
        S3["S3 / MinIO"]
    end

    subgraph ExtAI["7. AI Providers"]
        direction LR
        Gemini["Gemini Live"]
        OpenAI["OpenAI Realtime"]
        Ollama["Ollama (Local)"]
    end

    HR --> Nginx
    Cand --> Nginx
    HR -->|"SSO"| OIDC
    Nginx --> API
    Cand -->|"WebRTC"| LK
    LK -->|"Audio"| Agent
    LK -->|"Stream"| Egress
    Egress --> S3

    API --> Orch
    API --> Redis
    Orch --> PG
    Agent --> AIGW
    Agent --> RAG
    RAG --> PG
    AIGW --> Gemini
    AIGW --> OpenAI
    AIGW --> Ollama

    Redis --> DocW
    Redis --> EvalW
    Redis --> RecW
    DocW --> PG
    EvalW --> AIGW
    EvalW --> PG
    RecW --> S3
```

---

## 15. Low-Level Architecture Diagram

```mermaid
flowchart LR
    subgraph APIMod["FastAPI Modules"]
        direction TB
        AuthM["Auth & Tenant Middleware"]
        HRM["Jobs & Candidates Service"]
        InvM["Invite & Window Validator"]
        ConsM["Consent & Check API"]
        RevM["Reviewer & Audit Service"]
    end

    subgraph OrchMod["Interview Orchestration"]
        direction TB
        SM["Deterministic State Machine"]
        PromptB["Context & Prompt Builder"]
        Guard["Prompt Injection Guard"]
    end

    subgraph VoiceMod["Real-Time Voice Pipeline"]
        direction TB
        Stream["Audio Frame Router"]
        VAD["Silero VAD & Turn Detector"]
        IntH["Interruption Handler"]
        Trans["Timestamped Transcript Buffer"]
    end

    subgraph DataMod["Persistence & RAG"]
        direction TB
        Repo["Tenant-Scoped Repositories"]
        Chunker["PyMuPDF / python-docx Chunker"]
        Embed["pgvector Retriever"]
    end

    AuthM --> HRM
    AuthM --> RevM
    InvM --> ConsM
    ConsM --> SM
    SM --> PromptB
    PromptB --> Guard
    PromptB --> Embed
    Stream --> VAD
    VAD --> IntH
    IntH --> PromptB
    Stream --> Trans
    Trans --> Repo
    Chunker --> Embed
    HRM --> Repo
```

---

## 16. HR Workflow Diagram

```mermaid
flowchart TB
    subgraph S1["Phase A: Job & Candidate Setup"]
        direction LR
        Start(["HR Logs In"]) --> CreateJob["Create Job + JD"]
        CreateJob --> Skills["Define Skills & Rubric"]
        Skills --> CandProf["Add Candidate + Resume"]
        CandProf --> Parse["Parse Resume (PDF/DOCX)"]
    end

    subgraph S2["Phase B: Scheduling & Invitation"]
        direction LR
        RoundCfg["Set Round, Duration, Start & Deadline"] --> Plan["Build Interview Plan"]
        Plan --> Link["Generate Secure Link (/i/token)"]
        Link --> Share["Share Invite with Candidate"]
    end

    subgraph S3["Phase C: Interview & Human Review"]
        direction LR
        WaitCand["Candidate Completes Interview"] --> Process["Auto Recording + Transcript + Score"]
        Process --> Review["HR & Reviewer Inspect Evidence"]
        Review --> Override{"Verify / Override?"}
        Override -->|"Yes"| SaveNote["Save Feedback + Audit Log"]
        Override -->|"No"| Decision{"Schedule Next Round?"}
        SaveNote --> Decision
    end

    Parse --> RoundCfg
    Share --> WaitCand
    Decision -->|"Yes"| RoundCfg
    Decision -->|"No"| Complete(["Hiring Pipeline Updated"])
```

---

## 17. Candidate Workflow Diagram

```mermaid
flowchart TB
    subgraph P1["1. Invitation & Consent"]
        direction LR
        Open(["Open /i/token"]) --> Valid{"Valid Token & Window?"}
        Valid -->|"No"| Err["Show Status / Contact HR"]
        Valid -->|"Yes"| Identity["Verify Identity & Role Info"]
        Identity --> Consent["Read AI & Recording Disclosure"]
        Consent --> Agreed{"Consent Given?"}
        Agreed -->|"No"| Alt["Show HR Contact Route"]
    end

    subgraph P2["2. Pre-Flight System Check"]
        direction LR
        SysCheck["Check Cam, Mic, Speaker, Browser & WebRTC"] --> Pass{"All Checks Pass?"}
        Pass -->|"No"| Retry["Show Failure & Retry"]
        Retry --> SysCheck
    end

    subgraph P3["3. Waiting Room & Live Interview"]
        direction LR
        WaitRoom["Waiting Room & Countdown"] --> Window{"Inside Start Window?"}
        Window -->|"Yes"| Live["Live AI Interview + Auto Recording"]
        Live --> Done(["Save Transcript & Confirm"])
    end

    Agreed -->|"Yes"| SysCheck
    Pass -->|"Yes"| WaitRoom
```

---

## 18. Interview State Machine

```mermaid
stateDiagram-v2
    [*] --> INVITED : HR generates token
    INVITED --> EXPIRED : Deadline passed
    INVITED --> CONSENT_DECLINED : Candidate declines consent
    INVITED --> CONSENTED : Explicit consent recorded
    CONSENTED --> SYSTEM_CHECKED : Hardware and WebRTC pass
    SYSTEM_CHECKED --> WAITING_ROOM : Enter before start window
    WAITING_ROOM --> IN_PROGRESS : Start inside authorized window

    state IN_PROGRESS {
        [*] --> WARMUP
        WARMUP --> TECHNICAL : Intro complete
        TECHNICAL --> SCENARIO : Core competencies covered
        SCENARIO --> CANDIDATE_QA : Scenario complete
        CANDIDATE_QA --> CONCLUDE : Q&A or time limit reached
        CONCLUDE --> [*]
    }

    IN_PROGRESS --> COMPLETING : AI concludes or hard deadline hit
    IN_PROGRESS --> INTERRUPTED : Network drop (resumable in window)
    INTERRUPTED --> IN_PROGRESS : Candidate reconnects
    COMPLETING --> COMPLETED : Recording & transcript verified
    COMPLETING --> FAILED_RECOVERY : Recording retry triggered
    FAILED_RECOVERY --> COMPLETED : Recovery succeeded
```

---

## 19. AI Interview Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Candidate Browser
    participant API as FastAPI Backend
    participant LK as LiveKit + Egress
    participant W as AI Agent Worker
    participant AI as AI Gateway (Gemini/OpenAI)
    participant DB as PostgreSQL
    participant S3 as Object Storage

    C->>API: POST /invitations/{token}/consent
    API->>DB: Store ConsentRecord (immutable)
    C->>API: POST /sessions/{id}/join
    API-->>C: Return LiveKit Room Token
    C->>LK: Connect WebRTC (Mic + Cam)
    LK->>S3: Auto-Start Composite Recording (Consent Verified)
    W->>DB: Load JD, Resume, RAG Chunks, Round Context
    W->>AI: Initialize Session + State Machine

    loop Conversational Turn
        C->>LK: Speaks technical answer
        LK->>W: Stream audio frames
        W->>AI: Forward audio + current phase
        AI-->>W: End-of-turn detected (VAD)
        W->>DB: Persist candidate transcript turn + timestamp
        AI->>W: Stream AI voice response + tool call
        W->>LK: Publish AI audio track
        LK->>C: Play AI voice
        W->>DB: Persist AI transcript turn + phase state
    end

    W->>AI: Duration elapsed / all competencies covered
    AI->>W: Tool call end_interview()
    W->>LK: Stop Egress recording & close room
    LK->>S3: Finalize MP4 recording
    W->>DB: Mark session COMPLETED & enqueue EvalWorker
```

---

## 20. Recording Data Flow & Failure Recovery

```mermaid
flowchart TD
    Consent["Consent Record Verified in DB"] --> StartEgress["Trigger LiveKit Room Composite Egress"]
    StartEgress --> Stream["Record Candidate Mic + Cam + AI Audio"]
    Stream --> Upload["Write MP4/WebM Chunks to S3 / MinIO"]
    Upload --> Stop["Interview Ends -> Stop Egress"]
    Stop --> Verify{"File Exists & Checksum Valid?"}
    Verify -- Yes --> SaveMeta["Update RECORDINGS table (status=READY, url, duration)"]
    Verify -- No --> Retry["Celery Recovery Job (Retry Egress Finalization / Re-mux)"]
    Retry --> CheckAgain{"Recovered?"}
    CheckAgain -- Yes --> SaveMeta
    CheckAgain -- No --> Alert["Mark FAILED + Alert Ops & HR (Transcript Preserved)"]
```

---

## 21. AI Model Gateway & RAG Architecture

```mermaid
flowchart TD
    subgraph Sources["Authorized Knowledge Sources"]
        CoDoc["Company Technical Docs"]
        JD["Job Description & Rubric"]
        Res["Candidate Resume"]
        Prev["Round 1 Transcript & Evidence"]
    end

    subgraph Ingestion["Ingestion & Tagging"]
        Parse["PyMuPDF / python-docx Extractor"]
        Chunk["Semantic Chunker + Source Tagging"]
        Embed["Embedding Model"]
        VecDB["PostgreSQL pgvector (Tenant-Filtered)"]
    end

    subgraph Gateway["Provider-Independent AI Gateway"]
        Router["Model Router (Gemini Live / OpenAI Realtime / Ollama)"]
        Sanitizer["Untrusted Input & Prompt-Injection Guard"]
        StructOut["Pydantic Structured Output Validator"]
    end

    Sources --> Parse --> Chunk --> Embed --> VecDB
    VecDB -->|"Top-K Tenant-Isolated Retrieval"| Sanitizer
    Sanitizer --> Router --> StructOut
```

**Evidence Separation Rule:** Every context item injected into prompts is tagged with its provenance (`company_doc`, `job_requirement`, `resume_claim`, `candidate_answer`, `round1_evidence`) so the AI never conflates a resume claim with verified technical knowledge.

---

## 22. Multi-Round Interview Workflow

```mermaid
flowchart TD
    R1["Round 1: Technical Screening"] --> R1Focus["Focus: Resume verification, fundamentals, DB/coding basics, JD skills"]
    R1Focus --> R1Eval["Round 1 Transcript + Evidence Summary"]
    R1Eval --> HRGate{"Human Reviewer Recommends Round 2?"}
    HRGate -- No --> EndPipe["Close / Archive Candidate"]
    HRGate -- Yes --> R2Cfg["HR Schedules Round 2 (Configurable Template)"]
    R2Cfg --> ContextInject["Inject Round 1 Evidence & Unresolved Gaps"]
    ContextInject --> R2["Round 2: Advanced Technical Interview"]
    R2 --> R2Focus["Focus: Architecture, trade-offs, debugging, scalability, security, Round 1 follow-ups"]
    R2Focus --> R2Eval["Combined Multi-Round Assessment Report"]
```

HR can configure Round 3+ (e.g., Domain Architecture, Security Review) via database-driven `INTERVIEW_TEMPLATES` and `INTERVIEW_ROUNDS` without modifying application code.

---

## 23. Database Design & ER Diagram

### Entity Relationship Diagram

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ ORGANIZATION_MEMBERSHIPS : "has"
    USERS ||--o{ ORGANIZATION_MEMBERSHIPS : "belongs_to"
    ROLES ||--o{ ORGANIZATION_MEMBERSHIPS : "assigned"
    ROLES ||--o{ PERMISSIONS : "grants"

    ORGANIZATIONS ||--o{ JOB_OPENINGS : "owns"
    JOB_OPENINGS ||--o| JOB_DESCRIPTIONS : "defines"
    JOB_OPENINGS ||--o{ COMPETENCIES : "requires"
    JOB_OPENINGS ||--o{ INTERVIEW_TEMPLATES : "uses"

    ORGANIZATIONS ||--o{ CANDIDATES : "tracks"
    CANDIDATES ||--o{ RESUMES : "uploads"
    INTERVIEW_TEMPLATES ||--o{ INTERVIEW_ROUNDS : "configures"

    INTERVIEW_ROUNDS ||--o{ INTERVIEW_INVITATIONS : "schedules"
    CANDIDATES ||--o{ INTERVIEW_INVITATIONS : "receives"
    INTERVIEW_INVITATIONS ||--o| INTERVIEW_SESSIONS : "initiates"

    INTERVIEW_SESSIONS ||--o| CONSENT_RECORDS : "requires"
    INTERVIEW_SESSIONS ||--o{ INTERVIEW_QUESTIONS : "asks"
    INTERVIEW_QUESTIONS ||--o{ INTERVIEW_RESPONSES : "receives"
    INTERVIEW_SESSIONS ||--o{ TRANSCRIPTS : "records"
    INTERVIEW_SESSIONS ||--o{ RECORDINGS : "stores"
    INTERVIEW_SESSIONS ||--o{ MODEL_EXECUTION_RECORDS : "tracks"

    EVALUATION_RUBRICS ||--o{ EVALUATIONS : "guides"
    INTERVIEW_SESSIONS ||--o{ EVALUATIONS : "scored_by"
    INTERVIEW_SESSIONS ||--o| INTERVIEW_REPORTS : "generates"

    ORGANIZATIONS ||--o{ KNOWLEDGE_DOCUMENTS : "maintains"
    KNOWLEDGE_DOCUMENTS ||--o{ DOCUMENT_CHUNKS : "splits_into"
    ORGANIZATIONS ||--o{ AUDIT_LOGS : "audits"
    ORGANIZATIONS ||--o{ NOTIFICATIONS : "sends"

    ORGANIZATIONS {
        uuid id PK
        string name
        string slug UK
        int retention_days
    }
    USERS {
        uuid id PK
        string email UK
        string oidc_sub UK
        string full_name
    }
    ROLES {
        uuid id PK
        string name UK
    }
    PERMISSIONS {
        uuid id PK
        uuid role_id FK
        string resource_action
    }
    ORGANIZATION_MEMBERSHIPS {
        uuid id PK
        uuid org_id FK
        uuid user_id FK
        uuid role_id FK
    }
    JOB_OPENINGS {
        uuid id PK
        uuid org_id FK
        string title
        string experience_level
        string status
    }
    JOB_DESCRIPTIONS {
        uuid id PK
        uuid job_id FK
        text raw_text
        jsonb parsed_json
    }
    COMPETENCIES {
        uuid id PK
        uuid job_id FK
        string name
        boolean is_mandatory
        int weight
    }
    CANDIDATES {
        uuid id PK
        uuid org_id FK
        string full_name
        string email
    }
    RESUMES {
        uuid id PK
        uuid candidate_id FK
        string storage_key
        text extracted_text
        jsonb parsed_claims
    }
    INTERVIEW_TEMPLATES {
        uuid id PK
        uuid job_id FK
        string name
    }
    INTERVIEW_ROUNDS {
        uuid id PK
        uuid template_id FK
        int round_order
        string round_type
        int duration_minutes
    }
    INTERVIEW_INVITATIONS {
        uuid id PK
        uuid org_id FK
        uuid candidate_id FK
        uuid round_id FK
        string token_hash UK
        timestamp scheduled_at
        timestamp expires_at
    }
    INTERVIEW_SESSIONS {
        uuid id PK
        uuid org_id FK
        uuid invitation_id FK
        uuid previous_session_id FK
        string current_state
        timestamp started_at
        timestamp ended_at
    }
    CONSENT_RECORDS {
        uuid id PK
        uuid session_id FK
        boolean accepted
        string policy_version
        timestamp recorded_at
    }
    INTERVIEW_QUESTIONS {
        uuid id PK
        uuid session_id FK
        string phase
        text question_text
        jsonb expected_concepts
    }
    INTERVIEW_RESPONSES {
        uuid id PK
        uuid question_id FK
        text answer_text
        int start_ms
        int end_ms
    }
    TRANSCRIPTS {
        uuid id PK
        uuid session_id FK
        string speaker
        text content
        int timestamp_ms
    }
    RECORDINGS {
        uuid id PK
        uuid session_id FK
        string storage_key
        string status
        int duration_sec
    }
    EVALUATION_RUBRICS {
        uuid id PK
        uuid org_id FK
        uuid job_id FK
        jsonb criteria_json
    }
    EVALUATIONS {
        uuid id PK
        uuid session_id FK
        uuid rubric_id FK
        jsonb evidence_scores
        float uncertainty_score
        boolean human_verified
    }
    INTERVIEW_REPORTS {
        uuid id PK
        uuid session_id FK
        text executive_summary
        string reviewer_recommendation
    }
    KNOWLEDGE_DOCUMENTS {
        uuid id PK
        uuid org_id FK
        string title
        string storage_key
    }
    DOCUMENT_CHUNKS {
        uuid id PK
        uuid document_id FK
        uuid org_id FK
        text chunk_text
        vector embedding
    }
    MODEL_EXECUTION_RECORDS {
        uuid id PK
        uuid session_id FK
        string provider
        string model_name
        int latency_ms
        int tokens_used
    }
    AUDIT_LOGS {
        uuid id PK
        uuid org_id FK
        uuid actor_user_id FK
        string action
        jsonb metadata
        timestamp created_at
    }
    NOTIFICATIONS {
        uuid id PK
        uuid org_id FK
        uuid user_id FK
        string channel
        string status
    }
```

### Database Governance & Operations
- **Tenant Ownership:** Every tenant-owned table carries `org_id` indexed with composite keys `(org_id, id)` and enforced at the repository layer (and optional PostgreSQL Row-Level Security).
- **Constraints & Indexes:** Unique constraints on `token_hash`, `oidc_sub`, and `(org_id, email)`; B-tree indexes on `(org_id, status)`, `(session_id, timestamp_ms)`; HNSW/IVFFlat index on `DOCUMENT_CHUNKS.embedding`.
- **Transaction Boundaries:** Invitation acceptance + session creation, consent persistence + room token issuance, and reviewer override + audit log insertion each execute inside atomic ACID transactions.
- **Data Retention:** Automated scheduled purge job respects `ORGANIZATIONS.retention_days`, deleting expired object-storage recordings and anonymizing candidate PII while preserving aggregate audit metadata.
- **Migration & Backup:** Schema changes managed strictly via **Alembic** forward/backward migrations; automated daily encrypted PostgreSQL snapshots (`pg_dump`/WAL archiving) and point-in-time recovery (PITR) tested quarterly.

---

## 24. Security, Privacy & Multi-Tenant Architecture

```mermaid
flowchart LR
    Req["Incoming Request"] --> TLS["TLS 1.3 + Nginx Rate Limiter"]
    TLS --> AuthCheck{"HR/Admin or Candidate?"}
    AuthCheck -- "HR / Reviewer / Admin" --> OIDC["Validate OIDC Session + RBAC"]
    AuthCheck -- "Candidate" --> TokenCheck["Validate SHA-256 Invite Token + Time Window"]
    OIDC --> Tenant["Bind org_id Tenant Context"]
    TokenCheck --> Tenant
    Tenant --> Guard["Input Sanitizer & Prompt-Injection Filter"]
    Guard --> Service["Domain Service + Signed Presigned URLs (S3)"]
    Service --> Audit["Immutable Audit Log"]
```

- **Secret Management:** Environment-injected secrets via vault/secret manager; `.env` excluded from Git; automated secret scanning in CI.
- **Prompt Injection Defense:** Candidate speech/text and uploaded resumes are wrapped as untrusted data blocks with strict system-instruction separation and output schema validation.
- **File Upload Security:** Magic-byte validation, size limits, malware/extension checks, and non-public S3 buckets accessed only via short-lived presigned URLs.
- **Privacy & AI Governance:** Synthetic candidate data only during development; enterprise DPAs/approvals required before routing candidate PII to external AI providers; zero emotion/appearance scoring.

---

## 25. Proposed API Architecture

| Domain | Endpoint Pattern | Purpose |
| :--- | :--- | :--- |
| **Auth** | `GET /api/v1/auth/me`, `POST /api/v1/auth/logout` | OIDC session & role context |
| **Jobs & Rubrics** | `CRUD /api/v1/jobs`, `POST /api/v1/jobs/{id}/rubrics` | Job openings, JDs, skills, rubrics |
| **Candidates** | `CRUD /api/v1/candidates`, `POST /api/v1/candidates/{id}/resume` | Profiles & resume parsing |
| **Invitations** | `POST /api/v1/invitations`, `GET /api/v1/invitations/{token}` | Schedule rounds & validate candidate link |
| **Onboarding** | `POST /api/v1/invitations/{token}/consent`, `POST /.../system-check` | Record consent & hardware diagnostics |
| **Live Session** | `POST /api/v1/sessions/{id}/join`, `POST /.../end` | Issue LiveKit token & close session |
| **Reports & Review** | `GET /api/v1/sessions/{id}/report`, `PATCH /.../evaluations` | Playback URL, transcript, human override |
| **Knowledge / RAG** | `POST /api/v1/knowledge/documents`, `DELETE /.../documents/{id}` | Company docs ingestion |
| **Admin & Audit** | `GET /api/v1/admin/audit-logs`, `PATCH /api/v1/admin/policies` | Retention, AI providers, audit trail |

---

## 26. Project Folder Structure

```text
HireNexus AI/
├── README.md
├── docker-compose.yml
├── .github/workflows/ci.yml
├── nginx/
│   └── nginx.conf
├── frontend/                  # Next.js + TypeScript + Tailwind + shadcn/ui
│   ├── src/app/(hr)/          # HR Portal (jobs, candidates, schedule, reports)
│   ├── src/app/(candidate)/   # Candidate Portal (/i/[token], consent, check, room)
│   ├── src/app/(admin)/       # Admin & Reviewer Portal
│   └── src/components/        # Shared UI & LiveKit components
├── backend/                   # FastAPI Modular Monolith
│   ├── app/api/               # Versioned REST routers
│   ├── app/core/              # Config, OIDC, RBAC, tenant isolation, telemetry
│   ├── app/models/            # SQLAlchemy 2.0 models
│   ├── app/schemas/           # Pydantic v2 schemas
│   ├── app/services/          # Orchestrator, AI gateway, RAG, resume parser
│   ├── app/workers/           # Celery tasks (ingestion, recording, evaluation)
│   ├── alembic/               # Database migrations
│   └── tests/                 # Pytest unit, integration, AI eval tests
└── agent-worker/              # LiveKit Real-Time AI Interviewer Worker
    ├── worker.py
    ├── state_machine.py
    └── prompts/
```

---

## 27. Phase-Wise Implementation Roadmap (Phases 0–18)

| Phase | Title | Objective | Dependencies | Key Deliverables |
| :--- | :--- | :--- | :--- | :--- |
| **0** | Requirement Analysis & Architecture | Finalize complete system design, DB schema, and security model | None | `README.md`, architecture diagrams, risk register |
| **1** | Repository Foundation & DB Setup | Bootstrap monorepo, Docker Compose, PostgreSQL + pgvector, Alembic | Phase 0 | Running local stack, initial DB migrations |
| **2** | Auth, Company Workspace & Users | Implement OIDC, RBAC, organization multi-tenancy, audit logs | Phase 1 | Tenant-isolated auth & admin user management |
| **3** | HR Portal, Jobs & Candidates | Build HR CRUD for job openings, skills, rubrics, candidate profiles | Phase 2 | HR dashboard UI & APIs |
| **4** | Resume & JD Processing | Implement PyMuPDF/python-docx parsing & structured skill extraction | Phase 1, 3 | Celery doc worker, MinIO storage, parsed claims |
| **5** | Scheduling, Deadlines & Invitations | Build round scheduling (`scheduled_at`, `expires_at`) & secure tokens | Phase 3 | `/i/<token>` generator & time-window validator |
| **6** | Consent, System Checks & Waiting Room | Build candidate onboarding, explicit consent, mic/cam/WebRTC checks | Phase 5 | 4-step candidate onboarding UI + consent DB log |
| **7** | Core Text-Based Interview Engine | Build deterministic interview state machine without voice complexity | Phase 4, 6 | Text-mode interview loop & phase transitions |
| **8** | LLM Integration & Question Gen | Build provider-independent AI Gateway & contextual follow-up engine | Phase 7 | Gemini/OpenAI/Ollama adapters + prompt templates |
| **9** | Technical Evaluation Engine | Build evidence-linked JSON rubric evaluator & reviewer override UI | Phase 8 | Assessment worker, uncertainty flags, report UI |
| **10** | Real-Time Voice Interview System | Integrate LiveKit, Gemini Live / OpenAI Realtime, VAD, interruption handling | Phase 8 | Low-latency voice interviewer worker |
| **11** | Camera & Automatic Recording | Enable LiveKit Composite Egress to S3/MinIO with failure recovery | Phase 6, 10 | Auto-recording pipeline & secure presigned playback |
| **12** | Transcripts & Reporting | Synchronize timestamped transcripts with recording playback & PDF/JSON export | Phase 9, 11 | Interactive transcript-synced HR report |
| **13** | Multi-Round Orchestration | Pass Round 1 evidence/gaps to Round 2+; configurable rounds via DB | Phase 9, 12 | Cross-round context engine & dynamic round builder |
| **14** | Company Knowledge Base & RAG | Ingest company technical docs into pgvector with source-tagged retrieval | Phase 4, 8 | Admin knowledge portal & tenant-isolated RAG |
| **15** | Security Hardening & Privacy | Penetration testing, prompt-injection defense, retention purge jobs | Phase 2–14 | Security audit sign-off, automated retention worker |
| **16** | QA & AI Evaluation Testing | End-to-end Playwright suites, synthetic candidate evals, bias/rubric checks | Phase 15 | Automated CI quality & AI regression gates |
| **17** | Deployment, Performance & Monitoring | Production Docker/Nginx setup, OpenTelemetry, Prometheus, Grafana alerts | Phase 16 | Live staging deployment & latency benchmarks |
| **18** | Enterprise Scalability & Readiness | Load testing, DR/backup drills, multi-region LiveKit tuning, compliance sign-off | Phase 17 | Production v1.0.0 release readiness |

<details>
<summary><strong>Detailed Per-Phase Specifications (Technical Requirements, Acceptance Criteria, Testing, Security & Risks)</strong></summary>

- **Phase 0 (Architecture):** *Tech Req:* GitHub Mermaid diagrams, 27-entity ERD, API contracts. *Acceptance:* Stakeholder architecture approval. *Risks:* Scope creep before coding. *DoD:* Verified `README.md` reviewed by user.
- **Phase 1 (Foundation):** *Tech Req:* FastAPI, Next.js, Postgres 16 + pgvector, Redis, MinIO in Docker Compose. *Acceptance:* `alembic upgrade head` & healthchecks pass. *Testing:* Smoke tests. *Security:* No hardcoded secrets. *DoD:* Clean local boot.
- **Phase 2 (Auth & Tenancy):** *Tech Req:* OIDC JWT validation, RBAC middleware, `org_id` enforcement. *Acceptance:* Cross-tenant access returns `403/404`. *Testing:* Pytest isolation tests. *Risks:* Token/session misconfiguration. *DoD:* Audit logs record all auth events.
- **Phase 3 (HR Portal):** *Tech Req:* Next.js forms + FastAPI CRUD. *Acceptance:* HR creates job, rubric, candidate. *Testing:* Playwright HR flow. *Security:* Input validation. *DoD:* End-to-end job/candidate persistence.
- **Phase 4 (Resume/JD Processing):** *Tech Req:* PyMuPDF, python-docx, Celery, S3 presigned uploads. *Acceptance:* PDF/DOCX parsed into structured JSON in <10s. *Testing:* Malformed file tests. *Security:* Magic-byte checks. *DoD:* Resume claims stored safely.
- **Phase 5 (Scheduling & Invites):** *Tech Req:* SHA-256 hashed tokens, UTC timezone handling. *Acceptance:* Expired/early tokens blocked accurately. *Testing:* Boundary time tests. *Security:* High-entropy tokens + rate limits. *DoD:* Secure invite lifecycle.
- **Phase 6 (Candidate Onboarding):** *Tech Req:* `getUserMedia`, `AudioContext`, WebRTC ICE check, consent persistence. *Acceptance:* Pass/fail/retry per check; no recording before consent. *Testing:* Playwright mocked media devices. *DoD:* Consented candidate enters waiting room.
- **Phase 7 (Text Interview Engine):** *Tech Req:* State machine (`WARMUP`→`TECHNICAL`→`SCENARIO`→`QA`→`CONCLUDE`). *Acceptance:* Deterministic transitions & time-limit exit. *Testing:* State unit tests. *DoD:* Complete text interview persisted.
- **Phase 8 (LLM & Question Gen):** *Tech Req:* Provider-independent gateway, Pydantic structured outputs, injection guards. *Acceptance:* Relevant follow-ups without answer leakage. *Testing:* Synthetic transcript evals. *Risks:* Hallucination. *DoD:* Provenance tags enforced.
- **Phase 9 (Evaluation Engine):** *Tech Req:* Rubric scorer with evidence quotes, uncertainty score, human override. *Acceptance:* Zero emotion/appearance scoring; human override logged. *Testing:* Golden-dataset rubric tests. *DoD:* Verified JSON/UI report.
- **Phase 10 (Real-Time Voice):** *Tech Req:* LiveKit + Gemini Live / OpenAI Realtime + Silero VAD. *Acceptance:* Natural turn-taking & interruption recovery benchmarked. *Testing:* Audio loop latency benchmarks. *Risks:* Network jitter. *DoD:* Stable 30-min voice call.
- **Phase 11 (Camera & Auto Recording):** *Tech Req:* LiveKit Room Composite Egress → S3/MinIO + Celery recovery. *Acceptance:* MP4 playable; failed egress triggers recovery. *Testing:* Simulated disconnect tests. *Security:* Presigned URLs only. *DoD:* Zero lost consented recordings.
- **Phase 12 (Transcripts & Reports):** *Tech Req:* Timestamped transcript viewer synced to video player. *Acceptance:* Clicking transcript seeks video. *Testing:* E2E playback test. *DoD:* HR/Reviewer report complete.
- **Phase 13 (Multi-Round):** *Tech Req:* `previous_session_id` context loader + configurable `INTERVIEW_ROUNDS`. *Acceptance:* Round 2 probes Round 1 gaps without repeating questions. *Testing:* Multi-round integration test. *DoD:* Code-free round configuration.
- **Phase 14 (RAG Knowledge Base):** *Tech Req:* Chunking + pgvector tenant-filtered retrieval. *Acceptance:* AI cites company docs accurately. *Testing:* Retrieval precision/leakage tests. *Security:* Strict `org_id` vector filter. *DoD:* Grounded company-specific Q&A.
- **Phase 15 (Security Hardening):** *Tech Req:* Rate limits, CSP/CORS, retention purge worker, prompt-injection red-teaming. *Acceptance:* OWASP checks pass. *Testing:* Security regression suite. *DoD:* Zero critical/high findings.
- **Phase 16 (QA & AI Eval):** *Tech Req:* Full Pytest + Playwright + AI rubric consistency suite. *Acceptance:* Coverage & AI quality thresholds met. *DoD:* Green CI pipeline.
- **Phase 17 (Deployment & Monitoring):** *Tech Req:* Nginx, TLS, OpenTelemetry, Prometheus, Grafana. *Acceptance:* Dashboards & alerts active. *DoD:* Staging environment verified.
- **Phase 18 (Scalability & Readiness):** *Tech Req:* Concurrent WebRTC load tests, PITR backup/restore drill. *Acceptance:* Target concurrency met with zero data loss. *DoD:* v1.0.0 production sign-off.

</details>

---

## 28. Testing Strategy

- **Unit & Integration (Pytest):** State machine transitions, tenant isolation, token expiry boundaries, resume parsing, and Alembic migrations.
- **End-to-End Browser & Media (Playwright):** Full HR setup → candidate consent → mocked camera/mic system check → waiting room → report review.
- **AI Evaluation & Red-Teaming:** Synthetic candidate transcripts testing rubric consistency, prompt-injection resistance, zero answer leakage, and zero demographic/emotion bias.
- **Real-Time Benchmarking & Load Testing:** Measure STT, VAD turn-detection, and LLM response latency under simulated packet loss and concurrent LiveKit rooms.

---

## 29. Deployment & Observability Strategy

- **Containerized Stack:** Docker & Docker Compose for local/staging (`frontend`, `backend`, `celery-worker`, `agent-worker`, `livekit`, `postgres`, `redis`, `minio`, `nginx`).
- **CI/CD:** GitHub Actions running linting, type-checking, Pytest, Playwright, and container vulnerability scans on every PR.
- **Observability:** OpenTelemetry traces across API → LiveKit Worker → AI Gateway; Prometheus scraping API/worker/LiveKit metrics; Grafana dashboards for latency, egress failure rates, and LLM token usage.

---

## 30. Risks, Dependencies & Unresolved Decisions

| Risk / Decision | Impact | Mitigation / Action Required |
| :--- | :--- | :--- |
| **Real-Time Voice Latency & Jitter** | Poor candidate experience | Benchmark Gemini Live vs OpenAI Realtime on target regions; tune VAD thresholds. |
| **AI Hallucination / Answer Leakage** | Invalid technical assessment | Strict provenance tagging, deterministic state machine, and automated eval tests. |
| **Prompt Injection via Resume/Speech** | AI manipulation | Isolate untrusted inputs in structured data blocks; enforce Pydantic output schemas. |
| **Unresolved: OIDC Provider Choice** | Delays Phase 2 auth | Confirm enterprise IdP (Auth0, Keycloak, or Microsoft Entra ID) before Phase 2. |
| **Unresolved: Cloud Hosting & AI Approval** | Compliance & cost | Confirm AWS/GCP/Azure target and obtain legal approval for external AI APIs. |

---

## 31. Hardware and Software Prerequisites

- **Development Machine:** 16 GB+ RAM (32 GB recommended for local Ollama + LiveKit + Docker stack), 4+ CPU cores, 20 GB free disk space.
- **Software:** Docker Desktop, Python 3.12+, Node.js 20 LTS+, Git, PostgreSQL client tools.
- **Candidate Browser:** Modern Chromium/Firefox/Edge/Safari with WebRTC support, webcam, microphone, and stable broadband.

---

## 32. Cost Considerations

- **AI Inference:** Real-time audio-to-audio APIs (Gemini Live / OpenAI Realtime) charge per audio minute/token—use **Ollama** locally during dev and enforce strict interview duration caps in production.
- **WebRTC & Egress:** LiveKit Cloud vs self-hosted SFU bandwidth & transcoding compute.
- **Storage:** S3/R2 storage and lifecycle policies (auto-delete or archive raw MP4s per `retention_days`).

---

## 33. Future Enhancement Opportunities

- **Collaborative Live Coding Sandbox:** Integrated Monaco editor with sandboxed code execution for algorithmic rounds.
- **System Design Whiteboard:** Real-time diagramming canvas evaluated alongside verbal explanation.
- **ATS Integrations:** Two-way sync with Greenhouse, Lever, Workday, and Ashby.
- **Multilingual Technical Interviews:** Support for global hiring teams with localized UI and speech models.

---

## 34. Expected Business Impact

- **60–80% reduction** in senior engineering hours spent on Round 1 technical screening.
- **Faster hiring velocity** by eliminating multi-day scheduling bottlenecks.
- **Higher hiring signal quality** via standardized rubrics, cross-round memory, and evidence-linked reports.

---

## 35. Definition of MVP

The **Minimum Viable Product (MVP)** is achieved upon completing **Phases 1–12**:
- HR can create a job opening, upload a candidate resume, schedule Round 1 with a start window and deadline, and generate a secure link.
- Candidate completes **Consent → System Check → Waiting Room → Live Voice/Video AI Interview**.
- Consented session is **automatically recorded** to S3/MinIO, transcribed with timestamps, and scored against the rubric for human review.

---

## 36. Initial Implementation Checklist

- [x] **Phase 0:** Requirements analysis, architecture, database ERD, and `README.md` completed.
- [x] **Review Gate:** Architecture approved to begin Phase 1 incremental development.
- [ ] **Phase 1 (In Progress):**
  - [x] Initialize Git repository & `.gitignore`
  - [x] Create `.env.example` & `docker-compose.yml` (PostgreSQL + `pgvector`, Redis, MinIO)
  - [x] Create `backend/requirements.txt`, `backend/app/core/config.py`, and `backend/app/db/session.py`
  - [ ] Create FastAPI entrypoint (`backend/app/main.py`) with `/health` DB check, Alembic setup, and Next.js frontend bootstrap
- [ ] **Phase 2:** Implement OIDC authentication, RBAC, and tenant isolation.
- [ ] **Phase 3–6:** Build HR Portal, Resume Parser, Scheduling, and Candidate Onboarding (`Consent → System Check → Waiting Room`).
- [ ] **Phase 7–12:** Build AI Interview State Machine, LiveKit Voice + Egress Recording, and Evidence-Based Reporting.
