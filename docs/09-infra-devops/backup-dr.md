# Infra — Backup & Disaster Recovery

> **Depends on:** `03-data/database/retention-and-erasure.md`, `03-data/encryption.md`, `infrastructure.md` · **Version:** v1

## Backups
- **Postgres (Neon)** — continuous WAL + **point-in-time restore (PITR)** to any moment in the retention window; plus a scheduled logical `pg_dump` to **R2** as an off-provider copy.
- **Object storage (R2)** — bucket **versioning** + lifecycle; the off-provider DB dump guards against single-provider loss.
- **Backups hold some plaintext** (corrected 2026-12-22): posts, explanations and tokens are ciphertext, but `inference_evidence.span` (quotes) and `remediations.span_changes` (rewrites) are stored unencrypted, and so are most finding values. R2 objects are app-side encrypted. A leaked database backup would expose those columns, and it also holds the wrapped DEKs, which the master key opens.

## Crypto-shred vs. backups (the subtle, important rule)
Crypto-shred works **because** backups hold only ciphertext: deleting a user's DEK (`data_keys`) renders that user's ciphertext **in the live DB, in PITR/WAL history, and in every dump** permanently unrecoverable — with no need to rewrite backups. **Therefore the DEK store must have the *shortest* backup retention** (ideally none, or a very short PITR window): a restore of an old backup that still contained a shredded DEK would *resurrect* erased data. This is a **hard rule** — `data_keys` (and only it) is excluded from long-lived backups; the ciphertext tables can be backed up freely.

**Decided 2026-12-23: backups live at most 7 days**, and the consent text says so. This covers both Neon's restore window and the `pg_dump` copies on R2. Within those 7 days a deleted account and purged posts can still be restored, because `data_keys` is in the same database. After any restore, deletions and purges from the time since the backup must be applied again before the app is opened. Configure and test this at M7.4.

## Disaster recovery
- **RPO** — ≤ the PITR granularity (minutes) for the DB; ≤ the dump cadence for the off-provider copy.
- **RTO** — redeploy from IaC (`iac.md`) + a Railway push + restore the Neon branch/dump; target **hours, not days** (portfolio-scale).
- **Runbook** — restore DB (PITR or dump) → re-point the app via env → run the **RLS-isolation + crypto round-trip/shred smoke tests** (`10-testing/*`) → resume workers.
- **Disposable workers** — results are saved in one transaction, so a crash leaves nothing half-written to reconcile. The queue runs a crashed upload or export again. A crashed audit or edit test is marked `failed` / `interrupted` and is not started over; the user starts a new one. A deploy ends running audits the same way.
