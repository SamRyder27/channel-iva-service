# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| `main` (unreleased) | ✅ |
| `v1.x` (latest GA)  | ✅ |
| `v0.x`              | ❌ |

## Reporting a vulnerability

**Do not open a public issue.** Email **security@hr-iva.example.com** with:
- Affected service / version / commit hash
- Reproduction steps or PoC
- Impact assessment (CIA triad)
- Any suggested mitigation

We will acknowledge within **1 business day**, provide a triage decision within **5 business days**, and target a fix within:
- Critical: 7 days
- High: 30 days
- Medium: 60 days
- Low: 90 days

## Security controls (summary)

- **AuthN**: JWT RS256, 15-min access + 7-day rotating refresh.
- **AuthZ**: Role-based (`EMPLOYEE`, `MANAGER`, `HR_AGENT`, `HR_ADMIN`) + resource-level scopes.
- **Transport**: TLS 1.3 mandatory; HSTS `max-age=31536000; includeSubDomains; preload`.
- **At rest**: KMS-encrypted Postgres, Redis, and Cloud CMS buckets.
- **Secrets**: HashiCorp Vault / AWS Secrets Manager — no secrets in git.
- **SAST / DAST**: Snyk Code, Semgrep, OWASP ZAP nightly.
- **Dependencies**: Renovate + Dependabot; blocked release on any High/Critical CVE.
- **Container**: Trivy scan gate; distroless base images.
- **LLM-specific**:
  - Prompt-injection scanner in front of the model.
  - Output moderation & PII redaction before persistence.
  - Tool-use is allow-listed and rate-limited per user.
- **Audit**: 7-year immutable log on tamper-evident storage (WORM).
- **Compliance**: GDPR, SOC 2 Type II, ISO 27001 controls mapped in `docs/compliance/`.

## Responsible disclosure hall of fame

We publish a monthly `HALL_OF_FAME.md` listing (with consent) researchers who reported valid issues.
