# Contributing to HR-IVA

Thanks for your interest! This guide covers everything you need to open a great pull request.

---

## 1. Before you start

1. Read the [Code of Conduct](./CODE_OF_CONDUCT.md) — including the **Engineering Code of Conduct** in §7.
2. Skim the [Architecture](./docs/ARCHITECTURE.md) and pick the service you want to touch.
3. Search existing issues; if none matches, **open one first** to align on approach.

## 2. Workflow

```
┌────────────┐   fork/clone   ┌────────────┐   PR    ┌────────────┐
│  main      │ ─────────────▶ │ feat/xxx   │ ──────▶ │ code review │
│  (trunk)   │                │ short-lived│         │ + CI green  │
└────────────┘                └────────────┘         └─────┬──────┘
       ▲                                                    │
       └────────────── squash-merge ◀───────────────────────┘
```

### 2.1 Branch names
```
feat/<ISSUE-ID>-<short-slug>       # new feature
fix/<ISSUE-ID>-<short-slug>        # bug fix
docs/<slug>                        # documentation
chore/<slug>                       # tooling, deps
refactor/<slug>                    # non-behaviour code change
```

### 2.2 Commit messages — **Conventional Commits**
```
<type>(<scope>): <subject>

<body — optional, wrap at 72 cols>

<footer — BREAKING CHANGE / Refs #123>
```
Examples
```
feat(ai): add cross-encoder reranker to RAG pipeline
fix(ticket): pause SLA when state=WAITING_FOR_USER
docs(readme): document env variables for hr-iva-core
```

### 2.3 Pull requests
- **Size** — aim for ≤ 400 LOC diff. Split larger work.
- **Description** must contain:
  - **What** changed and **why**.
  - **How** it was tested (paste command output or link to CI run).
  - **Screenshots / recordings** for any UI change.
  - **Rollback plan** for infra changes.
- **Checklist** (auto-inserted from PR template):
  - [ ] Tests added / updated
  - [ ] Docs updated (README / ADR / OpenAPI)
  - [ ] No secrets, no PII in fixtures
  - [ ] `make lint test` green locally
  - [ ] Linked to an issue

### 2.4 Reviews
- **2 approvals** required for `main` (one from `CODEOWNERS`).
- CI must be green before human review.
- Address every comment or reply explaining why not.

## 3. Local development

See per-service instructions in the [main README](./README.md#8-local-setup-per-service).

Quick health-check before pushing:
```bash
make lint      # runs checkstyle, eslint, ruff
make test      # runs unit + contract tests
make security  # trivy + snyk + git-secrets
```

## 4. Adding a new service or dependency

- Open an **ADR** in `docs/adr/NNN-<title>.md` using the [template](./docs/adr/0000-template.md).
- Get sign-off from **at least one** tech lead **before** implementation.
- New runtime deps require a security review (Snyk report attached to the PR).

## 5. AI/LLM contributions

- **Prompt changes** live in `apps/hr-iva-ai/prompts/` and are unit-tested with golden IO pairs.
- **Model changes** require an ADR + a Ragas evaluation report on the golden set.
- **Retrieval changes** must include a `context_precision` + `context_recall` comparison.

## 6. Releasing

- `main` is always releasable.
- Tag releases with `vMAJOR.MINOR.PATCH` following SemVer.
- Changelog is generated from Conventional Commits (`release-please`).

## 7. Getting help

- Slack: `#hr-iva-dev`
- Weekly office hours: Thu 15:00 UTC
- Security issues → **do NOT** open a public issue, follow [SECURITY.md](./SECURITY.md).

Happy shipping! 🚀
