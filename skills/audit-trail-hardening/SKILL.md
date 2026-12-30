---
name: audit-trail-hardening
description: Use when designing or reviewing an audit log / activity history table in a Postgres or Supabase app that will be relied on as evidence — for compliance, dispute resolution, or security incident review — before it ships, especially when row-level security (RLS) is involved.
---

# Audit Trail Hardening

## Overview

An audit log that the logged-in user (or an attacker with their session) can edit or delete is not an audit log — it's a to-do list. Regulated products (and any product making a "full audit trail" claim) need the log itself to be tamper-evident: append-only, with explicit rules preventing even legitimate users from erasing their own history. This skill is a checklist + pattern for building that, and a reminder about the specific way RLS policies lie to you in tests.

## When to Use

- Building or reviewing any table that records "who did what, when" for compliance, dispute, or incident-response purposes
- A product claims "full audit trail" or "immutable history" in its marketing/sales copy — verify the claim is actually true at the schema level
- Writing RLS policies on a Postgres/Supabase table that protects sensitive write/delete access

## Core Pattern

**Append-only by construction, not by convention.** Don't rely on "the app never calls UPDATE/DELETE on this table" — enforce it at the database layer:

```sql
-- No UPDATE or DELETE grants on the audit table at all, for any role
-- except a tightly scoped admin/ops path used only for genuine
-- legal/GDPR deletion requests (and that path is itself logged elsewhere).
revoke update, delete on audit_log from authenticated;
grant insert, select on audit_log to authenticated;

-- RLS: a user can insert rows attributed to themselves,
-- and can only ever delete/alter their OWN top-level account —
-- never their own audit trail entries, and never another user's account.
create policy "users insert own audit rows"
  on audit_log for insert
  with check (auth.uid() = actor_id);

create policy "no one deletes audit rows via the API"
  on audit_log for delete
  using (false);
```

The second policy — `using (false)` — is the key line. It's tempting to skip it because "nothing in the app calls delete on this table anyway." That's exactly the gap an attacker (or a future engineer adding a feature) will find.

## Self-Protection Rule

If the audit log tracks account-level actions, add an explicit guard: a user (including an admin) can never delete their *own* account's audit history, and in multi-admin systems, no single admin should be able to unilaterally wipe another user's trail. Hard-code this as a policy condition, not a code-review convention — conventions get bypassed under deadline pressure; database constraints don't.

## The RLS Testing Trap

**RLS policies must be verified against a real database connection, not a mocked Supabase client.** A mocked client that always returns success will make a broken or missing RLS policy look like a passing test. The failure mode this catches in practice: a race condition where two concurrent requests both passed a mocked permission check, but a real-DB integration test exposed that the actual policy allowed a window for unauthorized writes.

**Rule:** any test asserting "user X cannot write/delete row Y" must run against a real (local or test-branch) Postgres instance with RLS actually enabled, not a stub.

## Quick Reference

| Risk | Mitigation |
|---|---|
| App-layer convention is the only thing stopping edits/deletes | Revoke UPDATE/DELETE at the DB role level; RLS `using (false)` on delete |
| A user deletes their own incriminating history | Explicit policy clause blocking self-deletion of audit rows, independent of general delete rules |
| Mocked-client tests pass, real RLS policy is broken | Integration tests against a real DB/branch, never a mocked client, for anything security-load-bearing |
| "Full audit trail" claimed in marketing but not enforced in schema | Cross-check with `compliance-claims-guard` before publishing that claim |

## Common Mistakes

- Granting broad UPDATE/DELETE to the authenticated role "for now" and meaning to lock it down later — lock it down from the first migration.
- Writing RLS policies and only testing them through the app's own ORM/client, which may silently use a service-role key that bypasses RLS entirely.
- Forgetting that a genuine GDPR erasure request is a real, legitimate case — the hardening pattern needs one narrow, logged, admin-only path for that, not a total ban on ever removing data.

## Real-World Note

The RLS-vs-mocked-tests gap here isn't theoretical: a real race-condition bug in a two-sided-marketplace RLS policy was caught specifically because a test was run against a live local database instead of a mock — the mocked version of the same test suite had been green the whole time.
