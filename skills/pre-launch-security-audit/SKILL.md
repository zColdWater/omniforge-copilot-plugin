---
name: pre-launch-security-audit
description: Audits web applications and domains before production launch for client-side bundle secret leaks, HTTP security headers (CSP, HSTS, COOP, Permissions-Policy, security.txt), SPF/DKIM/DMARC email DNS, and llms.txt crawler readiness. Use when preparing a release, reviewing deployment configs, or checking domain readiness.
---

# Pre-Launch Security, DNS & Crawler Readiness Audit

Run this structured four-pillar verification before deploying a web application, API, or new domain to production.

## When to Use

- Before merging a production release or launching a new web domain
- When reviewing `next.config.*`, `vite.config.*`, `vercel.json`, `netlify.toml`, `wrangler.toml`, or `middleware.*`
- When diagnosing missing CSP/HSTS headers, leaked `NEXT_PUBLIC_*`/`VITE_*` credentials, email spoofing/deliverability warnings, or `llms.txt` / `robots.txt` gaps

## Workflow

1. **Inspect Local Build & Environment Surfaces**
   - Confirm `.env*`, private keys, and database dumps are ignored in `.gitignore` and absent from tracked files.
   - Check `NEXT_PUBLIC_*`, `VITE_*`, `PUBLIC_*`, `NUXT_PUBLIC_*`, and `REACT_APP_*` variables so server-only secrets (service-role keys, payment secret keys, database URLs) never enter browser bundles.
   - Verify production browser sourcemaps (`productionBrowserSourceMaps`, `build.sourcemap`) are disabled or uploaded privately rather than served publicly as `.js.map`.
   - For Supabase / Firebase backends called from browser code, verify Row-Level Security (RLS) policies are enabled on every exposed table.

2. **Verify HTTP Security Headers & RFC 9116 Disclosure**
   - `Content-Security-Policy`: Prefer cryptographic nonces or hashes over `'unsafe-inline'` and `'unsafe-eval'` in `script-src`; set `object-src 'none'`, `base-uri 'self'`, and `frame-ancestors`.
   - `Strict-Transport-Security`: `max-age=63072000; includeSubDomains; preload`.
   - `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Cross-Origin-Opener-Policy: same-origin`, and explicit `Permissions-Policy`.
   - `/.well-known/security.txt`: Include valid `Contact:` and a future ISO-8601 `Expires:` timestamp per RFC 9116.

3. **Run Live Domain MCP Checks (When a Target Domain Exists)**
   - Call `run_full_launch_audit` (or individual `audit_website_security`, `audit_email_deliverability`, `audit_ai_search_readiness`, `check_brand_launch_readiness` tools from the bundled `omniforge-launch-audit` MCP server) with the target domain.
   - Confirm SPF stays within `<= 10` DNS lookups (`~all` or `-all`), DKIM selectors resolve, and DMARC sets `p=quarantine` or `p=reject` with `rua=mailto:...`.
   - Confirm `/robots.txt`, `/llms.txt`, and JSON-LD structured data match the intended search and AI crawler policy.

4. **Produce Actionable Remediation**
   - Redact any secret values in findings (`REDACTED`).
   - Group issues by severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`) with exact `file:line` or live header/DNS evidence.
   - Provide minimal, framework-native config fixes (`middleware.ts`, `vercel.json`, DNS TXT records, `security.txt`) and exact re-verification commands.
