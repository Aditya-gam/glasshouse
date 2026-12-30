# API — Endpoints: Account

> **Depends on:** `05-backend/modules/services-consent.md` + `services-export.md` + `services-erasure.md`, `11-roadmap/plans/write-paths.md` (D4, D5, D8) · **Rules:** `security-privacy` · **Version:** v2 (contract frozen in backend PRs #59 + #60; revoke by path, synchronous erasure, export download route)

Data-subject rights + consent.

| Method | Path | Behavior |
|---|---|---|
| `GET` | `/v1/account` | `AccountRead {consents, retention, connected_accounts, current_policy_version}`. `consents` is `ConsentRead {self_audit, art9_inference, decoy}`, each a `ConsentState {granted, policy_version, granted_at}`. |
| `POST` | `/v1/account/consents` | `ConsentGrant {purpose, policy_version}` → `200 AccountRead`. `policy_version` is the version the client displayed; a version that is not the server's current one is refused with `409` so the user is shown the current text. |
| `DELETE` | `/v1/account/consents/{purpose}` | revoke → `204`. Revocation is immediate and also stops a running audit or edit test, whose results are lost; it does not delete data. |
| `PUT` | `/v1/account/retention` | `RetentionUpdate {retention: retain \| discard}` → `200 AccountRead`. |
| `POST` | `/v1/account/export` | **`202` + `run_id`** — an `export` run assembles the DSAR bundle. |
| `GET` | `/v1/account/export/{run_id}` | owner-only, expiring download of the finished bundle. |
| `DELETE` | `/v1/account` | **erasure**, synchronous → `204`: audit event → delete objects → delete the user (cascade + crypto-shred). The client then deletes the Clerk identity. `503` (`erasure-busy`) when a job is still saving after 10 seconds, such as a large import; nothing is deleted then. A running audit does not cause it. |

Every consent/export/erase writes to `audit_log` through `write_audit_event`.

**Access:** every route here needs a signed-in user and nothing more. None requires an active `self_audit` consent (decided 2026-12-22).

**Consent details (W1):** granting a purpose twice, or revoking one that is not active, succeeds and writes no audit event. The `409` for an old policy version has the problem type `consent-version-stale`. A change is committed before the response is sent, so a success always means it is stored.

**Outdated consent:** `granted` stays `true` when the text has changed since. The consent is out of date when its `policy_version` differs from `current_policy_version`, and new processing is then refused with `403` (`runs.md`).

**Retention (W4):** `discard` is saved and returned but not applied until W7. Content is deleted after 180 days either way, so a client must not present `discard` as active.

**Export (W5):** the download is a zip served as `application/octet-stream`, for 24 hours after the run finishes. It is `404` when the run is not finished, has expired, or belongs to someone else. `503` on the `POST` means the queue could not be reached; asking again uses the same run.

**Erasure (W3):** `204` also when a valid token has no account any more, so a client that lost the first answer can retry.

**Status (2026-12-25):** every route is built on the local backend branch `integration/write-paths` (pushed 2026-12-29, not merged).
