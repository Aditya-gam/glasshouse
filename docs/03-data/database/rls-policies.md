# Database — RLS Policies

> **Depends on:** `tables/*`, `02-architecture/trust-boundaries.md` · **Consumed by:** `05-backend/modules/rls.md`, `10-testing/rls-isolation-tests.md` · **Hard invalidations:** new owned table → add a policy + an isolation test · **Version:** v1 (reconciled with v2 tables)

Defense-in-depth: **RLS *and* app-layer scope checks** (CLAUDE.md rule 4). Per request, after JWT verification:
```sql
SET LOCAL app.user_id = '<users.id>';
SET LOCAL app.org_id  = '<organizations.id>';
```

**Owned tables** — `items`, `media_assets`, `connected_accounts`, `runs`, `inferences`, `remediations`, `import_sources`, `run_metrics`: rows visible where `owner_user_id = app.user_id` (or the subject's `profile` belongs to `app.org_id`). Child rows (`inference_candidates`, `inference_evidence`, `inference_feedback`, `exif_findings`) inherit scope through their parent's policy (join-enforced).

**Special cases:**
- `data_keys` — **no app-readable policy**; reachable only via the `SECURITY DEFINER` decrypt function.
- SynthPAI / benchmark profiles (`user_id IS NULL`) — **read-only** to all authenticated app roles (shared eval data).
- `calibration`, `attributes`, `permissions` — global read (reference/engine data).
- `audit_log` — append-only; the app role cannot read or write it directly, only call `write_audit_event`.
- `inference_feedback` — the app role has no `DELETE`; rows go with their inference.
- `users` — the caller's own row only: `id` and `retention` readable, `retention` writable. Not forced on the owner role, because sign-in looks a user up before there is a user to scope to.
- `export_bundles` — the caller must own the row **and** its run; no `DELETE` for the app role.
- `deleted_logins` — no access for the app role; enabled with no policy.
- Jobs that must see every user's rows (the purge, the staging sweep) run on the owner role with `row_security = off`: Postgres then raises an error if a policy would hide rows.

Every owned table gets a matching **isolation test** (`10-testing/rls-isolation-tests.md`).
