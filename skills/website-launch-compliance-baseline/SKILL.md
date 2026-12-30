---
name: website-launch-compliance-baseline
description: Use when standing up a new website or web app before it goes live — to put the legal/compliance basics in place (privacy policy, cookie consent, terms, lawful-basis mapping, email deliverability separation) rather than leaving them for later or copy-pasting a generic template.
---

# Website Launch Compliance Baseline

## Overview

Every site that collects any data — an email signup, analytics, a contact form — needs the same small set of legal basics before launch, and they're almost always either skipped under deadline pressure or copy-pasted from a template that doesn't match what the site actually does. A privacy policy that lists a "data collected" list the site doesn't actually match is worse than having none — it's a documented misrepresentation. This skill is the baseline pass to run once, early, per site, scoped to what's actually true of that site.

## When to Use

- Standing up any new website/web app that will go live, before launch
- Adding a new data-collecting feature (signup form, analytics, newsletter, payments) to an existing site
- Periodically re-running after the site's actual data flows change — the policy must track reality, not the launch-day snapshot

## Process

1. **Determine jurisdiction scope first.** UK GDPR, EU GDPR, and US state laws (CCPA etc.) have different requirements — don't assume one covers the other. If the site has any EU/UK visitors and processes personal data, UK/EU GDPR applies regardless of where the business is based.
2. **Map what the site actually does** before writing anything: what personal data is collected (forms, analytics, cookies), why (the lawful basis — consent, contract, legitimate interest), where it's stored, and which third parties/subprocessors touch it (hosting, analytics, email provider, payment processor). This is a mini RoPA (Record of Processing Activities) — a few lines per data flow, not a formal document.
3. **Write the privacy policy from that map, not from a template.** It must disclose: what's collected, the lawful basis for each category, retention period, named third parties/subprocessors, how users exercise access/correction/erasure rights, and a real contact method — not a template's stand-in list.
4. **Build the cookie consent banner to match the actual cookie inventory**, categorized:
   - Strictly necessary (session, security) — no consent required, but still disclosed
   - Analytics — consent required before the cookie is set, not just before it's "used"
   - Marketing/advertising — consent required before set, and must be as easy to reject as to accept
5. **Write terms of service/use** covering at minimum: what the service is, acceptable use, liability limitation, and governing law/jurisdiction.
6. **Separate transactional from marketing email infrastructure** — different sending domains/subdomains, since transactional deliverability (password resets, receipts) must never be put at risk by marketing-email reputation issues. Verify SPF/DKIM/DMARC are correctly set for whichever sending domain is actually used (cross-check with `site-security-interrogation` for the DNS verification steps).
7. **Add a lightweight access/erasure request process** — even a simple "email this address, we respond within 30 days" is far better than nothing, and is itself a GDPR requirement, not just good practice.
8. **Before publishing, run the copy through `compliance-claims-guard`** — don't let "GDPR compliant" or "we take privacy seriously" ship as an unsupported claim.

## Quick Reference — baseline checklist

| Item | Minimum bar |
|---|---|
| Privacy policy | Matches actual data flows; names third parties; states lawful basis; real contact |
| Cookie consent | Non-essential cookies blocked until consent given, not just disclosed |
| Terms of service | Covers service description, acceptable use, liability, governing law |
| Lawful basis mapping | Each data collection point has a stated basis (consent/contract/legitimate interest) |
| Subprocessor list | Every third party touching personal data is named, not just "our partners" |
| Access/erasure process | A real, working channel — not a dead-end email address |
| Transactional vs marketing email | Separate sending domains/subdomains; SPF/DKIM/DMARC verified |
| Retention | A stated period per data category, not indefinite-by-default |

For a deeper pass on an existing product (not just a new-site baseline), the fuller 10-hub operational-privacy framework — Governance, Transparency & Lawful Use, Individual Rights, Data Lifecycle, Security & Privacy by Design, Vendors & Sharing, Incidents & Response, Training & Culture, AI & Emerging Tech, Assurance & Improvement — is the next level up from this baseline.

## Common Mistakes

- **Copy-pasting a generic privacy-policy template** without editing the data-collected list to match what the site actually does.
- **Cookie banners that set analytics/marketing cookies on page load**, with the "consent" banner just a disclosure after the fact — this doesn't satisfy consent-before-set requirements.
- **No real subprocessor list** — naming "our trusted partners" instead of the actual named vendors (hosting provider, analytics tool, email service).
- **One sending domain for both transactional and marketing email** — a marketing-email spam complaint or blocklist hit then breaks password-reset/receipt delivery too.
- **Treating this as a one-time launch task** — a new integration (a new analytics tool, a new payment processor) changes the data map and should trigger a re-check, not just a code review.

## Real-World Note

The template-mismatch failure and the "one sending domain for everything" mistake have both shown up repeatedly across small/solo-founder sites — usually because the policy got written once at launch and never revisited as the site actually grew features, while the underlying data flows kept changing underneath it.
