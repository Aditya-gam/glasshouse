# Module — `services/ingestion.py` and `services/imports.py`

> **Depends on:** `03-data/ingestion/*`, `repositories.md`, `crypto.md` · **Rules:** `security-privacy`, `backend` · **Consumed by:** `workers/ingestion` · **Version:** v2 (2026-12-22, as built in W2)

Turns a user's own footprint into normalized, encrypted, retrievable items.

**Upload (`imports.py`, called by the API)**
- Consent is checked before the first byte of the body is read. The body is read in memory and never written to disk.
- `app/ingestion/bundle.py` turns loose files or a zip into one small zip that holds only the needed files, under fixed names. Only that bundle is stored, encrypted, under `u/{user_id}/staging/`.

**Processing (`ingestion.py`, called by the worker)**
- **Per-source adapters** (`upload/connector/loader`) parse → normalize to the **canonical item / media_asset**.
- **Third-party drop FIRST** — `is_subject_authored=false` is discarded **before** encryption/embedding (rule 5; never persists).
- Then **encrypt (T2)** via `crypto`, **embed** (sentence-transformers), **EXIF-extract** (images, M4) — all scope-bound, idempotent (`content_hmac`).
- Every item gets its expiry date here (180 days; none for benchmark data).
- The kept and dropped counts are written to `import_sources`, and the staged upload is deleted.
- **Consent-gated** — runs only under a current `self_audit` consent. **No content logged.**
- More than 200,000 posts in one export fails the import (`IMPORT_MAX_RECORDS`).
- Connector pulls (M6) use read-only tokens from `connected_accounts` (decrypted in memory only).
