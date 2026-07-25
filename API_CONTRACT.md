# HR-IVA — API Contract

All external APIs are prefixed with **`/api`** and versioned via URL segment (`/api/v1/...`). Internal service-to-service APIs live under `/internal/`.

OpenAPI 3.1 specs are published per service:
- `apps/hr-iva-core/openapi.yaml`
- `apps/hr-iva-ticket/openapi.yaml`
- `apps/hr-iva-ai/openapi.yaml`

---

## 1. Common conventions

- `Content-Type: application/json; charset=utf-8`
- Every request carries `X-Request-Id`; if missing, gateway injects one.
- Timestamps are **ISO-8601 UTC** (e.g. `2026-02-14T10:15:32Z`).
- Errors follow **RFC 7807** (`application/problem+json`):
```json
{
  "type": "https://hr-iva/errors/validation",
  "title": "Validation failed",
  "status": 400,
  "detail": "email must be a valid corporate address",
  "instance": "/api/v1/auth/login",
  "traceId": "d2a5..."
}
```
- Pagination: `?page=0&size=20`; response envelope:
```json
{ "items": [...], "page": 0, "size": 20, "total": 137 }
```

---

## 2. `hr-iva-core` — public endpoints

### 2.1 Auth
| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/auth/login` | Password login |
| POST | `/api/v1/auth/refresh` | Rotate tokens |
| POST | `/api/v1/auth/logout` | Revoke refresh + session |
| POST | `/api/v1/auth/password-reset/request` | Email OTP |
| POST | `/api/v1/auth/password-reset/confirm` | Set new password |

### 2.2 Chat
```
POST /api/v1/chat/message
Body: { "sessionId": "uuid?", "message": "How many casual leaves do I get?" }
200 : {
  "sessionId": "uuid",
  "answer": "Full-time employees get 12 casual leaves per year [S1].",
  "sources": [
    { "id": "S1", "docTitle": "Leave Policy",
      "section": "Casual Leave", "version": "v3",
      "url": "https://cms/.../leave-policy#casual" }
  ],
  "confidence": 0.83,
  "intent": "leave_query",
  "escalated": false
}
```

### 2.3 Knowledge Base (Admin)
| Method | Path | Role |
|---|---|---|
| GET | `/api/v1/kb/documents` | HR_AGENT |
| POST | `/api/v1/kb/documents` (multipart) | HR_ADMIN |
| POST | `/api/v1/kb/documents/{id}/rollback/{version}` | HR_ADMIN |
| DELETE | `/api/v1/kb/documents/{id}` | HR_ADMIN |

### 2.4 Health
| Method | Path | Description |
|---|---|---|
| GET | `/actuator/health/liveness` | K8s liveness |
| GET | `/actuator/health/readiness` | K8s readiness |
| GET | `/actuator/prometheus` | Metrics |

---

## 3. `hr-iva-ticket` — public endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/tickets` | Create ticket |
| GET | `/api/v1/tickets` | List (filters: status, category, mine, reports) |
| GET | `/api/v1/tickets/{id}` | Detail (RBAC-checked) |
| POST | `/api/v1/tickets/{id}/events` | Add comment / state change |
| POST | `/api/v1/tickets/{id}/assign` | Reassign (HR_AGENT+) |
| POST | `/api/v1/tickets/{id}/resolve` | Resolve with notes |
| POST | `/api/v1/tickets/{id}/reopen` | Requester within 7d |

Create body:
```json
{
  "category": "leave",
  "priority": "P2",
  "subject": "Sabbatical eligibility",
  "description": "…",
  "source": "iva|manual",
  "sessionId": "uuid?"
}
```

---

## 4. `hr-iva-ai` — internal endpoints

> Only reachable from `hr-iva-core` and `hr-iva-ticket` inside the cluster. No public exposure.

### 4.1 `POST /internal/rag/answer`
```json
Request:
{
  "question": "string",
  "history": [ { "role": "user|assistant", "text": "…" } ],
  "user": { "id": "uuid", "role": "ROLE_EMPLOYEE", "dept": "engineering" },
  "locale": "en-US"
}
Response 200:
{
  "answer": "…",
  "sources": [ { "id": "S1", "docId": "...", "version": "v3",
                 "section": "Casual Leave", "url": "..." } ],
  "confidence": 0.83,
  "intent": "leave_query",
  "tokens": { "prompt": 612, "completion": 189 },
  "latencyMs": 2117
}
```

### 4.2 `POST /internal/kb/ingest` (also invoked via Redis event)
```json
Request: { "contentId": "cms-xyz", "version": "v4" }
Response 202: { "jobId": "uuid" }
```

### 4.3 `POST /internal/embeddings/batch`
Reusable low-level endpoint for other services that want embeddings.

---

## 5. WebSocket

`wss://<host>/ws/chat`
- Auth via `?token=<access>` on connect (short-lived JWT).
- Events:
  - `chat.answer.chunk` (streaming tokens)
  - `chat.answer.done` (final envelope with sources)
  - `ticket.created` (during handoff)
  - `agent.joined` (human handoff established)

---

## 6. Rate limits

Per user (bucketed in Redis):
- `POST /chat/message` — 30 / min, burst 10
- `POST /kb/documents` — 20 / hour (HR_ADMIN)
- Auth `login` — 10 / 15 min per IP + email

Exceeding returns `429` with `Retry-After` header.

---

## 7. Versioning & deprecation

- Additive changes: same version.
- Breaking changes: bump major (`/api/v2/...`), keep v1 for **6 months**.
- Deprecations announced via `Deprecation` and `Sunset` response headers.
