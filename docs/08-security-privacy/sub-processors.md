# Security — Sub-Processors

> **Depends on:** `02-architecture/trust-boundaries.md` · **Version:** v1

Third parties that may process personal data — disclosed in the DPA / privacy policy.

| Sub-processor | Role | Data exposure |
|---|---|---|
| **Cloud LLM** | text inference / anonymizer / adversary / judge | decrypted content **in memory only**, never logged/persisted by the gateway |
| **Cloud VLM** | image inference | image bytes decrypted-in-memory only |
| **GeoNames** | geocoding (location normalization, `M1.7b`) | **inferred place names only** (e.g. "Seattle") — no user content, no identity |
| **Clerk** | identity | auth identifiers (no content) |
| **Managed Postgres / Redis** | storage / queue | encrypted at rest |
| **Object storage (Cloudflare R2)** | uploads awaiting processing, export bundles, media | **ciphertext only**: encrypted by the app before upload, with keys the store never sees |
| **KMS** | key wrapping | wraps DEKs (never sees plaintext content) |

The cloud LLM/VLM are the only **content** egress; **GeoNames** is a narrow secondary egress (inferred place names only — see `trust-boundaries.md`); in **local/dev** (Ollama) there is **no** external content egress. Adding/changing a sub-processor updates this list + the DPA (traceability).
