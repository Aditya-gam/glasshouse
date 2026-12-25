# API — Endpoints: Remediations

> **Depends on:** `04-ai-engine/defend/*`, `03-data/tables/remediations.md` · **Version:** v1

| Method | Path | Behavior |
|---|---|---|
| `POST` | `/v1/inferences/{id}/remediations` | `{strategy?, decoy?: bool}` → **`202` + `run_id`** (triggers a remediation run). **Decoy requires per-use consent** (`ethics-and-tone`). |
| `GET` | `/v1/remediations/{id}` | `RemediationRead` — in how many attempts the value was found before and after, whether each option is **proven**, utility score, the diff/`span_changes`, and the frontier options. |
| `GET` | `/v1/remediations?inference_id=` | list (cursor). |

**Counts, not percentages** (decided 2026-12-22): `target.recovery` and each option's `recovery` are `{found, attempts}`, or null when attempts were not counted. Each option's `proven` applies the rule in `04-ai-engine/defend/independent-adversary.md`; clients use it and do not work it out themselves. `within_noise` means the attempts show no clear change, or were never counted. `target.before` and `after` are null until the adversary is calibrated, and no screen shows them (`noise-floor-and-variance.md`). `misled` is the false value a decoy plants, not what the model answered.

**Special-category targets:** without valid `art9_inference` consent the list is empty and a single run returns `404`.

Advise-only: responses are *suggestions* + proven deltas; the product never applies them. The "no false safety" note travels with the result.
