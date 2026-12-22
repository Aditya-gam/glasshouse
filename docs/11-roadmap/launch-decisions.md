# Decisions before launch

> **Depends on:** `plans/write-paths.md`, `08-security-privacy/consent-flow.md` · **Consumed by:** M7 · **Version:** v1 (2026-12-22)

Open questions that only Aditya can settle. None blocks building; each has to be answered before real people use the app.

| # | Question | Recommendation | Why it matters |
|---|---|---|---|
| 1 | Keep a scrambled ID of a deleted login for 30 days, so a delayed Clerk event cannot recreate the account? | Keep it, and mention it in the privacy text | Otherwise a deleted person's email could, rarely, come back |
| 2 | Reword "private audit" and "Your data only", and mention the AI provider in the upload box? | Yes, all three | People read these before they agree or upload |
| 3 | Defend's before and after percentages are raw model confidence, not calibrated | Show only whether the value could still be found until the adversary model is calibrated; calibrate before launch | It is the product's main number and breaks the "calibrated only" rule |
| 4 | Database backups can restore a deleted account within their window | Shorten the window or keep `data_keys` out of it, then match the wording | The app says deleted data is "permanently unreadable, even to us" |
| 5 | Consent to an older policy version still allows runs after the text changes | Ask again before the next run | People should have agreed to the current text |
| 6 | The consent text must name the actual AI providers | New policy version at M7 | Incomplete transparency otherwise |

**Release conditions, not decisions:** the `2026-10-12` consent text goes live only after W4's 180-day deletion works; `DEMO_MODE=1` is set in Vercel before the frontend is merged.
