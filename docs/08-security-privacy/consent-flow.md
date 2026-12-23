# Security — Consent Flow

> **Depends on:** `03-data/tables/consents.md`, `05-backend/modules/services-consent.md`, `07-frontend/user-flows/onboarding-consent.md` · **Version:** v1

GDPR lawful basis, enforced.

- **Purposes** — `self_audit` (Art. 6); **`art9_inference`** (explicit Art. 9 consent for special categories, e.g. birthplace); **`decoy`** (global opt-in + per-use confirm).
- **The gate** — **no run executes** without a valid, non-revoked `consents` row covering the subject + purpose (deny-by-default). Special-category values are masked without Art. 9 consent on **every** read: inferences, saved answers and remediations. For remediations the whole result reads as absent, because the edits alone would reveal the value.
- **Lifecycle** — granted at onboarding (before any processing) and manageable in account settings; **revocation is immediate**; every grant/revoke → `audit_log` with the `policy_version`.
- **Data rights need sign-in only** (decided by Aditya, 2026-12-22): the account page, export and deletion work without `self_audit` consent, so withdrawing consent never blocks access to or erasure of the data.
- **A changed text needs a new consent** (decided by Aditya, 2026-12-22): a new audit, remediation or upload requires consent to the current policy version. Reading existing results, export and deletion do not.
- **Declining special-category consent** (decided by Aditya, 2026-12-22): the finding and all explanations are not saved. The model provider still receives the posts and may work them out, so the consent text says both.
- **Text version `2026-12-22`** (approved by Aditya): names Anthropic as the recipient, the 180-day deletion, the 30-day record of a deleted login, and what is not saved without special-category consent.
