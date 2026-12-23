# Table — `export_bundles`

> **Depends on:** `runs.md`, `03-data/encryption.md` · **Consumed by:** `05-backend/modules/services-export.md`, the purge · **Version:** v1 (2026-12-22, migration `0015`)

Where a finished data export is stored, and until when. One row per finished `export` run.

| Column | Type | Notes |
|---|---|---|
| `run_id` | uuid PK, FK → `runs` | cascade |
| `owner_user_id` | uuid FK → `users` | **RLS**, cascade |
| `object_ref` | text | the object's path, under `u/{user_id}/exports/` |
| `wrapped_key` | bytea | **T2**, the object's own key |
| `includes_special_category` | bool | the download is refused when the Art. 9 consent is gone |
| `expires_at` | timestamptz | 24 hours after the export; at once when a post in the account expires |
| `created_at` | timestamptz | |

**Access:** the app role can read and add rows. Its policy requires the caller to own both the row and the run. Only the owner role deletes them (the purge), apart from the cascade.
