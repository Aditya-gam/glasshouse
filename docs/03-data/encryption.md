# Data — Encryption

> **Depends on:** `0003-pgcrypto-encryption.md`, `database/tables/data_keys.md`, `08-security-privacy/key-management.md` · **Consumed by:** `05-backend/modules/crypto.md`, `services-erasure.md` · **Version:** v2 (reconciled: +media objects, +connector tokens)

## Envelope
Each user has a **DEK** stored only as `data_keys.wrapped_dek` (KMS-wrapped). The app unwraps it **in memory, per request**.

## Field encryption (pgcrypto)
`pgp_sym_encrypt/decrypt`; the **DEK is always a bound parameter** (never string-interpolated — prevents key leakage into query logs); decryption **only** via the `SECURITY DEFINER` function; the app role **cannot read `data_keys`**.

**No key stretching** (decided 2026-12-22, migration `0019`): new data uses `s2k-mode=1`. pgcrypto's default runs a key through thousands of hash rounds, which protects guessable passwords. Our keys are random 256-bit values, so it only cost time, twice per field. This is safe only because the master key's format is enforced. Older rows stay readable, since each message records its own mode; they are not rewritten.

## Object encryption (media)
Objects (uploads, exports, media) never rely on server-side encryption: each object is encrypted **app-side** with AES-256-GCM under its own random key, and that key is wrapped **inside Postgres** by `encrypt_field` under the user's DEK. The store only ever holds ciphertext, the DEK never leaves Postgres, and **crypto-shred covers objects too**: once the DEK is deleted no object key can be unwrapped, so even an object that erasure failed to delete stays unreadable.

## Token encryption (connectors)
`connected_accounts` access/refresh tokens are T2 ciphertext under the same DEK.

## Crypto-shred & dedupe
Erasure deletes the DEK → all ciphertext in the database and the object store is unrecoverable. A backup is covered only if it does not contain `data_keys` (`09-infra-devops/backup-dr.md`). Deduplication uses a **keyed HMAC** (`content_hmac`), never a plain hash (a plain hash of short text is reversible).
