---
name: Finding Triage & False-Positive Gate
slug: finding-triage
description: Mandatory gate for every bug-bounty and security skill — verify impact, set severity honestly, log what you dropped.
category: Reporting
version: 1.1.0
date: 2026-11-26
tags: [triage, false-positive, severity, evidence, reporting, validation, bug-bounty]
related: [vulnerability-report-writer, web-pentesting, appsec, bug-bounty-recon, mobile-hacking, secure-code-review, sast-ci-scanning]
---
# Finding Triage & False-Positive Gate

A hard gate between "I saw something odd" and "this is a finding."
Built from real engagements where the expensive mistake was filing
**shitty bugs** — no impact, by design, or already mitigated — not missing
a critical.

**Rule: no finding without demonstrated impact (now or a credible future path).**
**Rule: every security / bug-bounty skill runs this gate before reporting.**
**Rule: agents must verify the sink, then state impact and severity as usual.**

This is the shared standard for web, API, mobile, appsec, SAST, and recon
skills — do not invent a looser process in a child skill.

---

## 1. The Gate (run before you write the report)

For every candidate, answer all five. Any **No** → drop or park it.

| # | Question | Fail → |
|---|----------|--------|
| 1 | **Is it a bug or the product working as designed?** | By design → drop (or note as design review). |
| 2 | **What can an attacker actually do?** (concrete action, not "could be bad") | No action → drop. |
| 3 | **Is the impact real after mitigations?** (HSTS, nosniff, sandbox, auth, content-addressed storage, CSRF tokens, rate limits elsewhere) | Mitigated → drop or downgrade with the mitigation documented. |
| 4 | **Would a reasonable triager accept this without arguing?** | They'd argue "so what?" → drop. |
| 5 | **Do I have a minimal, reproducible request/response (or equivalent evidence)?** | No evidence → keep hunting; don't file. |

If you keep it, you must also write a **one-line "why it matters"** a non-tester
understands. If you can't, it's not ready.

---

## 2. By Design vs Bug (common traps)

Do **not** file these as vulnerabilities when the behavior is intentional
and controls exist around it:

| Candidate | Why it's usually not a finding |
|-----------|--------------------------------|
| Public share/download without login | Capability URL or explicit public share — the *feature*. |
| CalDAV/CardDAV Basic auth | Protocol requirement; still enforce cross-user 403. |
| Unauthenticated upload to a share link | The link is the auth; file **abuse controls** (rate limit, type, quota) instead. |
| Open SaaS signup | Product decision — only file if captcha/approval/domain controls are missing *and* that's out of policy. |
| Missing CSP with no XSS | Defense-in-depth only; no exploit path. |
| Cookie missing `Secure` when HSTS is on + HTTPS redirects | No practical MITM path; note only if HSTS is absent or weak. |
| Path traversal in a *filename* stored in content-addressed storage | No FS write / no read of other tenants' bytes → not traversal impact. |
| Active `Content-Type` on downloads | Mitigated if `Content-Disposition: attachment` + `X-Content-Type-Options: nosniff` + auth. |
| Verbose 500 with generic body | Reliability, not a leak. |
| Version banner / EOL software **without** a CVE that applies to the enabled features | Informational at best; pair EOL with a **vendor-advisory version range** and confirm the feature (e.g. HTTP/2) is on. |

**Keep a running "dropped — do not re-file" table** in the engagement notes
with the reason. That table is part of the deliverable; it stops the same FP
from coming back in review.

---

## 3. Impact honesty (severity that survives review)

- Severity = **demonstrated impact**, not theoretical worst case.
- If exploitability needs a chain (XSS + no CSP + privileged victim), say so
  and grade the chain, not the isolated step.
- "Information disclosure" needs a **sensitive** field (password/2FA flags,
  tokens, other users' PII, internal topology that enables further attack) —
  not just "an ID was visible."
- Rate-limit findings need **N sequential failures, no 429/lockout/CAPTCHA,
  comparable response sizes** — not one slow request.
- CSRF needs a **state change** (logout, delete, settings) proven without the
  token — not "the form has a token but I didn't send it once and nothing broke."
- EOL/CVE findings need: exact version string, **feature enabled** if the CVE
  is protocol-specific, and the vendor advisory range — nuclei 0 hits does
  **not** disprove a version-range match.
- Secrets in repos: confirm the value is **literal and used** (or a production
  fallback), not an upstream default, `${{ secrets.X }}`, `System.get_env`
  without a bad default, or a localhost-only dev password with no deploy path.

When mitigations exist, state them in the finding and still file only if
residual impact remains.

---

## 4. Evidence minimum (what "validated" means)

Every filed finding carries:

1. **Exact request** (method, path, headers that matter, body) and **response
   status + the field that proves the bug**.
2. **Reproduction steps** a third party can follow in under two minutes.
3. **Impact sentence** in plain language.
4. **Remediation** that fixes the root cause (server-side), not "add a header
   maybe."
5. Optional but strong: proxy/request IDs, commit SHAs, file paths, CVE IDs
   with ranges.

Negative results (clean tests) go in the same notes so the next pass doesn't
repeat them.

---

## 5. Secret & config hunting (no-FP rules)

When scanning JS, HTML, git, CI, or dumps:

**Count as a hit only if:**
- The value looks real (length/charset of a key, not `changeme` / `example`).
- It is **committed as a literal** (or env default that is insecure in prod).
- You can name the **asset it protects** (session signing, DB, API, SMTP…).
- It is reachable by the threat actor you care about (public repo, public
  bucket, unauth API).

**Drop as FP if:**
- Upstream vendor defaults (e.g. sample `secret = "a secret cat"` in a
  third-party config you didn't change).
- `${{ secrets.* }}` / `process.env` / `System.get_env` **without** a
  hardcoded fallback.
- URLs without credentials; localhost-only dev passwords that never leave
  the developer machine *and* prod reads env only.
- Template placeholders, docs examples, test fixtures with obvious fake keys.

For **database dumps / backups** in git: file if the dump is world-readable
even when current PII is empty — future re-exports inherit the same path.
State what was inside (tables, row counts, PII yes/no) so severity is honest.

---

## 6. Recon FP filters (before you trust a host list)

- **Wildcard DNS** → every label resolves; verify with subfinder/CT/HTTP, not
  `dig` alone.
- **CDN / parking / SPA catch-all** → path probes return the same shell;
  don't report "admin panel" from a 200 on a static SPA.
- **Third-party SaaS on your domain** (mail, IdP, status) → confirm ownership
  and scope before testing auth.
- Keep hosts only after **HTTP fingerprint** (title, tech, real app behavior).

---

## 7. Workflow card (all security skills)

```
observe → candidate
  → VERIFY sink / proof (agent must re-run or trace, not trust a flag)
  → gate (design? impact? mitigated? arguable? evidence?)
  → pass: write finding (title / severity / impact / evidence / fix)
  → fail: log in "dropped — do not re-file" with reason
```

Cross-link: severity language → `vulnerability-report-writer`;
recon pipeline → `bug-bounty-recon`; app review phases → `appsec`;
web/API payloads → `web-pentesting`, `api-security-testing`,
`web-exploitation-reference`; mobile → `mobile-hacking`,
`android-pentesting`, `flutter-mobile-static-analysis`; CI leads →
`sast-ci-scanning`, `secure-code-review`.

Child skills may add **class-specific proof patterns** (what counts as XSS,
traversal, pin bypass impact…) but **must not skip this gate** or weaken
impact/severity honesty.

---

*Raw file: `skills/reporting/finding-triage.md`.*
