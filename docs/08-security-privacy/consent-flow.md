# Security — Consent Flow

> **Depends on:** `03-data/tables/consents.md`, `05-backend/modules/services-consent.md`, `07-frontend/user-flows/onboarding-consent.md` · **Version:** v1

GDPR lawful basis, enforced.

- **Purposes** — `self_audit` (Art. 6); **`art9_inference`** (explicit Art. 9 consent for special categories, e.g. birthplace); **`decoy`** (global opt-in + per-use confirm).
- **The gate** — **no run executes** without a valid, non-revoked `consents` row covering the subject + purpose (deny-by-default). Special-category values are masked without Art. 9 consent on **every** read: inferences, saved answers and remediations. For remediations the whole result reads as absent, because the edits alone would reveal the value.
- **Lifecycle** — granted at onboarding (before any processing) and manageable in account settings; **revocation is immediate**; every grant/revoke → `audit_log` with the `policy_version`.
- **Data rights need sign-in only** (decided by Aditya, 2026-12-22): the account page, export and deletion work without `self_audit` consent, so withdrawing consent never blocks access to or erasure of the data.
- **A changed text needs a new consent** (decided by Aditya, 2026-12-22): a new audit, remediation or upload requires consent to the current policy version. Reading existing results, export and deletion do not.
- **Declining special-category consent** (decided by Aditya, 2026-12-22): the finding and all explanations are not saved. The model provider still receives the posts and may work them out, so the consent text says both.
- **Text version `2026-12-22`** (wording approved by Aditya on 2026-12-23; the exact words are in the frontend's `lib/consent/policy.ts`): names Anthropic and its 30-day deletion, the 180-day deletion, what is stored without the extra encryption, the 30-day record of a deleted login, log entries that remain, backups of up to 7 days, and what is not saved without special-category consent. It may be shown to real users only when all of that is true of the deployment.
- **Withdrawing consent stops a running job** (decided by Aditya, 2026-12-23). Built on 2026-12-25: a running audit or edit test stops before its next model call and saves nothing (`05-backend/modules/services-consent.md`). An upload that is already saving its posts still finishes, so no text may promise that uploads stop. The consent text says that a running audit stops and its results are not saved (added with Aditya's approval on 2026-12-25; the version stays `2026-12-22` because no user had seen it).
