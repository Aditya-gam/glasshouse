# Module — `services/export.py`

> **Depends on:** `repositories.md`, `crypto.md`, `08-security-privacy/dsar-export-erasure.md` · **Rules:** `security-privacy` · **Consumed by:** the account API, `workers/export` · **Version:** v2 (2026-12-22, as built in W5 and hardening-1)

DSAR — the data-subject's "export my data" right.

- **Contents:** a zip of JSON files (`summary`, `account`, `imports`, `content`, `inferences`, `remediations`, `runs`) and a plain-text guide. `app/repositories/export_data.py` names every column that leaves the system; a new column with personal data is added there by hand. Photos (M4) are not in it yet.
- **Left out:** keys and access tokens; search vectors and dedupe codes, which are computed from the posts; raw model confidence. Special-category values and every explanation are left out without `art9_inference` consent.
- **Any account size finishes.** Posts are streamed 1,000 at a time from one read-only snapshot, and nothing is locked while the archive is built. Measured on 2026-12-22 with 200,000 made-up posts on an M2 Pro: 71 s, 190 MB peak worker memory. The job's limit is 1 hour.
- **Storage:** the bundle is encrypted under its own key (wrapped by the user's DEK) and recorded in `export_bundles` (`tables/export_bundles.md`). It can be downloaded for 24 hours (`EXPORT_TTL_HOURS`), then the hourly purge deletes the row and the file.
- **Download:** owner-only. The special-category consent is checked again at each download, so revoking it also closes a bundle built earlier.
- Writes the `export` event to `audit_log`, with counts only. (GDPR right of access / portability.)
