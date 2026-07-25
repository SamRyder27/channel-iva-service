# HR-IVA — Architecture

> This document is the single source of truth for the **system, component, deployment and data architecture** of HR-IVA.

## 1. Guiding principles

1. **Domain-first services** — each bounded context (auth, tickets, AI) owns its data and API.
2. **Ground before generate** — the LLM never answers policy questions without retrieved evidence.
3. **Event-driven where it helps** — knowledge-base updates propagate via Redis pub/sub, not direct calls.
4. **Everything observable** — traces, metrics, logs from day one.
5. **Zero-trust** — every internal call is authenticated (mTLS + JWT) and authorised.

## 2. Context (C4 – Level 1)

```
                       ┌───────────────────────────┐
                       │   Employees & HR Admins    │
                       └────────────┬──────────────┘
                                    │
                                    ▼
                       ┌───────────────────────────┐
        ┌─────────────►│         HR-IVA             │◄──────────────┐
        │              └───────────────────────────┘               │
        │                        │        │                        │
        ▼                        ▼        ▼                        ▼
┌───────────────┐        ┌─────────────┐  ┌──────────────┐  ┌────────────────┐
│  Identity     │        │  HRIS       │  │  Cloud CMS   │  │  Email / Chat  │
│  Provider     │        │  (Workday…) │  │  (Contentful)│  │  (SES / Slack) │
│  (Okta / AD)  │        └─────────────┘  └──────────────┘  └────────────────┘
└───────────────┘
```

## 3. Container view (C4 – Level 2)

```
┌────────────────────────────── HR-IVA ────────────────────────────────┐
│                                                                       │
│   ┌──────────────────┐      ┌─────────────────────┐                   │
│   │ hr-iva-web       │◄────►│ hr-iva-gateway      │                   │
│   │ Angular 17 SPA   │      │ Spring Cloud GW     │                   │
│   └──────────────────┘      └──────────┬──────────┘                   │
│                                        │                              │
│           ┌────────────────────────────┼────────────────────────┐     │
│           ▼                            ▼                        ▼     │
│  ┌────────────────┐          ┌────────────────┐        ┌──────────────┴┐│
│  │ hr-iva-core    │          │ hr-iva-ticket  │        │ hr-iva-ai     ││
│  │ (Spring Boot)  │          │ (Spring Boot)  │        │ (Python/Fast) ││
│  │ auth, session, │          │ workflow SM,   │        │ RAG,LangChain,││
│  │ orchestration  │          │ SLA, escalate  │        │ Claude 4.5    ││
│  └───────┬────────┘          └────────┬───────┘        └──────┬────────┘│
│          │                            │                       │        │
│   ┌──────▼───────┐          ┌─────────▼──────┐        ┌───────▼───────┐│
│   │ Postgres     │          │ Postgres       │        │ pgvector      ││
│   │ (users,      │          │ (tickets,      │        │ (embeddings)  ││
│   │  audit)      │          │  sla_events)   │        │               ││
│   └──────────────┘          └────────────────┘        └───────────────┘│
│                                                                        │
│                 ┌──────────────────────────────────────────┐           │
│                 │ Redis (cache, session, pub/sub)          │           │
│                 └──────────────────────────────────────────┘           │
│                                                                        │
│                 ┌──────────────────────────────────────────┐           │
│                 │ Cloud CMS (Contentful) — policy docs      │           │
│                 └──────────────────────────────────────────┘           │
└────────────────────────────────────────────────────────────────────────┘
```

## 4. Sequence — “Employee asks a policy question”

```mermaid
sequenceDiagram
    autonumber
    participant U as Employee (Angular)
    participant GW as Gateway
    participant C as hr-iva-core
    participant R as Redis
    participant AI as hr-iva-ai
    participant V as pgvector
    participant L as Claude Sonnet 4.5

    U->>GW: POST /api/chat/message {msg, sessionId}
    GW->>C: forward + inject JWT claims
    C->>R: GET session:{sessionId}
    R-->>C: history
    C->>R: GET answer_cache:{hash(msg,role)}
    alt cache hit
        R-->>C: cached answer
        C-->>GW: 200 OK
        GW-->>U: answer + sources
    else miss
        C->>AI: POST /rag/answer {msg, history, role}
        AI->>V: k-NN search embeddings
        V-->>AI: top-k chunks
        AI->>AI: rerank + assemble grounded prompt
        AI->>L: chat.completion (Claude Sonnet 4.5)
        L-->>AI: answer
        AI-->>C: {answer, sources, confidence}
        C->>R: SET answer_cache TTL 15m
        C->>R: APPEND session history
        alt confidence < 0.55 OR sensitive
            C->>hr-iva-ticket: POST /tickets (auto-escalation)
        end
        C-->>GW: 200 OK
        GW-->>U: answer + sources
    end
```

## 5. Sequence — “HR Admin uploads a policy document”

```mermaid
sequenceDiagram
    autonumber
    participant A as HR Admin (Angular)
    participant GW as Gateway
    participant C as hr-iva-core
    participant CMS as Cloud CMS
    participant R as Redis (pub/sub)
    participant AI as hr-iva-ai
    participant V as pgvector

    A->>GW: POST /api/kb/documents (multipart PDF)
    GW->>C: forward
    C->>CMS: upload asset + create entry (draft)
    CMS-->>C: {contentId, version}
    C->>CMS: publish entry
    C->>R: PUBLISH kb.document.published {contentId, version}
    C-->>A: 202 Accepted {jobId}

    R-->>AI: event kb.document.published
    AI->>CMS: GET asset
    AI->>AI: parse -> chunk -> embed
    AI->>V: UPSERT chunks (docId, version, section, url)
    AI->>V: MARK previous version inactive
    AI->>R: PUBLISH kb.ingest.completed {jobId}
    R-->>C: subscribe update
    C-->>A: (WS) job completed
```

## 6. Component view — `hr-iva-ai` (Python)

```
apps/hr-iva-ai/
├── app/
│   ├── main.py                # FastAPI entry
│   ├── api/
│   │   ├── rag_router.py      # POST /rag/answer
│   │   └── ingest_router.py   # POST /kb/ingest (event-driven)
│   ├── rag/
│   │   ├── pipeline.py        # LangChain LCEL graph
│   │   ├── retriever.py       # pgvector + BM25 hybrid
│   │   ├── reranker.py        # cross-encoder (bge-reranker-v2)
│   │   ├── llm.py             # ChatAnthropic(Claude Sonnet 4.5)
│   │   └── memory.py          # Redis-backed conversation buffer
│   ├── ingest/
│   │   ├── parser.py          # Unstructured.io
│   │   ├── chunker.py         # RecursiveCharacterTextSplitter
│   │   └── embedder.py        # batched
│   ├── guardrails/
│   │   ├── pii.py             # Presidio
│   │   └── prompt_injection.py
│   └── prompts/
│       ├── system_hr.j2
│       └── refuse.j2
```

## 7. Data model — key tables

### 7.1 `hr-iva-core` (Postgres)
```sql
users(id UUID PK, email, hashed_pwd, role, status, created_at, ...)
sessions(id UUID PK, user_id FK, started_at, last_seen)
audit_log(id BIGSERIAL, actor_id, action, resource, ts, payload JSONB)
```

### 7.2 `hr-iva-ticket` (Postgres)
```sql
tickets(id UUID PK, requester_id, assignee_id, state, priority, category,
        sla_due_at, created_at, updated_at, source /*iva|manual*/)
ticket_events(id, ticket_id, type /*state_change|comment|assign*/, actor_id, payload JSONB, ts)
```

### 7.3 `hr-iva-ai` (pgvector)
```sql
kb_documents(id UUID PK, cms_content_id, title, version, status /*ACTIVE|DEPRECATED*/, published_at)
kb_chunks(id BIGSERIAL, doc_id FK, section, text, embedding vector(1536), tokens, url)
CREATE INDEX ON kb_chunks USING hnsw (embedding vector_cosine_ops);
```

## 8. Cross-cutting concerns

### 8.1 AuthN / AuthZ
See [`AUTH_WORKFLOW.md`](./AUTH_WORKFLOW.md). Every service verifies the JWT locally via the gateway’s JWKS endpoint (cached in Redis).

### 8.2 Caching layers
| Cache key | TTL | Purpose |
|---|---|---|
| `session:{id}` | 30 min | Conversation history |
| `answer_cache:{sha1(role\|msg)}` | 15 min | Deduplicate identical questions |
| `jwks` | 24 h | Public keys for JWT verify |
| `kb_meta:{docId}` | 5 min | Doc metadata for citations |
| `rate:{userId}:{min}` | 60 s | Sliding-window rate limit |

### 8.3 Async event bus (Redis Pub/Sub)
| Channel | Publisher | Consumer | Payload |
|---|---|---|---|
| `kb.document.published` | hr-iva-core | hr-iva-ai | `{contentId, version}` |
| `kb.ingest.completed` | hr-iva-ai | hr-iva-core | `{jobId, docId}` |
| `ticket.state_changed` | hr-iva-ticket | hr-iva-core | `{ticketId, from, to}` |
| `chat.escalated` | hr-iva-core | hr-iva-ticket | `{sessionId, reason}` |

For higher scale, replace Redis Pub/Sub with **Kafka** or **NATS JetStream** (see ADR-0003).

## 9. Deployment (K8s)

```
namespace: hr-iva
┌──────────────────────────── Ingress (nginx / Istio) ───────────────────────────┐
│                                                                                 │
│  Deployment hr-iva-web    (2 replicas, HPA on CPU)                              │
│  Deployment hr-iva-gateway(3 replicas, HPA on rps)                              │
│  Deployment hr-iva-core   (3 replicas)                                          │
│  Deployment hr-iva-ticket (2 replicas)                                          │
│  Deployment hr-iva-ai     (2 replicas, GPU optional for reranker)               │
│                                                                                 │
│  StatefulSet postgres     (managed RDS in prod)                                 │
│  StatefulSet redis        (managed ElastiCache in prod)                         │
│  StatefulSet pgvector     (extension on same Postgres in prod)                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

Full Helm values → `infra/helm/hr-iva/values-<env>.yaml`.

## 10. Non-functional requirements

| Category | Target |
|---|---|
| Availability | 99.9 % monthly |
| Chat p95 latency | ≤ 3 s (cache miss), ≤ 250 ms (cache hit) |
| Throughput | 100 rps sustained per region |
| RPO / RTO | 5 min / 30 min |
| Data retention | Chat: 90 d, Tickets: 7 y, Audit: 7 y (WORM) |

## 11. ADRs

Architecturally significant decisions are recorded under `docs/adr/`:
- `0001-choose-claude-sonnet-4-5.md`
- `0002-hybrid-retrieval-bm25-plus-vector.md`
- `0003-redis-pubsub-vs-kafka.md`
- `0004-monorepo-vs-polyrepo.md`

See the [ADR template](./adr/0000-template.md).
