# Module — `services/erasure.py`

> **Depends on:** `03-data/database/retention-and-erasure.md`, `crypto.md` · **Rules:** `security-privacy`, `database` · **Consumed by:** `webhooks` (user.deleted), the account API · **Version:** v2 (2026-12-22, as built in W3)

Right-to-erasure, total and verifiable. `erase_user(engine, store, user_id)` is the only path, used by `DELETE /v1/account` and by Clerk's `user.deleted`.

**One transaction on the owner engine:** remember the deleted login (keyed hash, 30 days) → lock the account → block new objects → write the `erase` audit event → delete the user's objects → delete the `users` row. The cascade takes every owned row and the DEK. Any failure rolls the database back, so a retry starts over.

**Work in flight**
- No job is waited for between its transactions. It cannot save anything afterwards, because the run, profile and user its rows need are gone. An audit or edit test finds that out before its next model call and sends nothing more.
- A job that is saving is waited for, up to 10 seconds. Then erasure stops with nothing deleted: `503`, problem type `erasure-busy`. An audit saves in a moment; a large import (all its posts in one transaction) or a slow upload to the object store can take longer.
- Lock order everywhere is run, then user and profile, then objects.

**Idempotent:** a valid token without an account gets `204`, so a client that lost the first answer can go on and delete the Clerk identity.

**Retained:** `audit_log` (user_id nulled) and the login hash. Backups: see `03-data/database/retention-and-erasure.md`.

**Adding a table with user data:** it needs a cascade path to `users`, and a row in `_SEED` in `tests/integration/test_erasure.py`. The test fails for a table it does not know.

**Configuration:** `DELETED_LOGIN_HASH_KEY` is required. Without it, sign-ups and deletions of Clerk users fail.
