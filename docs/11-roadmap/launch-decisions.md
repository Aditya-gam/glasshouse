# Decisions before launch

> **Depends on:** `plans/write-paths.md`, `08-security-privacy/consent-flow.md` · **Consumed by:** M7 · **Version:** v1 (2026-12-22)

Questions that only Aditya can settle before real people use the app.

## Decided (2026-12-22)

| Question | Decision | Built by |
|---|---|---|
| A delayed Clerk event could recreate a deleted account | Keep a keyed hash of the deleted Clerk ID for 30 days and refuse such events. The privacy text must mention it | `feat/launch-privacy` |
| Lines that suggest nobody else sees the content | Reword "private audit" and "Your data only"; the upload box names the AI provider step | `claude/live-switch-7e9bc3` |
| Defend's before and after percentages are raw model confidence | Hide them until measured. Show only whether the value could be found before and still can after. Calibrate before launch, with a cost estimate first | `claude/hardening-1`, frontend |
| Consent to an older policy version | Ask again before the next audit, remediation or upload. Reading results, export and deletion stay open | `feat/launch-privacy`, frontend |
| Which AI companies receive people's posts | Claude (Anthropic) only, for every slot. The held-out adversary becomes a different Claude model, so claims must say that and not "independent" in the sense of another company. This replaces the OpenAI and Google slots in the earlier design | `claude/gateway-claude` |
| Spending on real model calls | Up to 60 dollars in total, covering the first real test and the calibration of Defend's percentages. Estimated at 11 to 55 dollars on Claude Sonnet 5.6 or 22 to 110 on Opus 5.6 for all 300 SynthPAI personas, at 3 to 15 passes each (assumes 900 output tokens a pass) | after the gateway |

## Still open

| Question | Recommendation | Why it matters |
|---|---|---|
| Database backups can restore a deleted account within their window | Shorten the window or keep `data_keys` out of it, then match the wording | The app says deleted data is "permanently unreadable, even to us" |
| The consent text must name Anthropic as the AI provider, and mention the 30-day hash | New policy version at M7 | Incomplete transparency otherwise |

**Release conditions, not decisions:** the `2026-10-12` consent text goes live only after W4's 180-day deletion works; `DEMO_MODE=1` is set in Vercel before the frontend is merged.
