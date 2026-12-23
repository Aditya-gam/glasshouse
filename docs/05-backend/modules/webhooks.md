# Module — `auth/webhooks.py`

> **Depends on:** `auth-clerk.md`, `03-data/tables/users.md` · **Consumed by:** Clerk · **Version:** v1

`/webhooks/clerk` — keeps the `users`/`memberships` mirror in sync.

- **Verify the webhook signature** (Svix) before processing.
- `user.created` creates the row, unless that login was deleted in the last 30 days (`tables/deleted_logins.md`). `user.updated` changes an existing row and never creates one. `user.deleted` runs the erasure flow and remembers the login, even when there is no such user, because it can arrive before `user.created`.
- Clerk retries events for about 28 hours, does not keep their order, and lets a message be replayed for 30 days. Membership/org sync is a follow-up.
- One of only two public endpoints (with the Next.js app); idempotent handlers.
