# Security — Sub-Processors

> **Depends on:** `02-architecture/trust-boundaries.md` · **Version:** v1

Third parties that may process personal data — disclosed in the DPA / privacy policy.

| Sub-processor | Role | Data exposure |
|---|---|---|
| **Anthropic** (Claude API) | text inference / anonymizer / adversary / judge | the user's posts, sent as plain text. Our gateway never logs or stores them. Anthropic deletes API inputs and outputs within 30 days, or keeps them longer when its usage policy or the law requires it (up to 2 years for flagged content; policy dated 2026-07-01, read 2026-12-25) |
| **GeoNames** | geocoding | **not used**, decided 2026-12-23. It would receive inferred place names, and today that would include a birthplace the user declined to have saved, because the lookup runs before it is dropped. Keep `GEONAMES_USERNAME` unset. Turning it on needs that fixed, and a new consent text |
| **Clerk** | identity | auth identifiers (no content) |
| **Managed Postgres / Redis** | storage / queue | encrypted at rest |
| **Object storage (Cloudflare R2)** | uploads awaiting processing, export bundles, media | **ciphertext only**: encrypted by the app before upload, with keys the store never sees |
| **KMS** | key wrapping | wraps DEKs (never sees plaintext content) |

Anthropic is the only **content** egress. In **local/dev** (Ollama) there is none. Adding or changing a sub-processor updates this list, the consent text and the DPA (traceability).
