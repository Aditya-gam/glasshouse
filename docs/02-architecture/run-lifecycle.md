# Architecture — Run Lifecycle

> **Dependencies** (see `00-traceability.md`)
> - **Depends on:** `system-overview.md`, `archive/architecture.md` (the flat source), `04-ai-engine/*` (the stage internals)
> - **Consumed by:** `05-backend/modules/workers.md`, `06-api/endpoints/runs.md`, `03-data/database/tables/runs.md`
> - **Hard invalidations:** changing the run states or idempotency → update the `runs` table + API + workers
> - **Version:** v3 (2026-12-25: model runs can be stopped and are not retried)

Every unit of async work is a **`run`**, via the Redis queue. Model work is `attack | eval | remediation`; since the write-paths milestone, `ingestion` (an upload being parsed and stored) and `export` (a DSAR bundle being assembled) are runs too, created only by `POST /v1/imports` and `POST /v1/account/export`.

## State machine
```
queued ──► running ──► succeeded
                  ├──► failed
                  └──► canceled
```
- **`failed` is final.** Only an upload is tried again first, up to 3 times. If a worker dies, the queue runs an upload or export job again; an audit or edit test is closed as `failed` instead, so nothing is paid for twice (`workers.md`).
- **A running audit or edit test can be stopped** by canceling it, by withdrawing a consent it relies on, or by deleting the account. It notices before its next model call and saves nothing.
- Enqueue is **idempotent** via `runs.idempotency_key`.
- The API commits the run first and queues its job after that, so a worker always finds it. It answers **`202 Accepted` + `run_id`**; the client **polls `GET /runs/{id}`** or subscribes via SSE.
- Workers record `attempts`, a terminal `error` (a code, see `06-api/endpoints/runs.md`), and emit **`run_metrics`** (tokens/cost/latency, no content). Terminal failures route to a **dead-letter** list.
- **No run executes** without a valid, non-revoked `consents` row for the subject + purpose (CLAUDE.md rule 7).

## Stage data flow
- **Attack** — upload/connect → consent check → ingest (subject-authored only, encrypted) → enqueue `attack` → retrieve + joint profiler pass + self-consistency (N≈3) + targeted escalation → normalize → `inferences` + `run_metrics` → dashboard.
- **Measure** — SynthPAI/VIP seeded once → `eval` run → match (deterministic + ambiguous-judge) vs `eval_labels` → `eval_results`; calibration + noise model are engine properties (`measure/*`).
- **Defend** — user triggers `remediation` → ablation finds the minimal set → anonymizer (k≈3 feedback loop) proposes edits → **held-out adversary** re-attacks, 5 attempts before and 5 after each edit → `remediations` → simulation view.

Sub-step internals (retrieval, self-consistency, ablation, adversary) live in `04-ai-engine/*`; this is the orchestration shell.
