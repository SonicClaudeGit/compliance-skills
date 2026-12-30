<p align="center">
  <img src="assets/banner.png" alt="KhanDo — Compliance Skills for Claude Code" width="100%">
</p>

# Compliance Skills for Claude Code

[![GitHub Repo stars](https://img.shields.io/github/stars/SonicClaudeGit/compliance-skills?style=social)](https://github.com/SonicClaudeGit/compliance-skills/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Six free [Claude Code Skills](https://docs.claude.com/en/docs/claude-code/skills) distilled from real, shipped work across GRC/compliance products in pharma, biotech, and GDPR-regulated SaaS (audit-readiness scoring, ISO 27001 self-assessments, GRC platform builds, and production security hardening).

If one of these saves you time, a ⭐ on the repo (top-right of this page) helps other people find it — that's the only "payment" this asks for.

Each skill is a standalone, reusable technique — not a product pitch. Drop any one of them into `.claude/skills/` in your own project and Claude Code will pick it up automatically when the matching situation comes up.

## The skills

| Skill | Use it when |
|---|---|
| [`iso27001-soa-builder`](skills/iso27001-soa-builder/SKILL.md) | You need a Statement of Applicability (93 ISO 27001 Annex A controls) for enterprise procurement or certification prep, and don't have an auditor yet. |
| [`compliance-claims-guard`](skills/compliance-claims-guard/SKILL.md) | You're writing or reviewing marketing/sales copy for a product that touches GDPR, HIPAA, ISO, SOC 2, or GxP — before it ships. |
| [`audit-trail-hardening`](skills/audit-trail-hardening/SKILL.md) | You're building an audit log on Postgres/Supabase that needs to be genuinely tamper-evident, with RLS tested against a real database. |
| [`regulatory-gap-analysis-methodology`](skills/regulatory-gap-analysis-methodology/SKILL.md) | You're building a tool that scores documents against a regulatory framework and need the output to be reproducible and defensible, not just an LLM's impression. |
| [`site-security-interrogation`](skills/site-security-interrogation/SKILL.md) | You want a quick, external, no-login security sanity check of a live domain before launch or periodically in production. |
| [`website-launch-compliance-baseline`](skills/website-launch-compliance-baseline/SKILL.md) | You're standing up a new website/web app and need the legal basics in place — privacy policy, cookie consent, terms, lawful-basis mapping, email deliverability separation. |

## How to install one

Copy the skill's folder into your project's `.claude/skills/` directory:

```bash
mkdir -p .claude/skills
cp -r skills/iso27001-soa-builder .claude/skills/
```

Claude Code discovers it automatically — no restart or config needed. The skill's `description` field is what Claude matches against your request, so it activates when you ask something like "build us an SoA for this procurement questionnaire," not only on an exact skill name.

## Why these six

Building compliance tooling for regulated industries (pharma/biotech GxP audit-readiness, a GRC assurance platform, supplier security questionnaires) surfaces the same handful of hard-won lessons over and over: the gap between "self-assessed" and "certified" is where companies get into real trouble, audit logs that aren't enforced at the database layer aren't really audit logs, and "let the AI just judge it" compliance tools don't survive scrutiny. These skills are that experience, generalized and stripped of anything proprietary to any one product.

## License

MIT — use these however you like, no attribution required (though a link back is always appreciated).

## Contributing

These are offered as-is, extracted from real production use. If you find a gap or a sharper version of the pattern, PRs are welcome.
