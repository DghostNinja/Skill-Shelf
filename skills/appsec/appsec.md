---
name: Application Security Review
slug: appsec
description: Structured review of web applications for security flaws with a hard false-positive gate and evidence standards.
category: Security
version: 1.2.0
date: 2026-11-26
tags: [appsec, owasp, review, web, triage, validation]
related: [web-pentesting, finding-triage, vulnerability-report-writer, android-pentesting]
---

# Application Security Review

A structured, repeatable process for security-reviewing a web application before launch. Output is a prioritized list of findings with evidence and remediation guidance — **and an explicit list of candidates you dropped** so reviewers do not re-litigate them.

## Phase 1 — Threat Modeling

1. **Inventory the surface** — every URL, API endpoint, and data flow.
2. **Identify assets** — PII, payment data, credentials, secrets.
3. **Define trust boundaries** — user → edge → app → db, and third parties.
4. **Enumerate threat scenarios** using STRIDE per component.

```yaml
component: checkout-service
threats:
  - spoofing:    forged order webhook
  - tampering:   price modified in request body
  - repudiation: no audit log on refund
  - information_disclosure: verbose stack traces in /errors
  - dos: unauthenticated coupon endpoint
  - elevation: admin role assigned via client-supplied value
```

## Phase 2 — OWASP Top 10 Checklist

Review the application against the current Top 10. The highest-value checks:

| # | Area | Typical finding | How to test |
| - | ---- | --------------- | ----------- |
| 1 | Broken access control | Missing `authorization` check on object IDs | Change IDs in requests to other users' resources |
| 2 | Cryptographic failures | Data in transit over HTTP | Scan for mixed content and weak TLS |
| 3 | Injection | SQL / NoSQL / command injection | Submit `' OR 1=1 --` and observe errors |
| 4 | Insecure design | Trusting client-supplied role/price | Inspect server-side validation |
| 5 | Security misconfiguration | Debug mode, default creds, exposed metadata | Enumerate headers and error pages |
| 6 | Vulnerable components | Outdated libraries | Run dependency scanners (`npm audit`, `osv-scanner`) |
| 7 | Identification failures | No rate limiting on login | Attempt rapid failed logins |
| 8 | Integrity failures | Unsigned JWTs accepted | Forge a token with altered claims |
| 9 | Logging failures | No audit trail for sensitive ops | Trigger a payment, check logs |
| 10 | SSRF | Server fetches user-supplied URLs | Point fetcher at `http://169.254.169.254/` |

Scanner hits are **leads**, not findings. Map each to a manual proof below.

## Phase 3 — Manual Verification (the FP gate)

Automated scanners miss logic flaws **and** invent noise. For each suspicious finding:

1. Confirm the issue by hand with a minimal reproduction request.
2. Check whether it is reachable without authentication (higher risk).
3. Assess blast radius — what can an attacker actually do?
4. Ask the five `finding-triage` questions: design? real impact? mitigated?
   would a triager accept it? do I have minimal evidence?
5. Record **mitigations you already tested** (HSTS, nosniff, attachment,
   CSRF, sandbox, content-addressed storage, authz on sibling routes).
6. If it fails the gate, append one line to the **dropped — do not re-file**
   table with the reason.

```bash
# Example: check for open redirect
curl -sI "https://app.example.com/login?next=https://evil.example"
```

### Proof patterns (minimum bar)

| Class | Minimum proof |
| ----- | ------------- |
| Rate limit | N rapid failures, no 429/lockout/CAPTCHA, stable body sizes |
| CSRF | State change succeeds without token on the accepted method |
| IDOR | Second user's object readable/writable |
| XSS | Script executes (not escaped / not only in `<img>` / not sandboxed iframe) |
| Traversal | Bytes from outside the intended root actually returned |
| Secret | Literal value + named asset + public reachability |
| EOL/CVE | Exact version + vendor advisory range + vulnerable feature enabled |
| Info leak | Sensitive fields (flags, tokens, cross-user PII, internal IPs) |

## Phase 4 — Remediation Guidance

Each finding must ship with a fix:

- **Input**: validate on the server, whitelist-first.
- **Output**: context-aware encoding (HTML, JS, JSON, SQL).
- **Access**: enforce authorization server-side on every object.
- **Secrets**: move to a secret manager; rotate any exposed value now; no insecure env fallbacks.
- **Edge**: strip internal headers; upgrade EOL software to a fixed release with the advisory applied; rate-limit auth.

```javascript
// Before (unsafe)
const sql = `SELECT * FROM users WHERE email = '${email}'`;

// After (parameterized)
const rows = await db.query("SELECT * FROM users WHERE email = $1", [email]);
```

## Phase 5 — Report

Deliver findings ordered by **risk = likelihood × impact**, each with title,
severity, location, evidence, and fix. **No finding is reported without evidence.**

Ship alongside:

1. The **dropped / do-not-refile** table (candidate · reason).
2. Negative tests worth not repeating (clean areas).
3. Severity honesty notes where mitigations reduced impact.

> Prefer three defensible findings over fifteen argumentative ones.

---

*Metadata lives in `/index.json`. Raw file: `skills/appsec/appsec.md`.*
