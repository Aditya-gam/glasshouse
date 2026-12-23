# Table — `consents`

> **Depends on:** `01-product/ethics-and-tone.md`, `08-security-privacy/consent-flow.md` · **Consumed by:** the run gate (all services) · **Hard invalidations:** consent model change → run gate + API + privacy docs · **Version:** v1

Lawful basis per user + purpose (GDPR Art. 6, plus Art. 9 when special-category).

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `user_id` | uuid FK → `users` | |
| `purpose` | text | e.g. `self_audit`, `art9_inference`, `decoy` |
| `special_category` | bool | Art. 9 acknowledgment |
| `policy_version` | text | the consented policy version |
| `granted_at` / `revoked_at` | timestamptz | |

**One active row per purpose:** `uq_consents_active` is unique on (`user_id`, `purpose`) where `revoked_at IS NULL`. Superseded rows are closed, not deleted.

**No run executes** without a non-revoked row for the purpose that names the **current** policy version (CLAUDE.md rule 7). An older version still allows reading what already exists. Art. 9 inference and the opt-in **decoy** require their own explicit consent rows.
