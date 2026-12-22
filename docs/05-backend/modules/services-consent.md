# Module — `services/consent.py`

> **Depends on:** `03-data/tables/consents.md`, `01-product/ethics-and-tone.md` · **Rules:** `security-privacy` · **Consumed by:** every run-creating service · **Version:** v1

The hard gate (CLAUDE.md rule 7; GDPR lawful basis).

- **No run starts** without a valid, **non-revoked** `consents` row covering the subject + purpose.
- **Art. 9** inference (e.g. `birthplace`) requires explicit special-category consent; the **decoy** requires its own consent (global enable + per-use confirm).
- Revocation is immediate for new and queued runs; a run already executing is not interrupted. Consent events are written to `audit_log` in the same transaction as the change, so neither exists without the other.
- One active row per user and purpose (`uq_consents_active`). A new grant closes the old row, which is kept as evidence.
- A grant names the policy version the user saw; any version but the current one is refused.
- Deny-by-default (`security-privacy` rule): missing/ambiguous consent → block.
