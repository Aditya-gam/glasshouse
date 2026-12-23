# Table — `deleted_logins`

> **Depends on:** `05-backend/modules/webhooks.md`, `services-erasure.md` · **Consumed by:** the Clerk webhook, the purge · **Version:** v1 (2026-12-22, migration `0018`)

Remembers a deleted login for 30 days, so a late Clerk event cannot recreate the account (decided by Aditya, 2026-12-22).

| Column | Type | Notes |
|---|---|---|
| `login_hmac` | text PK | HMAC-SHA-256 of the Clerk id under `DELETED_LOGIN_HASH_KEY`; no email, no user id |
| `expires_at` | timestamptz | 30 days (`DELETED_LOGIN_DAYS`, 1 to 30) |

- It outlives the user on purpose, so it has no foreign key.
- The hash is keyed: without the key, the table cannot tell anyone whether a Clerk id they know was deleted.
- The app role has no access. Row-level security is on with no policy.
- Someone who signs up again gets a new Clerk id and is not affected.
