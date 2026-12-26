# Decisions before launch

> **Depends on:** `plans/write-paths.md`, `08-security-privacy/consent-flow.md` · **Consumed by:** M7 · **Version:** v2 (2026-12-25)

Questions that only Aditya can settle before real people use the app.

## Decided (2026-12-22 and 23)

| Question | Decision | Built by |
|---|---|---|
| A delayed Clerk event could recreate a deleted account | Keep a keyed hash of the deleted Clerk ID for 30 days and refuse such events. The privacy text must mention it | `feat/launch-privacy` |
| Lines that suggest nobody else sees the content | Reword "private audit" and "Your data only"; the upload box names the AI provider step | `claude/live-switch-7e9bc3` |
| Defend's before and after percentages are raw model confidence | Hide them. Show in how many attempts the value was found instead | `claude/proven-by-count`, frontend |
| Consent to an older policy version | Ask again before the next audit, remediation or upload. Reading results, export and deletion stay open | `feat/launch-privacy`, frontend |
| Which AI companies receive people's posts | Claude (Anthropic) only, for every slot. The held-out adversary becomes a different Claude model, so claims must say that and not "independent" in the sense of another company. This replaces the OpenAI and Google slots in the earlier design | `claude/gateway-claude` |
| Spending on real model calls | Up to 60 dollars in total, covering the first real test and the calibration of Defend's percentages. Estimated at 11 to 55 dollars on Claude Sonnet 5.6 or 22 to 110 on Opus 5.6 for all 300 SynthPAI personas, at 3 to 15 passes each (assumes 900 output tokens a pass) | after the gateway |
| When Defend may say "proven" | The held-out adversary finds the value in at least 4 of 5 attempts before the edit and at most 1 of 5 after. Model confidence plays no part. An edit that does nothing passes by luck at most 3.5% of the time, or 8.9% when three options are tried (binomial, attempts assumed independent). The screen can show the counts | `claude/proven-by-count` |
| Special category without consent | Ask the model for everything, save neither the finding nor any explanation | `feat/launch-privacy` |
| Consent text | Version `2026-12-22`, wording approved 2026-12-23, and on 2026-12-25 the sentence that a running audit stops: `08-security-privacy/consent-flow.md` lists what it states | frontend, `feat/key-hardening` |
| Key stretching in pgcrypto | Off for new data (`s2k-mode=1`): the keys are random, so it added only time (10,000 short posts: 1.92 s with it, 0.24 s without, measured in Postgres 16 on an M2 Pro). The backend refuses to start unless `MASTER_KEY` is 64 hexadecimal characters | `feat/key-hardening` |
| Database backups | At most 7 days, Neon's restore window and the R2 dumps alike; the consent text says so | M7.4 |
| GeoNames | Off (`08-security-privacy/sub-processors.md`) | configuration |
| Withdrawing consent while a job runs | It stops the job, and its results are lost. Built and combined on 2026-12-25 | `claude/stoppable-jobs` |
| Why an audit stopped | The dashboard shows the reason: a consent was withdrawn, the consent text changed, or the server stopped (2026-12-25) | `claude/live-switch-7e9bc3` |
| Which Claude model checks the edits | Sonnet 5.5, 3 calls per attempt, to halve the cost | `claude/gateway-claude` |
| Uploads over Vercel's 4.5 MB limit | Compress in the browser | `claude/live-switch-7e9bc3` |

## Still open

| Question | Recommendation | Why it matters |
|---|---|---|
| Who may start an edit test, and how many | Decide after the first real run | One test is estimated at 5 to 8 dollars, so 60 dollars pays for 7 to 12. Nothing in the live app starts one yet |
| What the 60 dollars should measure | The audit's reliability first, on part of SynthPAI if the full set costs too much. An audit is estimated at 0.24 dollars, so all 300 personas would cost about 72 | Findings show no reliability figure until the benchmark has run. Defend no longer needs a calibration to be honest |
| What a percentage in Defend would mean | Keep counts only | `04-ai-engine/defend/noise-floor-and-variance.md` |

**Release conditions, not decisions:** the `2026-12-22` consent text goes live only when the 180-day deletion, the 30-day login record and the Claude-only gateway are live; `feat/launch-privacy` is never released without W4, which checks that a quote really comes from its post; `DELETED_LOGIN_HASH_KEY` is set before anyone signs up; `DEMO_MODE=1` is set in Vercel before the frontend is merged; the backend and the frontend of consent version `2026-12-22` are released together; the database owner role has `BYPASSRLS`; `GEONAMES_USERNAME` stays unset; a running job stops when consent is withdrawn.
