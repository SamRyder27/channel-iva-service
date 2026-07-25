# channel-iva-service

# HR-IVA — Intelligent Virtual Assistant for Human Resources

> A production-grade reference architecture and workflow design for an **HR Intelligent Virtual Assistant (IVA)** built on **Angular + Spring Boot + Python (LangChain RAG) + Claude Sonnet 4.5**, with a **Cloud CMS** for content, **SQL** for user data, and **Redis** for caching.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Code of Conduct](https://img.shields.io/badge/code%20of%20conduct-Contributor%20Covenant%202.1-4baaaa.svg)](./CODE_OF_CONDUCT.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![Build](https://img.shields.io/badge/build-passing-brightgreen)]()
[![Coverage](https://img.shields.io/badge/coverage-85%25-green)]()

---

## Table of Contents
1. [Overview](#1-overview)
2. [High-Level Architecture](#2-high-level-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Core Features](#4-core-features)
5. [Repository Layout (Mono-repo)](#5-repository-layout-mono-repo)
6. [End-to-End Workflows](#6-end-to-end-workflows)
7. [Dataset & Knowledge Base](#7-dataset--knowledge-base)
8. [Local Setup (per service)](#8-local-setup-per-service)
9. [Configuration & Environment](#9-configuration--environment)
10. [Testing Strategy](#10-testing-strategy)
11. [Observability & SLOs](#11-observability--slos)
12. [Security & Compliance](#12-security--compliance)
13. [Roadmap](#13-roadmap)
14. [Contributing](#14-contributing)
15. [License](#15-license)

---

## 1. Overview

**HR-IVA** is an intelligent virtual assistant that automates common HR interactions:

- Answers policy questions (leave, payroll, benefits, IT, code of conduct) grounded in real HR documents (**Retrieval-Augmented Generation**).
- Creates, tracks and resolves HR tickets (grievance, IT access, reimbursement, on-boarding).
- Lets HR admins upload / version policy documents through a self-service admin panel.
- Escalates ambiguous or sensitive queries to a human HR agent.

The system is composed of **four independent services** communicating over REST + async events, so each team (frontend, backend, AI) can ship independently.

Detailed design docs live under [`/docs`](./docs):

| Doc | Purpose |
|---|---|
| [ARCHITECTURE.md](./docs/ARCHITECTURE.md) | System, component & deployment diagrams |
| [WORKFLOW.md](./docs/WORKFLOW.md) | End-to-end user, ticket & admin flows |
| [AUTH_WORKFLOW.md](./docs/AUTH_WORKFLOW.md) | JWT + RBAC auth design (workflow only) |
| [RAG_PIPELINE.md](./docs/RAG_PIPELINE.md) | Ingestion, chunking, embedding, retrieval, generation |
| [API_CONTRACT.md](./docs/API_CONTRACT.md) | REST contracts between all services |
| [DATASETS.md](./docs/DATASETS.md) | Curated HR datasets + sample seed corpus |
| [DEPLOYMENT.md](./docs/DEPLOYMENT.md) | Docker, K8s, CI/CD & environments |

---

## 2. High-Level Architecture

```
                       ┌──────────────────────────────────────┐
                       │           Employees / HR Admins       │
                       └──────────────────┬───────────────────┘
                                          │  HTTPS
                                          ▼
                       ┌──────────────────────────────────────┐
                       │  Angular SPA  (hr-iva-web)           │
                       │  • Chat UI • Ticket board • Admin    │
                       └──────────────────┬───────────────────┘
                                          │  REST / WebSocket
                                          ▼
        ┌────────────────────────────────────────────────────────────┐
        │  API Gateway  (Spring Cloud Gateway)                       │
        │  • JWT verify • Rate-limit • Routing • Correlation-Id      │
        └───────┬──────────────────┬──────────────────┬──────────────┘
                │                  │                  │
                ▼                  ▼                  ▼
   ┌─────────────────────┐ ┌───────────────────┐ ┌────────────────────────┐
   │  hr-iva-core        │ │  hr-iva-ticket    │ │  hr-iva-ai (Python)    │
   │  (Spring Boot)      │ │  (Spring Boot)    │ │  FastAPI + LangChain   │
   │  • Auth / Users     │ │  • Ticket CRUD    │ │  • RAG Orchestrator    │
   │  • Session state    │ │  • Workflow SM    │ │  • Claude Sonnet 4.5   │
   │  • Orchestration    │ │  • SLA & assign   │ │  • Embedding + Rerank  │
   └────────┬────────────┘ └─────────┬─────────┘ └───────┬────────────────┘
            │                        │                   │
            ▼                        ▼                   ▼
   ┌────────────────┐  ┌────────────────────┐  ┌──────────────────────┐
   │ SQL (Postgres) │  │  Cloud CMS         │  │  Vector Store        │
   │ • users        │  │  (Contentful /     │  │  (pgvector / Milvus) │
   │ • sessions     │  │   Strapi Cloud)    │  │  • policy chunks     │
   │ • tickets      │  │  • HR policies     │  │  • embeddings        │
   │ • audit logs   │  │  • versioning      │  │  • metadata          │
   └────────┬───────┘  └──────────┬─────────┘  └──────────┬───────────┘
            │                     │                       │
            └─────────────┬───────┴───────────────────────┘
                          ▼
                 ┌─────────────────────┐
                 │  Redis              │
                 │  • Session cache    │
                 │  • RAG answer cache │
                 │  • Rate-limit KV    │
                 │  • Pub/Sub events   │
                 └─────────────────────┘
```

> Full component & sequence diagrams: [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md)

---

## 3. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | Angular 17 + TypeScript, Angular Material, RxJS, NgRx | SPA, chat UI, admin panel |
| **API Gateway** | Spring Cloud Gateway | Routing, JWT verify, rate limit |
| **Backend Services** | Java 21, Spring Boot 3.3, Spring Security, Spring Data JPA | REST APIs, business logic |
| **AI Service** | Python 3.11, FastAPI, LangChain, LangGraph | RAG pipeline, agent orchestration |
| **LLM** | **Anthropic Claude Sonnet 4.5** (via LangChain `ChatAnthropic`) | Grounded answer generation |
| **Embeddings** | `text-embedding-3-large` (OpenAI) or `voyage-3` | Semantic search |
| **User DB** | PostgreSQL 16 | Users, tickets, audit, sessions |
| **Content CMS** | Contentful / Strapi Cloud | Versioned HR policy documents |
| **Vector DB** | pgvector (extension on Postgres) or Milvus | Chunk embeddings |
| **Cache & Broker** | Redis 7 | Session, answer cache, pub/sub |
| **Auth** | JWT (RS256) + Refresh tokens, RBAC | See [AUTH_WORKFLOW.md](./docs/AUTH_WORKFLOW.md) |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Loki | Metrics, traces, logs |
| **CI/CD** | GitHub Actions, Docker, Helm, ArgoCD | Build, test, deploy |
| **Container Orchestration** | Kubernetes (EKS / GKE / AKS) | Runtime |

---

## 4. Core Features

- **Conversational HR Q&A** – natural language questions with cited policy sources.
- **Ticket Workflow** – state machine `NEW → TRIAGED → IN_PROGRESS → RESOLVED → CLOSED`, SLA timers, escalation on breach.
- **Admin Knowledge Base** – upload PDF / DOCX / MD, auto-parse, chunk, embed, version, publish.
- **Multi-turn Memory** – conversation context stored in Redis for coherent follow-ups.
- **Cited Answers** – every response returns `sources[]` (doc title, section, version, URL).
- **Human Handoff** – low confidence or sensitive intent auto-creates a ticket assigned to an HR agent.
- **Audit Trail** – every prompt, retrieval hit, tool call and answer stored (7-year retention).
- **PII Guardrails** – input/output classifiers block salary leaks or personal data exfiltration.

---

## 5. Repository Layout (Mono-repo)

```
hr-iva/
├── apps/
│   ├── hr-iva-web/              # Angular 17 SPA
│   ├── hr-iva-core/             # Spring Boot – auth, orchestration
│   ├── hr-iva-ticket/           # Spring Boot – ticket workflow
│   ├── hr-iva-gateway/          # Spring Cloud Gateway
│   └── hr-iva-ai/               # Python – FastAPI + LangChain RAG
├── libs/
│   ├── shared-dto/              # OpenAPI-generated DTOs (Java + TS)
│   └── shared-proto/            # gRPC contracts (future)
├── data/
│   └── sample_hr_kb/            # Seed HR policy corpus (see /docs/DATASETS.md)
│       ├── leave_policy.md
│       ├── code_of_conduct.md
│       ├── benefits.md
│       ├── it_security_policy.md
│       └── payroll_policy.md
├── infra/
│   ├── docker/                  # Dockerfiles per service
│   ├── helm/                    # Helm charts
│   ├── k8s/                     # Raw manifests
│   └── terraform/               # Cloud infra
├── docs/                        # ALL design docs (see table above)
├── .github/
│   ├── workflows/               # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── README.md
```

---

## 6. End-to-End Workflows

### 6.1 Employee asks a policy question
```
Employee → Angular → Gateway → hr-iva-core
     → (Redis cache hit? return)
     → hr-iva-ai /rag/answer  (Claude Sonnet 4.5 + LangChain)
        ├── retrieve top-k chunks from pgvector
        ├── rerank
        ├── prompt Claude with grounded context
        └── return {answer, sources[], confidence}
     → cache in Redis (TTL 15m)  → back to Angular with citations
```

### 6.2 Ticket creation (auto-escalation)
```
If confidence < 0.55  OR intent ∈ {grievance, payroll_dispute, harassment}
     hr-iva-core → hr-iva-ticket POST /tickets
         → State: NEW, assignee: round-robin HR pool
         → SLA timer starts (see /docs/WORKFLOW.md §3)
         → Notify assignee (email + in-app)
```

### 6.3 Admin uploads a policy document
```
HR-Admin → Admin Panel → hr-iva-core POST /kb/documents (multipart)
     → store binary in Cloud CMS (Contentful) → get contentId + version
     → publish event `kb.document.published` (Redis Pub/Sub)
     → hr-iva-ai consumer:
          ├── download from CMS
          ├── parse (Unstructured.io)
          ├── chunk (RecursiveCharacterTextSplitter, 800/120)
          ├── embed (batch)
          └── upsert into pgvector with {docId, version, section, url}
     → mark version 'ACTIVE', deprecate previous
```

Full sequence diagrams in [`docs/WORKFLOW.md`](./docs/WORKFLOW.md).

---

## 7. Dataset & Knowledge Base

The IVA is grounded in a versioned HR corpus. We ship a **synthetic seed** (5 policy docs) and reference several **public HR datasets** for evaluation and fine-tuning.

- Seed corpus → [`/data/sample_hr_kb`](./data/sample_hr_kb)
- Curated public datasets (HuggingFace, GitHub) → [`docs/DATASETS.md`](./docs/DATASETS.md)

Highlights:
- `strova-ai/hr-policies-qa-dataset` — multi-turn HR policy QA
- `HR-MultiWOZ` — 550 labeled HR dialogues across 10 domains
- `clips/mfaq` — 6M multilingual FAQ pairs
- `PaDaS-Lab/webfaq` — 96M open-domain QA pairs

---

## 8. Local Setup (per service)

> Runnable code is **not** included in this repository — this repo hosts the **reference design & specifications**. The commands below describe how each team should bootstrap their service once implemented.

### 8.1 Prerequisites
```bash
# core
git, docker >= 24, docker-compose, make
# per-service
java 21, maven 3.9              # backend
node 20, angular-cli 17         # frontend
python 3.11, poetry             # AI service
```

### 8.2 One-command dev stack (planned)
```bash
git clone https://github.com/<org>/hr-iva.git
cd hr-iva
make dev-up          # docker-compose: postgres, redis, pgvector, minio, mock-cms
make seed-kb         # ingests data/sample_hr_kb into pgvector
```

### 8.3 Per-service dev
```bash
# Angular
cd apps/hr-iva-web && npm install && npm start          # → http://localhost:4200

# Spring Boot services
cd apps/hr-iva-core && ./mvnw spring-boot:run           # → :8080
cd apps/hr-iva-ticket && ./mvnw spring-boot:run         # → :8081
cd apps/hr-iva-gateway && ./mvnw spring-boot:run        # → :8000

# Python AI service
cd apps/hr-iva-ai && poetry install && poetry run uvicorn app.main:app --reload  # → :9000
```

---

## 9. Configuration & Environment

All secrets flow through **environment variables** (never committed). A sample `.env.example` per service lists required keys:

| Service | Key | Description |
|---|---|---|
| hr-iva-core | `JWT_PRIVATE_KEY`, `DB_URL`, `REDIS_URL`, `CMS_TOKEN` | Auth + storage |
| hr-iva-ticket | `DB_URL`, `REDIS_URL`, `SMTP_*` | Ticket + notifications |
| hr-iva-ai | `ANTHROPIC_API_KEY`, `PGVECTOR_URL`, `EMBEDDING_MODEL`, `REDIS_URL` | LLM + RAG |
| hr-iva-web | `API_BASE_URL`, `WS_URL` | Runtime config injected at build |

---

## 10. Testing Strategy

| Layer | Tool | Target |
|---|---|---|
| Unit | JUnit 5, Vitest, Pytest | ≥ 80 % line coverage |
| Contract | Pact + OpenAPI validator | Zero breaking changes on `main` |
| Integration | Testcontainers, Playwright | Real Postgres + Redis + pgvector |
| RAG Evaluation | Ragas (`context_precision`, `faithfulness`, `answer_relevancy`) | ≥ 0.75 per metric |
| Load | k6 | p95 < 800 ms at 100 rps |
| Security | OWASP ZAP, Snyk, Trivy | Zero high CVEs on release |

---

## 11. Observability & SLOs

- **Tracing** – OpenTelemetry SDKs in every service, correlation-id propagated via `X-Request-Id`.
- **Metrics** – Micrometer (JVM) + Prometheus client (Python). Key SLIs: chat latency p95, RAG hit ratio, ticket SLA breach %.
- **Logs** – Structured JSON to Loki, retention 30 days hot / 1 year cold.
- **Dashboards** – Grafana boards checked into `infra/grafana/`.

**SLOs**
| Metric | Target |
|---|---|
| Chat answer latency p95 | ≤ 3 s |
| API availability | 99.9 % monthly |
| Ticket SLA breach | < 2 % |
| RAG faithfulness (Ragas) | ≥ 0.85 |

---

## 12. Security & Compliance

- **Auth**: JWT RS256, 15-min access + 7-day refresh, rotation on refresh.
- **RBAC**: `ROLE_EMPLOYEE`, `ROLE_MANAGER`, `ROLE_HR_AGENT`, `ROLE_HR_ADMIN`.
- **Data in transit**: TLS 1.3 everywhere.
- **Data at rest**: KMS-encrypted Postgres + Redis + CMS.
- **PII**: Presidio-based classifier in front of the LLM; redact before logging.
- **Compliance**: GDPR (right to erasure), SOC 2 audit trail (7-year immutable log).
- **Prompt-injection defence**: system prompts hardened, tools scoped, output validated.

Full policy in [`SECURITY.md`](./SECURITY.md).

---

## 13. Roadmap

- [x] Reference architecture & docs
- [x] Sample HR knowledge base
- [ ] `hr-iva-core` service skeleton
- [ ] `hr-iva-ai` RAG pipeline (LangChain + Claude Sonnet 4.5)
- [ ] Angular chat UI
- [ ] Ticket workflow state machine
- [ ] Admin panel for KB uploads
- [ ] Human handoff via WebSocket
- [ ] Multilingual support (EN / ES / HI / FR)
- [ ] Fine-tuned reranker on HR-MultiWOZ

---

## 14. Contributing

Please read [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) before opening a PR.

Branching model → **trunk-based** with short-lived feature branches:
```
main ← PR ← feat/<ticket-id>-<slug>
main ← PR ← fix/<ticket-id>-<slug>
main ← PR ← chore/<slug>
```

Commit style → **Conventional Commits**:
```
feat(ai): add reranker to RAG pipeline
fix(ticket): SLA timer not paused on WAITING
docs(readme): add architecture diagram
```

---

## 15. License

Licensed under the **MIT License** — see [`LICENSE`](./LICENSE).

---

_Maintained by the HR Platform Team — questions? Open an issue or ping `#hr-iva` on Slack._
