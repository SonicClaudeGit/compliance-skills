---
name: iso27001-soa-builder
description: Use when a founder, engineer, or compliance lead needs an ISO/IEC 27001:2022 Statement of Applicability (SoA) for a real codebase/org before enterprise procurement, a security questionnaire, or a certification readiness push — and has no auditor or ISMS consultant yet.
---

# ISO 27001 SoA Builder

## Overview

A Statement of Applicability is the single document enterprise procurement teams ask for first. It lists all 93 Annex A controls from ISO/IEC 27001:2022, marks each Applicable/Not Applicable, and states how it's implemented. Building one by hand from the standard's text is slow and easy to get wrong — mainly by overclaiming ("certified" when it's a self-assessment) or underspecifying evidence.

This skill produces a self-assessment SoA grounded in evidence actually found in the target repo/org, not boilerplate. It is explicitly **not** a certification and must never be presented as one — that requires an accredited external auditor.

## When to Use

- A prospect's security questionnaire asks "do you have an SoA / ISO 27001 controls mapping?"
- You're preparing for a real certification audit and want a draft to hand the auditor
- You want a credible, evidence-backed answer to "what's your security posture?" without months of consultant time

**Not for:** replacing an actual certification audit, or any claim stronger than "self-assessed."

## Process

1. **Scope the boundary first.** Name the system(s), hosting environment, and data covered. An SoA without a stated scope is not usable — this is the #1 reviewer complaint.
2. **Gather evidence per control domain**, not per individual control — Annex A groups into: Organizational (A.5, 37 controls), People (A.6, 8), Physical (A.7, 14), Technological (A.8, 34). Walk domain by domain; most repos cluster evidence (e.g. all access-control controls point at the same IAM config).
3. **For each of the 93 controls, record four fields:**
   - Applicable? (yes/no + one-line reason if no — e.g. "No physical datacenter; cloud-hosted" for A.7.x controls)
   - Implementation status (Implemented / Partially Implemented / Not Implemented / Planned)
   - Evidence (specific: a file path, a config, a named process — never "we take security seriously")
   - Owner (who is accountable if this is challenged)
4. **Flag every control with no evidence as "Not Implemented," not "Partially."** The temptation to round up is the most common way these documents fail scrutiny later.
5. **State the self-assessment caveat prominently** — top of document, not a footnote: "This Statement of Applicability is a self-assessment. It has not been reviewed or certified by an accredited ISO 27001 certification body."
6. **Version and date it.** An SoA is a snapshot; security posture drifts. Re-run this when the system changes materially (new hosting provider, new data type, new third-party processor).

## Quick Reference — Annex A domains

| Domain | Controls | Typical evidence sources |
|---|---|---|
| A.5 Organizational | 37 | policies, risk register, supplier contracts, incident log, access review records |
| A.6 People | 8 | onboarding/offboarding checklist, background-check policy, disciplinary process, remote-working policy |
| A.7 Physical | 14 | datacenter/cloud provider's own certifications, equipment disposal records — often mostly N/A for pure-cloud SaaS |
| A.8 Technological | 34 | source code (auth, logging, encryption config), CI/CD pipeline, vulnerability scan results, backup configuration |

## Common Mistakes

- **Claiming "ISO 27001 compliant" or "certified"** from a self-assessment — always say "self-assessed SoA," never "certified," until an accredited body has actually certified you.
- **Marking a control N/A to avoid work** rather than because it genuinely doesn't apply — e.g. marking physical security N/A for a company that also has an office, not just cloud infra.
- **No named owner per control** — a reviewer's next question is always "who do I ask about this," and "the team" is not an answer.
- **Treating this as a one-time document** — an SoA with no version/date, used two years later unchanged, is a liability, not an asset.

## Real-World Note

Built independently twice for two different companies' real procurement needs (a pharma/biotech compliance SaaS and a GRC platform) before being extracted into this reusable form — both times the hardest part wasn't the controls, it was resisting the pressure to round "we have a plan for this" up to "Implemented."
