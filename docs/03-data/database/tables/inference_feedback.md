# Table — `inference_feedback`

> **Depends on:** `inferences.md`, `11-roadmap/plans/write-paths.md` (D7) · **Consumed by:** the inference detail read, the confirm route · **Hard invalidations:** schema change → repository + DTO + migration + ER · **Version:** v1

The user's yes or no on one ranked candidate: a trust signal and live ground truth.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `inference_id` | uuid FK → `inferences` | cascade on delete |
| `candidate_id` | uuid | with `inference_id`, FK → `inference_candidates (inference_id, id)` |
| `confirmed` | bool | |
| `created_at` | timestamptz | the first answer; an update does not change it |

Unique on (`inference_id`, `candidate_id`); a repeat answer updates the row. It holds ids and a boolean, never the candidate's value, so a special-category value is not stored twice. The composite key makes a candidate from another inference impossible to store. RLS follows the parent inference; the app role has no `DELETE`.
