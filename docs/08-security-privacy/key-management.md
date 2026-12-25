# Security — Key Management

> **Depends on:** `03-data/encryption.md`, `0003-pgcrypto-encryption.md` · **Version:** v1

- **Envelope encryption** — one **DEK per user**, stored only as `data_keys.wrapped_dek` (wrapped by **KMS**). Unwrapped **in memory, per request**.
- **Decryption boundary** — pgcrypto `pgp_sym_*` with the DEK as a **bound parameter** (never interpolated → no key in query logs); reachable only via the `SECURITY DEFINER` function; the app role **cannot read `data_keys`**.
- **Object + token keys** — each stored object has its own random AES-256-GCM key; those keys and the connector tokens are wrapped by the same DEK inside Postgres, so **crypto-shred covers them too**.
- **Crypto-shred** — erasure deletes the DEK → all ciphertext in the database and the object store is unrecoverable. A backup is covered only if it does not contain `data_keys` (`09-infra-devops/backup-dr.md`).
- **Key format is enforced** — `MASTER_KEY` and `DELETED_LOGIN_HASH_KEY` must be exactly 64 hexadecimal characters (`openssl rand -hex 32`). The API and the worker do not start without a valid master key; the API also needs the second one when Clerk is configured. The error names the variable, never the value.
- **Model keys** — the Anthropic key and the proxy's master key live only in `gateway/.env`; the app refuses to start if it can read them.
- **Rotation** — KMS master key rotation supported; DEK re-wrap on rotation. MVP may use an env master key with an explicit upgrade-to-KMS note.
