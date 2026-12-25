# Defend — Variance (is the drop real?)

> **Dependencies** (see `00-traceability.md`)
> - **Depends on:** `defend/independent-adversary.md` (the rule and the attempts), `attack/confidence-and-self-consistency.md` (where the variation comes from)
> - **Consumed by:** `defend/text-remediation.md` + `image-remediation.md`, `07-frontend/user-flows/defend-simulation.md`, `03-data/database/tables/remediations.md`
> - **Hard invalidations:** changing the number of attempts or the thresholds changes what "proven" means → update the rule, the screen and this page together.
> - **Version:** v2 (2026-12-22, migration `0020`). Replaces the noise floor and the paired bootstrap on confidence.

LLM attacks vary: the same text attacked again can give a different answer. One before/after pair therefore mixes a real effect with chance. This page says how we keep chance out of the claim.

## The rule
Count attempts, not confidence. **Proven** = the true value found in at least 4 of 5 attempts before the edit and at most 1 of 5 after (`independent-adversary.md`). `app/domain/remediation.py` holds the rule in one place (`is_proven`). With more than 5 attempts the same shares apply; with fewer, nothing is proven.

## Why the earlier design was dropped
It compared the adversary's confidence before and after, and required the drop to beat a "noise floor".
- The floor was never measured. A placeholder of 0.10 stood in for it.
- Confidence is about the model's own top answer, right or wrong. A decoy that worked made the model sure of a false answer, so there was no drop, and the result read "within noise".
- Confidence was raw. It may not be shown to anyone, so it should not decide what they are told either.

## How often the rule is wrong
Binomial, attempts assumed independent, calculated on 2026-12-22:

| Rule | An edit that does nothing passes (one option / any of three) | A real drop from 90% to 5% is caught |
|---|---|---|
| more than half before, not after | 25% / 47% | 99% |
| **at least 4 before, at most 1 after** | **3.5% / 8.9%** | **90%** |
| 5 before, 0 after | 0.1% / 0.3% | 46% |

The first column is the worst case, at a find rate of 50%. Attempts on the same text by the same model may be less independent than assumed, which would make the real error rates higher. The first real runs should check this.

## Where the variation comes from
Local models are sampled at a raised temperature. Claude takes no temperature, so its runs differ by the model's own default sampling. How much they differ is unknown until the first real runs. If all five always agree, five attempts say no more than one.

## Reporting
- **Not proven** → show the counts and say that the attempts do not show a clear change. Never a quiet success (`ethics-and-tone.md`).
- **Proven with one find left** → say so: "found in only 1 of 5 attempts".
- **Results from before 2026-12-22** have no counts. They are never shown as proven.
- The API's status value is still called `within_noise`.

## What stays in the database
The raw confidences and their bootstrap intervals are still stored, for a later calibration. They are never returned as they are. `calibration.noise_std` is kept and unused.

**Open: what a percentage in Defend would mean.** Calibrating these confidences gives the chance that the model's *top answer* is right, not the chance that the user's value was found. After a decoy that can be high while the user is well hidden. Settle this before paying for a calibration of the adversary. Until then Defend shows counts only.
