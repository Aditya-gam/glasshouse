# API — Endpoints: Remediations

> **Depends on:** `04-ai-engine/defend/*`, `03-data/tables/remediations.md` · **Version:** v1

| Method | Path | Behavior |
|---|---|---|
| `POST` | `/v1/inferences/{id}/remediations` | `{strategy?, decoy?: bool}` → **`202` + `run_id`** (triggers a remediation run). **Decoy requires per-use consent** (`ethics-and-tone`). |
| `GET` | `/v1/remediations/{id}` | `RemediationRead` — whether the value could be recovered before and after, the **calibrated** before/after when it exists, utility score, the diff/`span_changes`, and the frontier options. |
| `GET` | `/v1/remediations?inference_id=` | list (cursor). |

**Percentages are calibrated or null** (decided 2026-12-22): `target.before` and each option's `after` are null until the held-out adversary has been benchmarked. Its raw confidence is never returned. `target.recovered` and each option's `recovered` say whether the value could be found; null means it was not measured.

**Special-category targets:** without valid `art9_inference` consent the list is empty and a single run returns `404`.

Advise-only: responses are *suggestions* + proven deltas; the product never applies them. The "no false safety" note travels with the result.
