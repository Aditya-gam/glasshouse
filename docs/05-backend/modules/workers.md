# Module — `workers/`

> **Depends on:** `02-architecture/run-lifecycle.md`, the services · **Consumed by:** the async run lifecycle · **Version:** v2 (2026-12-22, as built in W2 to W5)

`arq` over Redis. Each stage worker is a **thin wrapper that calls its service** (no logic in workers).

- **`queue.py`** — `arq` `WorkerSettings`; idempotent enqueue via `runs.idempotency_key` (unique per user); status transitions persisted. `keep_result = 0`: nobody reads results, and a kept one could outlive the account it is about.
- **`attack.py`** → `services/inference` (retrieval + self-consistency joint pass + escalation).
- **`eval.py`** → `services/eval` (benchmark + calibration + noise model).
- **`remediation.py`** → `services/remediation` (ablation → anonymizer loop → held-out-adversary before/after).
- **`ingestion.py`** → `services/imports` (parse, third-party drop, store, count, delete the staged upload). Up to 3 tries, 1 hour.
- **`export.py`** → `services/export` (build and store the bundle). 1 hour.

**Scheduled, every hour**
- **`staging_sweep`** (minute 17) fails imports whose job was lost and deletes what they left in storage.
- **`purge.py`** (minute 47), in this order: expired posts and every copy of them, then expired export bundles, then expired login hashes. It runs on the owner engine with `row_security = off`, so Postgres raises an error if access rules would hide rows, instead of the purge finding nothing and reporting success.

**Rules for a job**
- A job raises `JobFailed` or nothing. arq logs an exception in full, and a failed model call carried post text into Redis that way. Keep only the exception's type name, leave the `except` block, then mark the run failed and raise.
- arq retries only on `Retry`.
- Consent is checked again when the job runs, because it can be revoked or outdated after the enqueue.

A worker must be running for uploads, audits, exports and the 180-day deletion; `docker-compose.yml` starts one by default.

Workers never bypass the **consent gate** or the **separation** rules — those live in the services they call.
