# Flow — Defend Simulation

> **Depends on:** `04-ai-engine/defend/*`, `06-api/endpoints/remediations.md`, `ethics-and-tone.md` · **Version:** v3 (2026-12-23: counts instead of percentages)

The before/after moment: *"found in 5 of 5 attempts before, 0 of 5 after"*.

- **Entry:** from **Attribution** ("Break this inference") → `/defend/[code]`. **Not built yet:** nothing in the live app starts a remediation, so the screen shows "No tested edit". Who may start one, and how often, is open, because one test may cost several dollars (`launch-decisions.md`).
- Each option shows in how many of 5 attempts the value was found, before and after. The backend's `proven` decides the verdict. **No percentages**, also when the API sends them.
- The checker is called "a different Claude model", never "independent".
- An option can be proven with one find left; the screen then says "found in only 1 of 5 attempts". Results without counts say that they do not show whether the option works.
- Choose from the **privacy/utility frontier**: minimal generalization → stronger → remove → **[opt-in] decoy** (with its falsehood warning + **per-use confirm**). A decoy shows the false value it plants, and does not claim that the model believed it.
- **Advise-only:** "apply" = copy the rewrite / download the edited image; we **never** act on a platform.
- The **no-false-safety** note is persistent **and** shown prominently here (the riskiest moment for false comfort). An option that is not proven is to be treated as no change.
