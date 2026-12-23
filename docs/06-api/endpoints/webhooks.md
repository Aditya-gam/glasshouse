# API — Endpoints: Webhooks

> **Depends on:** `05-backend/modules/webhooks.md` · **Version:** v1

Inbound only.

| Method | Path | Behavior |
|---|---|---|
| `POST` | `/webhooks/clerk` | **Svix signature-verified**; `user.created` creates the user, `user.updated` changes an existing one, `user.deleted` runs the erasure flow. Membership/org sync is not built. Idempotent, and safe when events arrive late or out of order. |

One of only two public endpoints (with the Next.js app). Rejects unsigned/replayed requests; never trusts the payload without verifying the signature.
