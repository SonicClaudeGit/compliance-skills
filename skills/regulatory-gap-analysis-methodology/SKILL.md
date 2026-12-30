---
name: regulatory-gap-analysis-methodology
description: Use when building a tool or one-off analysis that must score a document (a QMS record, a policy, a submission) against a named regulatory framework (GxP, ISO, GDPR, Part 11, a custom internal standard) and the output needs to be defensible, not just an LLM's impression.
---

# Regulatory Gap Analysis Methodology

## Overview

The naive approach to "check this document against framework X" is one long prompt asking an LLM to just judge compliance. That's fast to build and fails under scrutiny — the verdict is unreproducible, the reasoning is opaque, and a reviewer can't tell which parts came from the actual framework text versus the model's general sense of "sounds compliant." This skill is the pattern that survives scrutiny: **separate fact extraction from judgment.**

This is a methodology, not a rubric library — it doesn't ship pre-built mappings for any specific framework. Building those (sourcing the actual regulatory text, deciding what evidence satisfies each clause) is real domain work; this skill is how to structure the tool once you've done that work.

## When to Use

- Building any "upload a document, get a compliance score" feature
- A gap analysis needs to be re-run on a new document version and produce a *comparable* result, not a fresh impression each time
- You need to be able to answer "why did this score a 7/10" with a specific clause citation, not a paragraph of LLM prose

## Core Pattern: Extract, Then Judge

**Stage 1 — AI extracts raw facts.** The model's only job is observation: does the document contain a data-retention clause? What does it say, verbatim? Does a named control (e.g. "access review") appear, and where? No scoring, no verdict — just structured, citable extraction.

**Stage 2 — Deterministic code applies policy.** Pure, non-AI logic maps the extracted facts onto the framework's actual clauses/controls and computes the result: which clauses are satisfied, partially satisfied, or missing; the aggregate score; the gate verdict (pass/fail/needs-review). This stage is the same every time given the same extracted facts — fully reproducible and auditable.

```
Document → [AI: extract facts, cite source text] → structured facts (JSON)
                                                          ↓
                                   [pure code: apply framework rubric] → score + gap list + citations
```

Why this split matters: when Stage 2 is pure code, you can unit-test the scoring logic independently of the AI, re-run it instantly on corrected facts, and show a reviewer the exact rule that produced each line of the gap report. When scoring is buried inside the same AI call as extraction, none of that is possible — you get a different-sounding justification on every re-run even when nothing changed.

## Process to Build a New Framework Rubric

1. **Source the actual regulatory/standard text** — not a summary of it, not a blog post about it. If you can't point to the specific clause, you don't have a rubric, you have a guess.
2. **Decompose into atomic, checkable items** — each item should be answerable as satisfied/partial/missing from evidence, not a vague theme like "has good security practices."
3. **Define what evidence satisfies each item**, concretely enough that two different reviewers would reach the same verdict given the same document.
4. **Write the Stage-1 extraction prompt** to pull only the facts those items need, with instructions to cite the source location for each fact.
5. **Write Stage-2 as plain code** — a lookup/aggregation function over the extracted facts, not a second AI call.
6. **Validate against a real document with a known-correct answer** before trusting it on anything else — ideally one an independent human reviewer has also assessed, so you can compare.

## Common Mistakes

- **Single-prompt "just judge it" tools** — fast to prototype, impossible to defend or reproduce.
- **Letting the AI stage also compute the score** — reintroduces the exact non-reproducibility this pattern exists to avoid.
- **Rubric items that are themes, not checks** — "handles data properly" isn't gradable; "specifies a data retention period in days/months" is.
- **No source citation on extracted facts** — a gap report a reviewer can't trace back to the actual document text won't survive a real audit conversation.
- **Treating one validated framework as proof the methodology generalizes** — validate each new framework's rubric against its own real document before trusting it.

## Real-World Note

This split was validated against a real customer's real document: an independent manual read by a human reviewer matched the tool's own findings almost word-for-word — concrete evidence that the extract/judge separation produces a defensible result, not just a plausible-sounding one.
