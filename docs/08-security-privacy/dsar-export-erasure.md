# Security — DSAR: Export & Erasure

> **Depends on:** `05-backend/modules/services-export.md` + `services-erasure.md`, `03-data/retention-and-erasure.md` · **Version:** v1

Data-subject rights (GDPR Arts. 15/17/20).

- **Access / portability (export)** — `POST /v1/account/export` assembles the user's own data (decrypted, structured) → an authenticated, expiring download. Never includes others' data or keys.
- **Erasure** — `DELETE /v1/account`:
  1. delete the user's stored objects,
  2. cascade delete owned rows, including the DEK (**crypto-shred**: ciphertext kept elsewhere is unrecoverable, except in a backup that also holds the key),
  3. retain `audit_log` (user_id nulled, legal-obligation basis) and a keyed hash of the login for 30 days; SynthPAI untouched.
- Both write to `audit_log`; both are idempotent + transactional. Also triggered by the Clerk `user.deleted` webhook.
