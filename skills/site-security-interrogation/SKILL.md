---
name: site-security-interrogation
description: Use when you need a quick, external, no-login security sanity check of a live domain — before launch, after a DNS/hosting change, or periodically for a production site — covering TLS, security headers, DNS mail-auth records, and accidentally-exposed admin/scanner endpoints.
---

# Site Security Interrogation

## Overview

Most security issues on a small/solo-founder production site aren't exotic — they're a missing header, a misconfigured DMARC record, or a debug/admin route that got deployed and never removed. This skill is a repeatable, external-only (no credentials needed) sweep that catches the common, embarrassing stuff before a prospect, investor, or attacker finds it first.

## When to Use

- Before a public launch or any time a domain/DNS/hosting provider changes
- Periodically on any live production site (quarterly is reasonable for a solo operation)
- Before sending a domain to a prospect/investor for due diligence
- After any incident, as a basic external-verification pass

**Not for:** authenticated/internal security review (code audit, dependency scanning) — this is purely what an outside, unauthenticated visitor can observe.

## Checklist

### 1. TLS
- Certificate valid, not expiring soon, correct domain(s) covered
- No mixed-content warnings (HTTP resources loaded on an HTTPS page)
- Oldest protocol accepted is TLS 1.2+ (TLS 1.0/1.1 should be disabled)

### 2. Security headers
Check response headers on the main page and at least one API route:

| Header | What to look for |
|---|---|
| `Strict-Transport-Security` | Present, reasonable max-age (e.g. 1 year) |
| `X-Frame-Options` / `frame-ancestors` CSP directive | `DENY` or a tight allow-list — prevents clickjacking |
| `Content-Security-Policy` | Present; flag if it's report-only in production and has been for a long time with no plan to enforce |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | Set, not leaking full URLs cross-origin |

### 3. DNS mail authentication
- SPF record exists and the mechanism isn't dangerously permissive (`+all`)
- DKIM configured for the sending domain(s) actually used
- DMARC record exists with at least a `p=quarantine` policy — `p=none` alone provides visibility but no protection
- Mail-related subdomains (if any) don't have stale records pointing at decommissioned services

### 4. Exposed surface
- No admin panel, database UI, or internal tool reachable without auth at a guessable path
- No verbose error pages leaking stack traces, internal paths, or framework version numbers
- `robots.txt` doesn't itself leak the existence of sensitive paths by trying to hide them
- Check for any cloud-provider default pages/scanners left reachable (e.g. a storage bucket listing, a default dashboard)

### 5. Third-party/ownership sanity
- Domain registrar account is under the account that should own it (not a personal account for a business domain, or vice versa) — a common drift issue worth checking periodically, not just at setup
- Any exposed API keys in client-side JS (view source / network tab) that should be server-side only

## Process

1. Run the TLS and header checks against the production URL directly (`curl -I`, browser devtools, or any public SSL-checking tool).
2. Pull DNS records for the domain and its mail-related subdomains; verify SPF/DKIM/DMARC as above.
3. Spot-check a handful of likely-guessable paths (`/admin`, `/.env`, `/api/debug`, common framework default routes) for unauthenticated exposure — stop and escalate immediately if anything responds with real data.
4. Record findings with the date — this is a point-in-time check; DNS and header configs drift with hosting-provider changes.
5. Fix headers/DNS issues directly (usually a config change); treat any exposed endpoint or leaked key as an incident, not a backlog item.

## Common Mistakes

- **Treating a clean result as permanent** — a hosting migration, CDN change, or new subdomain can silently reintroduce an issue that was fixed before.
- **CSP stuck in report-only indefinitely** — report-only is a staging step, not a destination; if it's been months, that's a flag, not a pass.
- **`p=none` DMARC treated as "done"** — it's visibility only; without `quarantine`/`reject` it does nothing to stop spoofing.
- **Only checking the main domain, not mail/marketing subdomains** that share DNS but are configured separately.

## Real-World Note

This sequence has repeatedly caught the same two things across unrelated production sites: a CSP left in report-only mode long after launch, and a DMARC record that was never upgraded past `p=none`. Both are a five-minute DNS/config fix once found — the value here is in the habit of checking, not the fix itself.
