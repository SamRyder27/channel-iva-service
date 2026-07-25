# Code of Conduct

_HR-IVA project — adapted from **Contributor Covenant v2.1** with additional engineering-quality rules._

## 1. Our Pledge

We as members, contributors, and leaders pledge to make participation in the HR-IVA community a harassment-free experience for everyone, regardless of age, body size, visible or invisible disability, ethnicity, sex characteristics, gender identity and expression, level of experience, education, socio-economic status, nationality, personal appearance, race, religion, or sexual identity and orientation.

We pledge to act and interact in ways that contribute to an open, welcoming, diverse, inclusive, and healthy community.

## 2. Our Standards

**Examples of positive behaviour**
- Demonstrating empathy and kindness toward other people.
- Being respectful of differing opinions, viewpoints, and experiences.
- Giving and gracefully accepting constructive feedback.
- Accepting responsibility and apologising to those affected by our mistakes.
- Focusing on what is best not just for us as individuals, but for the overall community.

**Examples of unacceptable behaviour**
- The use of sexualised language or imagery, and sexual attention or advances of any kind.
- Trolling, insulting or derogatory comments, and personal or political attacks.
- Public or private harassment.
- Publishing others' private information, such as a physical or email address, without their explicit permission.
- Other conduct which could reasonably be considered inappropriate in a professional setting.

## 3. Enforcement Responsibilities

Community leaders are responsible for clarifying and enforcing our standards of acceptable behaviour and will take appropriate and fair corrective action in response to any behaviour that they deem inappropriate, threatening, offensive, or harmful.

## 4. Scope

This Code of Conduct applies within all community spaces — the GitHub repository, issue tracker, pull requests, code review comments, Slack channels, mailing lists, video calls, and any offline events — and also applies when an individual is officially representing the community in public spaces.

## 5. Reporting

Instances of abusive, harassing, or otherwise unacceptable behaviour may be reported to the maintainers responsible for enforcement at **conduct@hr-iva.example.com**. All complaints will be reviewed and investigated promptly and fairly. All community leaders are obligated to respect the privacy and security of the reporter of any incident.

## 6. Enforcement Guidelines

Community leaders will follow these Community Impact Guidelines in determining the consequences for any action they deem in violation of this Code of Conduct:

| Level | Community impact | Consequence |
|---|---|---|
| 1. **Correction** | Use of inappropriate language or other behaviour deemed unprofessional. | Private, written warning with clarity around the nature of the violation. |
| 2. **Warning** | A violation through a single incident or series of actions. | Warning with consequences for continued behaviour. |
| 3. **Temporary Ban** | A serious violation of community standards, including sustained inappropriate behaviour. | Temporary ban from any sort of interaction or public communication with the community. |
| 4. **Permanent Ban** | Demonstrating a pattern of violation, harassment, or aggression. | Permanent ban from any sort of public interaction within the community. |

---

## 7. Engineering Code of Conduct  _(project-specific)_

Beyond interpersonal conduct, every contributor commits to the following **industry-level engineering standards**.

### 7.1 Code quality
- **Follow the style guide** of the language:
  - Java → Google Java Style + Checkstyle enforced in CI.
  - TypeScript / Angular → Angular Style Guide + ESLint + Prettier.
  - Python → PEP-8 + Ruff + Black + isort + mypy (strict).
- **Keep functions small** — a function/method should do one thing; target < 40 LOC / cyclomatic complexity ≤ 10.
- **Meaningful names** — no single-letter variables outside tight loops; no Hungarian notation.
- **No commented-out code** — delete it; git remembers.
- **No `TODO` without an issue link** — `// TODO(#123): ...`.

### 7.2 Testing
- **Test-first for bug fixes** — every fix must ship with a regression test that fails on `main`.
- **≥ 80 % line coverage** on new modules; PRs that lower coverage are blocked.
- **No `@Ignore` / `@Disabled` / `.skip` on `main`** without an open issue and expiry date.
- **RAG changes** must ship a Ragas evaluation report showing no regression on the golden set.

### 7.3 Reviews
- **Two-approver rule** for `main`; one must be a domain owner (see `CODEOWNERS`).
- **Review within 1 business day** — if you cannot, reassign.
- **Be kind, be specific** — critique the code, not the author. Prefer suggestions over demands.
- **Automated checks must be green** before human review.

### 7.4 Security
- **Never commit secrets** — `git-secrets` + `pre-commit` + GitHub secret scanning enforced.
- **Dependencies** — Renovate/Dependabot PRs must be reviewed weekly; high-severity CVEs block release.
- **Input validation** at every trust boundary (Angular → Gateway → Service → DB / LLM).
- **Least privilege** — every IAM role, DB user, K8s ServiceAccount scoped to exactly what it needs.
- **Prompt-injection** — user text is never concatenated into system prompts; tools are allow-listed.

### 7.5 Documentation
- Public APIs are documented with **OpenAPI 3.1**; breaking changes bump the major version.
- Every service has a `README.md` with: purpose, ports, env vars, how to run, how to test.
- Architecturally significant decisions live as **ADRs** in `docs/adr/NNN-title.md` (see [ADR template](./docs/adr/0000-template.md)).

### 7.6 Git & PR hygiene
- **Conventional Commits** (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- **Small PRs** — target ≤ 400 LOC diff; larger PRs must be pre-agreed with the tech lead.
- **Rebase, don't merge** feature branches; use squash-merge into `main`.
- **PR description must include**: what, why, screenshots (UI), test evidence, rollback plan.

### 7.7 Observability & Ops
- Every new endpoint emits: **request count, latency, error rate**, correlation-id.
- Every LLM call logs: model, tokens, cost, latency, retrieval hit-ids (never PII).
- **On-call rotation** — every engineer takes a week per quarter; incidents get a blameless post-mortem within 5 business days.

### 7.8 Data & privacy
- **PII minimisation** — do not persist employee text longer than needed; hash user-ids in analytics.
- **Right to erasure** — every table storing user data has a documented deletion path.
- **No production data in dev / staging** — synthetic or anonymised fixtures only.

### 7.9 AI-specific rules
- **Ground first, generate second** — the assistant must refuse or escalate rather than hallucinate.
- **Cite sources** — every user-visible answer includes doc-id + version + section.
- **Model choice is a decision, not a default** — any model swap requires an ADR + eval report.
- **Prompts are code** — versioned in the repo under `apps/hr-iva-ai/prompts/`, unit-tested with golden IO.

---

## 8. Attribution

This Code of Conduct is adapted from the [Contributor Covenant](https://www.contributor-covenant.org), version 2.1, available at
https://www.contributor-covenant.org/version/2/1/code_of_conduct.html.

Engineering standards are inspired by the Google Engineering Practices, Microsoft Secure SDL, and OpenSSF Best Practices Badge.
