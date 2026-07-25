# HR-IVA — Authentication & Authorisation Workflow

> **Design only** — this document specifies the intended flows, tokens and roles. No code is included per project scope.

---

## 1. Requirements

- Employees log in with **corporate email + password** (or SSO in the future).
- Support **stateless** APIs via JWT so any service can verify locally.
- Support **role-based access control** for at least 4 roles.
- Support **token refresh** without repeated login.
- Support **revocation** (logout, admin-forced sign-out, password change).
- Be ready for **SSO via SAML / OIDC** (Okta / Azure AD) without redesign.
- All auth events must be **audited** (7-year retention).

---

## 2. Roles

| Role | Inherits | Description |
|---|---|---|
| `ROLE_EMPLOYEE` | — | Chat, own tickets, own profile |
| `ROLE_MANAGER` | EMPLOYEE | + view reports’ tickets |
| `ROLE_HR_AGENT` | EMPLOYEE | + handle assigned tickets, override AI |
| `ROLE_HR_ADMIN` | HR_AGENT | + manage KB, users, analytics |

Roles are stored on the `users` table. A user can hold **multiple** roles.

---

## 3. Token design

### 3.1 Access token (JWT, RS256)
| Claim | Value |
|---|---|
| `iss` | `hr-iva-core` |
| `sub` | user UUID |
| `aud` | `hr-iva` |
| `iat` | issue time |
| `exp` | +15 min |
| `roles` | `["ROLE_EMPLOYEE", ...]` |
| `dept` | e.g. `"engineering"` |
| `sid` | opaque session id |
| `jti` | unique id (for revocation) |

Signed with a rotating RSA key pair; public keys served via **JWKS** at `/.well-known/jwks.json`.

### 3.2 Refresh token
- **Opaque** (256-bit random, stored server-side hashed).
- **7-day** TTL, single-use, rotated on every refresh.
- Bound to a **device fingerprint** (UA + IP subnet); mismatch triggers step-up auth.
- Stored in `refresh_tokens(id, user_id_hash, family_id, expires_at, revoked_at)`.

### 3.3 Storage
| Token | Where stored client-side |
|---|---|
| Access | Memory (JS variable) — never `localStorage` |
| Refresh | HTTP-only, Secure, SameSite=Lax cookie, path `/api/auth` |

---

## 4. Flow diagrams

### 4.1 Login (password grant)
```mermaid
sequenceDiagram
    participant U as User (Angular)
    participant GW as Gateway
    participant C as hr-iva-core
    participant DB as Postgres
    participant R as Redis

    U->>GW: POST /api/auth/login {email, pwd}
    GW->>C: forward
    C->>DB: SELECT user WHERE email=?
    DB-->>C: user + bcrypt hash
    C->>C: bcrypt.verify(pwd, hash)
    alt invalid
        C->>R: INCR loginfail:{email} (window 15m)
        C-->>U: 401
    else valid
        C->>C: mint access JWT (15m) + refresh (7d)
        C->>DB: INSERT refresh_tokens
        C->>R: SET session:{sid} = {roles, dept} TTL 30m
        C->>DB: INSERT audit_log(event=LOGIN)
        C-->>U: 200 {accessToken}  (+ Set-Cookie refresh)
    end
```

### 4.2 Refresh
```mermaid
sequenceDiagram
    participant U as SPA
    participant C as hr-iva-core

    U->>C: POST /api/auth/refresh (cookie=refresh)
    C->>C: lookup hash(refresh) in DB
    alt not found / expired / revoked
        C-->>U: 401  (force re-login)
    else valid
        C->>C: rotate — revoke old, issue new refresh + access
        C-->>U: 200 {accessToken} (+ new refresh cookie)
    end
```

### 4.3 Logout
```
POST /api/auth/logout
  → revoke refresh token family
  → DELETE session:{sid} in Redis
  → audit LOGOUT
  → 204
```

### 4.4 Password change / reset → **revoke all sessions**
```
UPDATE users SET password_hash = ?
DELETE refresh_tokens WHERE user_id = ?
DEL   Redis session:*  where user_id=?
audit PASSWORD_CHANGED
```

---

## 5. Authorisation at the service boundary

```
Angular ──Bearer <access>──▶ Gateway
                              │
                              ├── verify signature via cached JWKS
                              ├── check exp / aud / iss
                              ├── attach parsed claims as headers:
                              │      X-User-Id, X-Roles, X-Dept, X-Session-Id
                              └── forward to downstream service
```

- Downstream services **trust** headers only when the request arrives via the gateway (mTLS or private network).
- Each endpoint declares required roles, e.g. `@PreAuthorize("hasRole('HR_ADMIN')")`.
- Resource-level checks (e.g. “can this user read this ticket?”) live in the service, not the gateway.

---

## 6. Brute-force & abuse protection

| Control | Setting |
|---|---|
| Failed-login counter | 5 per 15 min per email → 15-min lockout |
| Failed-login counter (IP) | 20 per 15 min → CAPTCHA challenge |
| Password policy | ≥ 12 chars, upper+lower+digit+symbol; zxcvbn score ≥ 3 |
| Bcrypt cost | 12 (rotate up when hardware permits) |
| Session cap | 5 active refresh tokens per user (oldest evicted) |

---

## 7. Future — SSO (SAML / OIDC)

Adding SSO does **not** change downstream services because they only trust our internal JWT.

```
Angular → /api/auth/sso/{provider}     (Okta / Azure AD)
       ↓
Provider redirects with SAML/OIDC assertion
       ↓
hr-iva-core validates assertion → maps external user → issues internal JWT
```

Local password login remains available as a break-glass mechanism guarded by a feature flag.

---

## 8. Audit events

Every auth event writes to `audit_log`:
`LOGIN_SUCCESS, LOGIN_FAILURE, LOGOUT, TOKEN_REFRESH, PASSWORD_CHANGED, ROLE_GRANTED, ROLE_REVOKED, MFA_ENROLLED, MFA_VERIFIED, ACCOUNT_LOCKED`.

Fields: `actor_id, ip, user_agent, ts, correlation_id, result, reason`.

---

## 9. Open items (tracked as ADRs)

- ADR-0005: **MFA enrolment** (TOTP first, WebAuthn later).
- ADR-0006: **Step-up auth** for sensitive HR actions (view salary, close harassment ticket).
- ADR-0007: **Delegated admin** — HR admins scoped by business unit.
