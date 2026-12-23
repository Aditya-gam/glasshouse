# Security — Retention Policy

> **Depends on:** `03-data/retention-and-erasure.md`, the configurable-retention decision · **Version:** v1

GDPR **storage limitation** — keep personal data only as long as needed.

- **Default — 180 days.** Every imported post has an `expires_at`; the hourly purge deletes it with every copy of its text. Findings stay until the account is deleted.
- **Per-user — process-then-discard** — raw content deleted right after a run; only derived results kept. The choice is saved, but not applied until W7.
- **Deleted logins** — a keyed hash of the Clerk id for 30 days after a deletion.
- **Exports** — 24 hours.
- **Synthetic** (SynthPAI/VIP) — exempt (no data subject).
- **`audit_log`** — retained under legal-obligation basis (user_id nulled on erasure).
- The windows are environment settings with upper limits: they cannot be set longer than the consent text says.
