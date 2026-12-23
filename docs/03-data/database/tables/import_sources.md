# Table — `import_sources`

> **Depends on:** `ingestion/overview.md` · **Consumed by:** `items`, `media_assets` (provenance) · **Version:** v1

One data-import event (an upload or a connector pull).

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `profile_id` | uuid FK → `profiles` | |
| `platform` | text | `reddit \| mastodon \| x \| google \| linkedin \| photos \| synthpai \| vip` |
| `method` | text | `upload \| connector \| loader` |
| `connected_account_id` | uuid FK → `connected_accounts` | nullable (connector pulls) |
| `run_id` | uuid FK → `runs` | the `ingestion` run; the import's status is the run's |
| `kept_count` / `dropped_count` | int | written when the run finishes, null until then |
| `staging_object_ref` / `staging_key_ct` | text / bytea | the encrypted upload waiting for the worker, and its wrapped key (**T2**); both cleared once it is deleted |
| `created_at` | timestamptz | |

Gives every `item`/`media_asset` its provenance (which import produced it).
