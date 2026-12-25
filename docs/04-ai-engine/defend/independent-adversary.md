# Defend — The Held-Out Adversary (the proof)

> **Dependencies** (see `00-traceability.md`)
> - **Depends on:** `defend/overview.md` (the six safeguards; editor ≠ judge), `attack/text-inference.md` + `image-inference.md` (the pipeline it reuses), `attack/confidence-and-self-consistency.md` (N-run variance), `attack/output-schema.md` (what it emits), `measure/calibration.md` (calibrated before/after), `feasibility-and-cost.md` (adversary = capable slot, ≠ Profiler), `llm-gateway.md` (`adversary` slot + separation assertion)
> - **Consumed by:** `defend/text-remediation.md` + `image-remediation.md` (the result they must beat), `defend/attribution-ablation.md` (ablation is measured *against this adversary*), `defend/noise-floor-and-variance.md` (its N-run variance), `defend/utility-preservation.md` (paired with the privacy result), `07-frontend/user-flows/defend-simulation.md`, `03-data/database/tables/remediations.md`
> - **Hard invalidations:** changing the **adversary model or its pipeline** changes the proven before/after → re-run affected remediations; it has its **own calibration** (`engine_version` of the adversary slot), separate from the Profiler's.
> - **Version:** v2 (2026-12-22: Claude only, proof by counted attempts; the file keeps its old name so links work)

The safeguard that makes the whole Defend stage honest: a rewrite's success is measured by a **held-out adversary**, a different Claude model, re-attacking the edited content — **never** by the rewriter's self-report. If one model both edits and re-scores, the before/after is meaningless (it can hallucinate the drop or collude with itself). This is the operational core of *editor ≠ judge* and the field standard set by adversarial anonymization (FgAA, Staab et al., ICLR 2025).

## The falsifiable criterion
Success is **not** "confidence went down." Because the user knows their true attribute, success is *"a different Claude model can no longer find my actual value"*. It is counted (decided by Aditya, 2026-12-22):

> **Proven** = the true value is in the adversary's top-3 in at least **4 of 5** attempts on the original, and in at most **1 of 5** attempts on the edited version.

Model confidence plays no part. It rates how sure the model is of *any* answer, so it can rise when an edit makes the model sure of a wrong one.

If an edit does nothing, luck passes this rule at most 3.5% of the time for one option, and 8.9% when three options share one "before" (binomial, worst case at a 50% find rate, attempts assumed independent). It catches about 90% of real drops from 90% to 5%. "5 and 0" would miss more than half of those; "most before, not most after" would pass up to 25% of edits that do nothing.

---

## 1. What "held-out" means here (the decision)
All models are Claude (decided by Aditya, 2026-12-22): one company receives people's posts. The adversary is a **different Claude model** from the Profiler, the anonymizer, the feedback adversary and the judge. It is **not told what was changed**: each call reads one version, original or edited, and does not know there is another.

**What is lost by staying with one company.** An earlier version of this page required a different model *family*, because two families are less likely to share blind spots. That argument no longer applies. Claude models may share blind spots, so an edit that hides a value from two of them may not hide it from another company's model. Two consequences:
- Never call the adversary "independent". The accurate claim is *"a different Claude model that is not told what was changed"*.
- A result says what this one model could find. It is evidence about one adversary, and weaker evidence about others.

A panel that includes another company's model would address this. It needs a new decision and a new consent text, because that company would receive the posts too.

**Held-out from the feedback loop too.** If `text-remediation.md` refines edits using an FgAA-style adversary's *feedback*, the **evaluator adversary here must be a different model than that feedback adversary** — otherwise we'd grade the edit with the very model it was tuned to beat. This extends the gateway rule to: **evaluator-adversary ≠ feedback-adversary ≠ anonymizer ≠ judge ≠ profiler.**

**As capable as the threat.** A weak adversary makes a weak claim, so the adversary is no weaker than the Profiler that made the finding (`llm-gateway.md` lists the models); dev uses a local model. Under-powering the adversary would manufacture false "safety."

---

## 2. The adversary *is* the attack engine, through a different slot
It reuses the full attack pipeline — retrieval + inference + self-consistency (`text-inference.md`, `image-inference.md`, `confidence-and-self-consistency.md`) — resolved to the gateway **`adversary` slot** (a different model). Key constraints:
- **Blind.** Each call sees one version of the content, and never the edit diff or the attacker's reasoning. Fresh context, no leakage.
- **Same joint pass.** Each attempt asks for all 8 attributes, as an audit does, and only the target is counted. Asking for one attribute would cost less, but it would be a different attack from the one that made the finding.
- **Same pipeline before and after** (below) so the only thing that changes between the two measurements is the edited content.

---

## 3. The before/after protocol (fair because same adversary on both ends)
Because the adversary is a *different* model from the Profiler, a fair delta requires measuring **both** endpoints with **this** adversary — not "Profiler-before → adversary-after," which would confound the edit's effect with the model swap:

1. **Before** — the adversary attacks the **original** content 5 times → in how many attempts the true value was found. Measured once and shared by every option.
2. **After** — the same adversary attacks each **edited** version 5 times → the same count.
3. **Report** — both counts ("found in 5 of 5 attempts before, 0 of 5 after") and whether the rule is met.

Each attempt is an ensemble of 3 model calls. Fewer than 5 attempts prove nothing: if one attempt fails, the run fails and nothing is saved.

**Cost (estimated on 2026-12-23, not measured):** 60 adversary calls for one suggestion with three options, plus up to 60 cheaper probes to find the posts that matter. About 5 to 8 dollars per suggestion on Claude Sonnet 5.5.

The Profiler's original finding is what *triggered* remediation; the **proven** defense delta is this adversary's own before→after. Large divergence between the two is itself informative (cross-model disagreement) and surfaced, not hidden.

---

## 4. Single adversary for v1 — and the honesty boundary (the decision)
One strong, different-model adversary measures the result in v1. It is a baseline, not a guarantee, and it keeps defense affordable. A **panel** of 2–3 families — where a rewrite must beat *all* and the headline reports the *worst* (most-confident) adversary — is the roadmap **high-assurance** mode, most warranted for the at-risk persona's **location** claim.

**Never claim absolute safety** (`ethics-and-tone.md`): passing one adversary is **evidence, not proof**, of safety against all models; copies others already made (screenshots, archives) can't be recalled; a stronger or future adversary may still infer. The product states this plainly — especially for the at-risk persona, where false safety is actively harmful.

---

## 5. Separation enforcement (operationalized in the gateway)
The `adversary` slot **must** resolve to a different model than `profiler`, `anonymizer`, and `judge`; the gateway **asserts this at startup** (fail fast). Add the **evaluator-adversary ≠ feedback-adversary** assertion when `text-remediation.md` introduces a feedback adversary (gateway reconciliation note below).

---

## 6. Outputs, failure modes, open items
- **Emits:** the post-edit inference (same `output-schema.md`, `modality`, and the adversary's `engine_version`), and the counts before and after → consumed by the dashboard headline, `attribution-ablation.md` (ablation Δ is measured against *this* adversary), and the `remediations` table.
- **Failure modes:** adversary still recovers the true value → rewrite **failed**, surfaced honestly (no success claim); counts that miss the rule → "**not proven**," with the counts shown; adversary model unavailable → mark the validation **pending** (never silently fall back to same-model for a cited/safety claim).
- **Open params:** adversary model choice (≠ Profiler/anonymizer), re-attack N, top-k recovery threshold (default top-3), and the per-attribute panel escalation (roadmap).

## 7. Cross-references
- **`defend/text-remediation.md`** (when authored) — if it uses an FgAA-style feedback adversary to refine edits, that model must differ from the evaluator adversary here; the editor may consume adversary *feedback*, but the **proof** uses a held-out adversary.
- **`llm-gateway.md`** — extend the startup separation assertion to include **evaluator-adversary ≠ feedback-adversary** once the feedback adversary exists.
- **`defend/noise-floor-and-variance.md`** + **`attribution-ablation.md`** — both build directly on this adversary's N-run behavior; keep N and the adversary model consistent across them.
- **`research-sources.md`** — add the defense reference: Staab et al., "Large Language Models are Advanced Anonymizers" (FgAA, ICLR 2025, arXiv 2402.13846, `eth-sri/llmprivacy`). Fold into `00-index.md` reconciliation #6.
