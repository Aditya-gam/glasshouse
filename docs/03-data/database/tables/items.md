# Table — `items`

> **Depends on:** `ingestion/canonical-item.md`, `encryption.md` · **Consumed by:** retrieval (embeddings), `inference_evidence`, remediation · **Version:** v1

One normalized **text** item — the subject's own. (Images are `media_assets`.)

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `profile_id` | uuid FK → `profiles` | |
| `owner_user_id` | uuid FK → `users` | **RLS** |
| `import_source_id` | uuid FK → `import_sources` | |
| `text_ct` | bytea | **T2** pgcrypto-encrypted |
| `content_hmac` | text | keyed HMAC for dedupe |
| `embedding` | vector | **T1′** invertible → treated as personal data (pgvector) |
| `is_subject_authored` | bool | **false → dropped at ingestion** (rule 5) |
| `created_at` / `expires_at` | timestamptz | `expires_at` is always set for a user's post, 180 days after its import; null only for benchmark data |

**Rules:** third-party items never persist (T3). The embedding is invertible, so it is **never** treated as anonymous and cascade-deletes with the item. When a post expires, the row goes and every copy of its text is cleared (`retention-and-erasure.md`). Importing the same post again restarts its window. Process-then-discard is W7.
