# API — Endpoints: Imports

> **Depends on:** `03-data/ingestion/*`, `11-roadmap/plans/write-paths.md` (D1, D2, D3) · **Version:** v2 (contract frozen in backend PRs #59 + #60)

| Method | Path | Behavior |
|---|---|---|
| `POST` | `/v1/imports` | `multipart/form-data`: `platform` (`reddit` \| `x`) + `files[]` → creates an `import_source` and **`202` + `run_id`** (an `ingestion` run: parse → third-party-drop → encrypt/embed). Consent-gated. |
| `GET` | `/v1/imports` | `ImportPage {items: ImportRead[], next_cursor}` — the caller's imports, cursor-paginated like `/v1/runs`. |
| `GET` | `/v1/imports/{id}` | `ImportRead {id, platform, status, run_id, kept_count, dropped_count, created_at}`. |

- **What is uploaded:** the browser extracts only the files the adapter needs (`comments.csv` + `posts.csv` from a Reddit export; `data/tweets.js` from an X archive). The server also accepts a zip and treats all input as untrusted.
- **Limits** (`IMPORT_*`): 50 MB per upload, enforced as it arrives; 100 MB unpacked; 10,000 zip entries; 200,000 posts; 4 uploads at once per process. Zips are never extracted to disk; members are read by allow-listed name.
- **Refusals:** `403` without a current consent, before the body is read. `413` too large. `422` not a readable export. `503` with `Retry-After` when too many uploads are in progress. An export that can be read but is damaged ends as a `failed` run, not a `422`.
- **List:** `limit` (1 to 100, default 20) and `cursor`.
- **Staging:** the raw upload is held as an encrypted object until the worker has processed it, then deleted. Third-party content never persists. Filenames are neither logged nor stored.

**Status (2026-12-22):** all three routes are built on the local backend branch `integration/write-paths` (pushed 2026-12-29, not merged). Not tested with a real Reddit or X export. Photos are added by M4.1.
