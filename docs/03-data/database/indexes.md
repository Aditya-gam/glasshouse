# Database — Indexes

> **Depends on:** `tables/*`, `04-ai-engine/text-inference.md` (retrieval) · **Consumed by:** `migrations.md` · **Version:** v1

| Index | On | Why |
|---|---|---|
| **HNSW** (pgvector) | `items.embedding` | retrieval (the one index that grows infra at scale) |
| FK + RLS | `items.owner_user_id`, `media_assets.owner_user_id`, `*.profile_id` | tenant-scoped queries + RLS |
| UK (partial) | `consents (user_id, purpose)` where not revoked | one active consent per purpose |
| UK (partial) | `profiles (user_id)` where `type = 'self'` | one self profile per user |
| UK | `inference_candidates (inference_id, id)`, `inference_feedback (inference_id, candidate_id)` | a candidate must belong to its inference; one answer per candidate |
| UK | `runs (profile_id, idempotency_key)`, `import_sources.run_id`, `users.clerk_user_id`, `organizations.clerk_org_id` | idempotency + identity |
| dedupe | `items.content_hmac`, `media_assets.content_hmac` | skip re-ingesting duplicates |
| lookup | `calibration (engine_version, attribute_code, modality, signal, n, confidence_bucket)` | O(1) reliability lookup |
| join | `inference_evidence.candidate_id`, `exif_findings.media_asset_id` | the dashboard/ablation joins (`inference_candidates.inference_id` is served by its unique index) |
| time | `items.expires_at`, `media_assets.expires_at`, `export_bundles.expires_at`, `deleted_logins.expires_at` | the purge worker scan |

Embeddings + the HNSW index are the only items that scale infra (RAM); everything else is bounded.
