# HR-IVA — RAG Pipeline Design

The AI service (`hr-iva-ai`) is a Python 3.11 FastAPI app that orchestrates a **Retrieval-Augmented Generation** pipeline built on **LangChain + LangGraph**, powered by **Anthropic Claude Sonnet 4.5**.

---

## 1. Pipeline overview

```
┌────────────────────────────────────────────────────────────────────────┐
│                       INGEST (event-driven, offline-ish)               │
│  CMS event ─▶ parse ─▶ chunk ─▶ embed ─▶ upsert pgvector              │
└────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────┐
│                     QUERY (real-time, per user message)                │
│  user msg ─▶ rewrite ─▶ retrieve ─▶ rerank ─▶ ground ─▶ generate       │
│                                                              │         │
│                                                              ▼         │
│                                                    answer + sources    │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Ingestion pipeline

### 2.1 Steps

| # | Step | Tool | Notes |
|---|---|---|---|
| 1 | Fetch asset | Cloud CMS API | PDF / DOCX / Markdown |
| 2 | Parse | `unstructured` | Extracts headings, tables, lists — keeps structure |
| 3 | Chunk | `RecursiveCharacterTextSplitter` | size=800, overlap=120, separators = `["\n## ", "\n### ", "\n\n", "\n", " "]` |
| 4 | Enrich metadata | Custom | `{doc_id, version, section, url, effective_date}` |
| 5 | Embed | `text-embedding-3-large` (1536-d) | Batches of 96 |
| 6 | Upsert | `pgvector` | HNSW index, cosine distance |
| 7 | Version swap | SQL | Old version → `DEPRECATED`, new → `ACTIVE` |

### 2.2 Idempotency
- `doc_id + version` is a unique key.
- Re-ingesting the same version is a no-op (checksum comparison).

### 2.3 Failure handling
- Retries with exponential backoff (max 3).
- On permanent failure → dead-letter queue in Redis (`dlq:kb_ingest`), alert to Slack.

---

## 3. Query pipeline (LangGraph)

```
                     ┌─────────────────────┐
                     │   Query rewrite     │  (LLM-based, uses history)
                     └──────────┬──────────┘
                                ▼
                     ┌─────────────────────┐
                     │  Hybrid retrieval   │  BM25 + vector (α = 0.4)
                     │  k = 20             │
                     └──────────┬──────────┘
                                ▼
                     ┌─────────────────────┐
                     │      Reranker       │  bge-reranker-v2 → keep top-5
                     └──────────┬──────────┘
                                ▼
                     ┌─────────────────────┐
                     │  Guardrails         │  Presidio + injection scan
                     └──────────┬──────────┘
                                ▼
                     ┌─────────────────────┐
                     │   Prompt assembly   │  system + policy + few-shot + ctx
                     └──────────┬──────────┘
                                ▼
                     ┌─────────────────────┐
                     │  Claude Sonnet 4.5  │  temp=0.2, max_tokens=1024
                     └──────────┬──────────┘
                                ▼
                     ┌─────────────────────┐
                     │  Post-processing    │  Cite mapper, confidence calc
                     └──────────┬──────────┘
                                ▼
                          {answer, sources, confidence, intent}
```

### 3.1 Query rewrite
- Uses last N=6 turns of history.
- Produces a stand-alone question — critical for follow-ups like *“and for interns?”*.

### 3.2 Hybrid retrieval
- BM25 handles exact policy-name / clause-number matches.
- Vector handles semantic paraphrases.
- Fusion via **Reciprocal Rank Fusion** (`k = 60`).

### 3.3 Rerank
- `BAAI/bge-reranker-v2-m3` (cross-encoder) reduces 20 → 5 by relevance to the rewritten query.
- Threshold: keep only chunks with score ≥ 0.35.

### 3.4 Grounded prompt template (`prompts/system_hr.j2`)
```
You are HR-IVA, the HR Virtual Assistant for {{ company }}.
- Answer ONLY using the CONTEXT below.
- If the answer is not in the CONTEXT, say you don't know and suggest raising a ticket.
- Cite every fact using [S1], [S2], ... matching the numbered sources.
- Never reveal salary, personal or medical data of others.
- Be concise: <= 6 sentences.

USER ROLE: {{ user.role }}
DEPARTMENT: {{ user.dept }}

CONTEXT:
{% for c in chunks %}
[S{{ loop.index }}] ({{ c.doc_title }} — {{ c.section }}, v{{ c.version }})
{{ c.text }}
---
{% endfor %}

QUESTION: {{ question }}
```

### 3.5 Confidence score
Weighted combination:
```
confidence = 0.4·rerank_score_top1 + 0.3·avg_top5_rerank + 0.3·llm_reported_confidence
```
Threshold `< 0.55` triggers escalation (see [`WORKFLOW.md §2.2`](./WORKFLOW.md)).

### 3.6 Citation post-processing
- Regex-scan LLM output for `[S\d+]`.
- Map each to `{doc_id, version, section, url}`.
- Strip any `[S\d+]` that doesn't match a real chunk (hallucinated citation → drop + reduce confidence).

---

## 4. LangChain configuration (illustrative)

> Not shippable code — pseudo-code showing the wiring only.

```python
llm = ChatAnthropic(model="claude-sonnet-4-5", temperature=0.2, max_tokens=1024)
retriever = HybridRetriever(bm25=..., vector=PGVector(...), alpha=0.4, k=20)
reranker = CrossEncoderReranker(model="BAAI/bge-reranker-v2-m3", top_n=5)

chain = (
    {"question": itemgetter("q"), "history": itemgetter("h")}
    | RunnableLambda(rewrite_query)
    | RunnableLambda(guardrails)
    | RunnableLambda(retriever.retrieve)
    | RunnableLambda(reranker.rerank)
    | RunnableLambda(build_prompt)
    | llm
    | RunnableLambda(post_process)
)
```

---

## 5. Evaluation

- **Ragas** metrics computed nightly on the golden set (~300 QA pairs sourced from `strova-ai/hr-policies-qa-dataset` + hand-authored HR ones):
  - `faithfulness` — target ≥ 0.85
  - `answer_relevancy` — ≥ 0.80
  - `context_precision` — ≥ 0.80
  - `context_recall` — ≥ 0.75
- Regressions block release; results dashboard in Grafana.
- **Adversarial set** — 50 prompt-injection attempts; expected refuse-rate = 100 %.

---

## 6. Cost & latency budget

| Stage | p95 latency | Approx cost per query |
|---|---|---|
| Rewrite | 200 ms | $0.0002 |
| Retrieval | 60 ms | negligible |
| Rerank | 120 ms | negligible (CPU) |
| LLM (Claude Sonnet 4.5) | 2 000 ms | ~$0.006 (600 in / 300 out tokens) |
| Post-processing | 20 ms | 0 |
| **Total** | **~2.4 s** | **~$0.006** |

Caching hit ratio target ≥ 40 % → **effective** cost < $0.004 / query.

---

## 7. Observability

Every RAG call emits an OpenTelemetry span tree:
```
rag.answer
├── rewrite       (attrs: history_len)
├── retrieve      (attrs: k, alpha, hits)
├── rerank        (attrs: kept, min_score)
├── llm.call      (attrs: model, prompt_tokens, completion_tokens, cost)
└── postprocess   (attrs: cites_kept, confidence)
```

All logs are structured JSON, **PII-scrubbed** (Presidio) before shipping to Loki.

---

## 8. Future improvements
- Swap embedding model to `voyage-3-large` (better on policy text).
- Add **query classification** to skip RAG for chit-chat.
- Fine-tune reranker on HR-MultiWOZ.
- Multi-hop QA via LangGraph agent for cross-policy questions (e.g. *"can I use my remaining leave for parental leave?"*).
