---
name: compliance-claims-guard
description: Use when writing or reviewing marketing copy, a homepage, a sales deck, or docs for a product that touches regulated data or compliance frameworks (GDPR, HIPAA, ISO 27001, SOC 2, GxP, Part 11), before it ships — to catch claims the product can't actually back up.
---

# Compliance Claims Guard

## Overview

Regulated buyers (pharma, biotech, healthcare, finance) read marketing copy adversarially — an overclaim doesn't just risk a bad review, it can be a genuine legal/liability problem and a trust-destroying moment in due diligence. The gap between what a product *does* and what its copy *says* widens fastest exactly when a team is excited to ship. This skill is a systematic pass that cross-checks every compliance-flavored claim in a piece of copy against actual evidence in the codebase/docs, before publishing.

## When to Use

- Before pushing any homepage, pricing page, or sales deck copy that mentions a regulation, framework, or certification by name
- Reviewing a competitor-comparison page (these are the highest-risk copy of all — specific claims about a named third party)
- Any time the words "compliant," "certified," "validated," "GDPR," "HIPAA," "SOC 2," "ISO," or a framework acronym appear in draft copy

**Not for:** general proofreading or brand voice — this is specifically about load-bearing factual/legal claims.

## The Core Check

For every sentence that makes a compliance-adjacent claim, answer three questions:

1. **What exactly is being claimed?** Rewrite it in the strictest possible reading. "GDPR compliant" reads as "a regulator or auditor would sign off on this," not "we thought about GDPR."
2. **What's the actual evidence?** Find the specific artifact: a completed self-assessment, an actual third-party audit report, a signed DPA, a real test result. "We built it carefully" is not evidence.
3. **Does the evidence support the strict reading, or a weaker one?** If weaker, downgrade the copy to match the evidence — don't find more evidence to match the copy.

## Quick Reference — claim downgrades

| Overclaim | What it implies | Safe downgrade (if evidence is self-assessment only) |
|---|---|---|
| "ISO 27001 certified" | Accredited external audit passed | "ISO 27001 self-assessed" / "aligned to ISO 27001 Annex A controls" |
| "GDPR compliant" | Full regulatory sign-off | "Built with GDPR principles" / name the specific mechanisms (DPA available, EU hosting, data deletion on request) |
| "Validated" (GxP/pharma context) | Formal validation protocol executed and signed off | "AI-assisted" / name what was actually checked and by whom |
| "Bank-grade encryption" | Meaningless but implies a specific standard | Name the actual standard (e.g. "AES-256 at rest, TLS 1.3 in transit") |
| "[Competitor] doesn't support X" | A factual claim about a third party you must be able to defend | Verify directly against the competitor's current site/docs before publishing — not from memory or an old screenshot |

## Process

1. Extract every compliance-flavored sentence from the draft into a list.
2. For each, apply the Core Check above.
3. For competitor claims specifically, verify against the competitor's *current* live site/docs, not a cached memory of how they looked before — competitors update their own compliance posture too.
4. Where evidence is missing entirely, either remove the claim or flag it to the product owner as a gap to close before publishing — don't silently soften it without telling anyone a gap exists.
5. Keep a short log of what was checked and against what evidence, dated — so the next review doesn't start from zero.

## Common Mistakes

- **Treating "compliant" and "aligned with"/"self-assessed" as interchangeable** — they are not, legally or reputationally.
- **Verifying once, then never re-checking** — compliance posture and competitor claims both drift; a claims pass done at launch is stale a quarter later.
- **Softening the claim but not telling the product owner there's a real gap** — the point of this skill is surfacing gaps, not just making copy defensible.
- **Skipping internal docs/decks** — overclaims in a sales deck shown to one prospect are just as real a liability as ones on a public page.

## Real-World Note

This pattern came out of repeatedly catching the same failure mode across two different regulated-industry products: copy that said "certified" when the actual artifact in the repo was a self-assessment, and a competitor-comparison claim that had quietly gone stale after the competitor shipped a fix. Both were caught by someone deliberately asking "what's the evidence for this exact sentence," not by a general proofread.
