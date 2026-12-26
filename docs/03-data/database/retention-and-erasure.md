# Database — Retention & Erasure

> **Depends on:** `tables/*`, `encryption.md`, `01-product/ethics-and-tone.md`, the **configurable-retention** decision · **Consumed by:** `05-backend/modules/workers.md` (purge), `services-erasure.md`, `08-security-privacy/dsar-export-erasure.md` · **Version:** v2 (2026-12-22, as built in W3 + W4)

## Retention
- **Window:** every post a user imports gets `items.expires_at`, 180 days after the import (`RETENTION_DAYS`, which cannot be set higher: the consent text states that number). Importing the same post again restarts its window. Benchmark items have no expiry.
- **The purge** (`workers/purge.py`) runs every hour at minute 47, in one transaction per user. A user for whom a job is saving results at that moment is skipped and handled an hour later. A post found without an expiry gets one and a warning is logged.
- **Per-user setting:** `users.retention` is `retain` (default) or `discard`. `discard` is saved but **not applied until W7**, so no screen may present it as active.

### What the purge deletes
The user's words are copied into more places than `items`. All of these go in the same transaction:

| Place | What happens |
|---|---|
| `items` (text, embedding, dedupe HMAC, dates) | row deleted |
| `inference_evidence.span` (the quote) | cleared for that post |
| `inference_evidence.rationale_ct`, `inferences.reasoning_ct` | cleared for the whole profile: one audit reads every post, so any explanation can quote any of them |
| `remediations.span_changes[].replacement` | cleared for that post; the post id and the action stay |
| `remediations.edited_text_ct` | cleared |
| `export_bundles` and the stored file | expired at once and deleted by the bundle purge that follows |

**Kept:** the finding's value, reliability and scores, the user's answer, and which post was cited.

**A post purged while an audit or edit test runs.** The job has already read the post, so it goes on sending it to the model until it ends, at most 2 hours later. When it saves, it leaves out what the purge would have deleted: that post's quotes and rewrites, and for an audit every explanation. An expired post is not read by a new job, even before the hourly purge.

**A new column that can hold the user's words must be added to `app/repositories/retention.py`.** M4 has to add photos and EXIF findings.

A quote is saved only if it really appears in the post it cites. Otherwise it could outlive the post it came from.

## Erasure (DSAR / account delete)
One transaction, all or nothing (`services-erasure.md`):
1. **Remember the login** — a keyed hash of the Clerk id is kept for 30 days (`tables/deleted_logins.md`), so a late Clerk event cannot recreate the account.
2. **Lock** the account's runs, user row and profiles, and block new objects.
3. **Object storage** — delete everything under the user's prefix.
4. **Cascade** — deleting `users` removes `profiles(self)`, `items`, `media_assets`, `exif_findings`, `connected_accounts`, `import_sources`, `export_bundles`, `runs`, `inferences(+candidates+evidence+feedback)`, `remediations`, `run_metrics`, `consents`, `memberships` and `data_keys`. Deleting the key is the crypto-shred: ciphertext kept elsewhere can no longer be read.
5. **Retained:** `audit_log` (user_id nulled, legal-obligation basis) and the hash from step 1. SynthPAI (`user_id IS NULL`) is untouched.

**Backups are the exception, for at most 7 days** (decided 2026-12-23; the consent text says so). The wrapped key sits in the same database as the data, and the master key outlives the account, so a backup taken before a deletion can restore the account until it expires. The same is true of purged posts. See `09-infra-devops/backup-dr.md`.
