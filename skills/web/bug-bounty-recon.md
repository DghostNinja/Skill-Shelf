---
name: Bug Bounty Recon Playbook
slug: bug-bounty-recon
description: Automated recon workflow for bug bounty targets — subdomain discovery, live probing, historic URL harvesting, and FP-safe host validation.
category: Security
version: 1.1.0
date: 2026-11-26
tags: [recon, bug-bounty, subdomains, osint, enumeration, validation]
related: [web-pentesting, api-security-testing, web-exploitation-reference, finding-triage]
---
# Bug Bounty Recon Playbook

A repeatable, tool-based recon workflow for expanding a bug bounty target's attack surface.
Run this before deeper testing. **Authorized targets only.**

Recon output is only as good as its **false-positive filter** — a host list
full of wildcard-DNS or SPA catch-alls wastes the entire test and produces
shitty findings later.

---

## 1. The Pipeline

```
1. SUBDOMAIN ENUMERATION  -> subs.txt
2. LIVE PROBING            -> live-sub.txt (titles, status codes, tech)
3. HOST VALIDATION         -> verified.txt (drop wildcards / parks / SPA shells)
4. HISTORIC URL HARVESTING -> way.txt (Wayback + GAU)
5. HISTORIC LIVE PROBING   -> live-history.txt
6. PARAMETER DISCOVERY     -> params.txt (ParamSpider)
7. THIRD-PARTY EXTRACTION  -> from harvested URLs/JS
8. SECRET/CONFIG SWEEP     -> confirmed-hits only (see §6)
```

---

## 2. Automated Script

Reference workflow (tools: `subfinder`, `httpx`, `waybackurls`, `gau`, `paramspider`):

```bash
read -p "Enter the target domain (e.g., example.com): " domain

# Validate: only domain or URL starting with http(s)
if ! [[ "$domain" =~ ^(https?://)?[a-zA-Z0-9.-]+\.[a-z]{2,}$ ]]; then
    echo "[!] Invalid domain format."
    exit 1
fi

# Strip protocol, keep bare domain
clean_domain=$(echo "$domain" | sed -E 's~https?://~~' | cut -d/ -f1)

mkdir -p recon && cd recon || exit

echo "[*] Running Subfinder..."
subfinder -d "$clean_domain" -silent | sort -u > subs.txt

echo "$clean_domain" >> subs.txt
sort -u subs.txt -o subs.txt
echo "[+] Total domains to probe: $(wc -l < subs.txt)"

echo "[*] Probing with httpx..."
cat subs.txt | httpx -silent -title -status-code -tech-detect > live-sub.txt

echo "[*] Validating hosts (drop wildcard / identical shells)..."
# Keep only hosts whose title+status+tech fingerprint is not a shared catch-all
awk '{print $0}' live-sub.txt | sort -u > live-raw.txt
# Manual/semi-auto: flag hosts whose title matches parking/CDN/default SPA
grep -viE 'parked|coming soon|default domain|suspended|sedoparking' live-raw.txt \
  | grep -viE 'Just a moment|Attention Required' > verified.txt || cp live-raw.txt verified.txt

echo "[*] Running Waybackurls..."
cat subs.txt | waybackurls | sort -u > wayback.tmp

echo "[*] Running GAU..."
cat subs.txt | gau | sort -u > gau.tmp

cat wayback.tmp gau.tmp | sort -u > way.txt
rm wayback.tmp gau.tmp

echo "[*] Probing historic URLs with httpx..."
cat way.txt | httpx -silent -title -status-code -tech-detect > live-history.txt

echo "[*] Running ParamSpider..."
paramspider -d "$clean_domain" > params.txt
```

If your `httpx` build rejects a flag (`-silent` vs `-S`), check
`httpx -h` — do not assume the flag set; a failed probe batch silently
zeros your recon.

---

## 3. What Each Stage Buys You

- **Subfinder** — enumerates subdomains from passive sources (certificate transparency,
  DNS, search engines).
- **httpx (`-title -status-code -tech-detect`)** — filters to live hosts and fingerprints
  tech, so you never test dead domains.
- **Host validation** — drops wildcard DNS (every label resolves), parking pages,
  and identical SPA shells that would make path probes lie.
- **waybackurls + gau** — harvest every historic URL ever crawled for the scope. This is
  where old endpoints, leaked params, and forgotten functionality hide.
- **httpx on historic URLs** — finds which old paths still resolve live.
- **ParamSpider** — mines those URLs for parameters worth fuzzing later.

---

## 4. Post-Processing Gems

After harvesting `way.txt`, extract:

- **URLs containing parameters** — feed them to ParamSpider or fuzz them directly:

```bash
cat way.txt | grep -E "\?.*=" | sort -u > urls-with-params.txt
```

- **Interesting file types** — `php`, `asp`, `aspx`, `json`, `js`, `xml`, `zip`, `.bak`:

```bash
cat way.txt | grep -E "\.(php|asp|aspx|jsp|json|js|xml|zip|bak|sql|env)$" | sort -u
```

- **JS files** — mine them for endpoints, API keys, and third-party domains:

```bash
cat way.txt | grep -E "\.js(\?|$)" | sort -u > js-files.txt
```

- **Third-party / internal domains** — pull domains mentioned in harvested content:

```bash
cat way.txt | grep -oE "https?://[a-zA-Z0-9.-]+" | sort -u
```

- **Admin/panel hints** — look for `admin`, `portal`, `api`, `staging`, `dev`, `internal`
  subdomains and paths; these are prime targets.

---

## 5. Prioritize Before You Exploit

- Sort live hosts by tech and by what's *least expected* (old stacks, staging boxes,
  internal-looking hosts) — they usually have the weakest controls.
- Keep every output file; later skills (`web-exploitation-reference`,
  `api-security-testing`) consume `live-sub.txt`, `way.txt`, and `params.txt` directly.
- Document scope boundaries before touching anything in-scope.
- Prefer hosts you **fingerprinted as a real app** over DNS-only names.

---

## 6. Secret & Config Sweep (no false positives)

Mine bundles, HTML, historic JS, git, CI, and public buckets — then **triage
before reporting** (see `finding-triage` §5).

**File only when all hold:**
1. Literal value (or env **default** that is insecure in production).
2. Named asset it protects (session signing, DB, API, SMTP, cloud).
3. Reachable by your threat model (public repo, unauth API, world-readable dump).
4. Not an upstream sample / docs placeholder / pure `process.env` reference.

**Drop immediately:**
- Vendor defaults you never set (sample secrets in third-party configs).
- `${{ secrets.* }}`, `System.get_env` / `process.env` without a bad fallback.
- Credential-less URLs; localhost-only dev passwords with prod reading env only.
- `.env.example` that only contains non-secret placeholders.

**GitLab/GitHub/API notes:**
- Confirm project **visibility** (Public vs Internal) via the web UI *and* API —
  `visibility: null` in a payload is not a verdict.
- Unauth `repository/files/.../raw` 200 on a secret or `pg_dump` **is** the proof.
- Open signup on an internal forge: check captcha, invite token, approval —
  file only if those are missing and that violates expected policy; note if
  repos are already public (impact may be future-facing).

**DB dumps:** file when world-readable even if current PII is empty; record
tables, row counts, and whether emails/passwords appear in the dump.

---

## 7. Hand-off to testing

Every verified host and confirmed secret becomes a **scoped lead** for
`web-pentesting` / `api-security-testing` — not a finding by itself.
Recon ends at: *here is what exists and what is real.* Exploitation and the
FP gate live in the testing skills.

---

*Raw file: `skills/web/bug-bounty-recon.md`.*
