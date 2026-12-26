# Module — `services/consent.py`

> **Depends on:** `03-data/tables/consents.md`, `01-product/ethics-and-tone.md` · **Rules:** `security-privacy` · **Consumed by:** every run-creating service · **Version:** v1

The hard gate (CLAUDE.md rule 7; GDPR lawful basis).

- **No run starts** without a valid, **non-revoked** `consents` row covering the subject + purpose.
- **Art. 9** inference (e.g. `birthplace`) requires explicit special-category consent; the **decoy** requires its own consent (global enable + per-use confirm).
- Revocation is immediate, for a running audit or edit test too: consent is checked before every request to a model or the geocoder and again when results are saved (`services/live_run.py`). At most the request in progress finishes, nothing is saved, and the run ends as `failed` with `consent_missing`. A run stops when it loses any consent it relies on: `self_audit`, `art9_inference` if it started with it, `decoy` if it was asked for. A revocation that arrives while results are being saved waits for that save. An upload checks when it starts and before it saves; once it is saving, it finishes.
- Consent events are written to `audit_log` in the same transaction as the change, so neither exists without the other.
- One active row per user and purpose (`uq_consents_active`). A new grant closes the old row, which is kept as evidence.
- A grant names the policy version the user saw; any version but the current one is refused.
- **Consent is per text version** (decided 2026-12-22). New processing needs consent to the **current** version: `require_consent` raises `ConsentOutdatedError` for an older one, and `has_current_consent` is the same check for an optional part of a job. `has_special_category_consent` accepts any version, and is only for showing or exporting values that already exist.
- Publishing a new version stops new audits, remediations and uploads for everyone until they agree. Release the frontend text first.
- **Without `art9_inference` consent** the model is still asked for all attributes, but the special-category finding and every explanation are dropped before anything is saved. Agreeing later does not bring them back; that takes a new audit.
- Deny-by-default (`security-privacy` rule): missing/ambiguous consent → block.
