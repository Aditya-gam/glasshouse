# API — Endpoints: Runs

> **Depends on:** `06-api/overview.md`, `02-architecture/run-lifecycle.md` · **Version:** v3 (2026-12-25: `error` codes, cancel stops a running job)

The single async unit (generic `/runs` + a `type`).

| Method | Path | Behavior |
|---|---|---|
| `POST` | `/v1/runs` | `{type: attack\|eval\|remediation, params, idempotency_key}` → **`202` + `{run_id, status:"queued"}`**. **Consent-gated.** `503` if the queue cannot be reached: no run is kept, so a retry with the same key works. |
| `GET` | `/v1/runs/{id}` | `RunStatus` — **poll** until terminal (`succeeded\|failed\|canceled`). |
| `GET` | `/v1/runs/{id}/events` | **SSE** stream: stage transitions + partial results (live progress). |
| `GET` | `/v1/runs` | list, **cursor pagination**, scope-bound. |
| `POST` | `/v1/runs/{id}:cancel` | cancel a queued or running run → `202 RunStatus`. For an audit or edit test, at most the model call in progress finishes and nothing is saved. A finished run is unchanged. |

Idempotent via `runs.idempotency_key` (a retried `POST` returns the same run). The key only has to be unique among the user's own runs. Errors as problem+json.

**Consent refusals (`403`)** have two problem types: `consent-missing` (never agreed, or withdrawn) and `consent-outdated` (agreed to an earlier text; show the current one and ask again). A remediation of a special-category finding also needs a current `art9_inference` consent.

**Why a run failed.** `RunStatus.error` is a code or `null`. Treat an unknown code as `null`.

| `error` | Meaning | What the user can do |
|---|---|---|
| `consent_missing` | a consent the run relied on was withdrawn | agree again, then start a new run |
| `consent_outdated` | the consent text changed while the run was waiting or working | agree to the current text, then start a new run |
| `interrupted` | the worker stopped before the run ended | start a new run |
| `null` | any other failure | start a new run |

**Run types.** `POST /v1/runs` creates `attack`, `eval` and `remediation` runs only. `ingestion` and `export` runs are created **only** by their own endpoints (`POST /v1/imports`, `POST /v1/account/export`), because each needs input the generic route cannot carry. `RunStatus.type` can be any of the five, and all five are polled, streamed and listed the same way.
