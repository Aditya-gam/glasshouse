# LLM Gateway

> **Dependencies** (see `00-traceability.md`)
> - **Depends on:** `feasibility-and-cost.md` (model-slot map), `attributes-taxonomy.md` + `attack/output-schema.md` (the JSON contract), `overview.md` (separation rules)
> - **Consumed by:** every component that calls a model (`attack/*`, `measure/*`, `defend/*`, `prompts/*`), plus `02-architecture/*`, `05-backend/*`, `09-infra-devops/*`
> - **Hard invalidations:** changing the **slot map** or **separation rules** → update the proxy config; changing the **output schema** → update the Pydantic models
> - **Version:** v2 (2026-12-23: the `claude` profile, one total budget, no `instructor`)

## Role
One **OpenAI-compatible control plane** between the backend and every model backend (local Ollama, or Claude). It is the single chokepoint for **cost** (routing + caps), the **privacy boundary** (only the model call leaves our network), **rigor** (different slots → different models), and **instrumentation**. Remember the distinction: Ollama/cloud *run* the models; the gateway only *routes* to them.

## Decision: LiteLLM **Proxy** (self-hosted, Docker)
Chosen over the in-process SDK for **hard budget caps** (virtual keys) + an admin UI, and over OpenRouter for **privacy** (self-hosted; only the model call leaves the network; zero markup).
- Runs as its own Docker service alongside the API and workers.
- Holds **all provider keys centrally** (config-as-YAML); the app holds only the proxy's virtual key(s).
- The backend/workers call it via OpenAI-compatible HTTP at an internal `base_url` (a thin client, not the in-process SDK).

## Model slots & local/cloud profiles
- Named **slots** declared in the proxy config: `profiler`, `vlm`, `anonymizer` (editor), `adversary` (held-out **evaluator**), `feedback-adversary` (the editor refines against this one — held-out from the evaluator), `judge` (match **+ utility** judging; the two may share a model but must differ from the editor), `inpaint` (generative image slot for image remediation), `tagger` (optional). Slots map to defend roles in `defend/text-remediation.md` + `utility-preservation.md` + `image-remediation.md`.
- Each slot resolves to a model via the active **profile** (`GATEWAY_PROFILE`):
  - **`local`** (dev, $0): every slot → an Ollama model.
  - **`claude`** (paid): every text slot → a Claude model. `vlm` and `inpaint` have none until M4 and raise an error.
- The map lives in `app/gateway/slots.py` and `gateway/config*.yaml`; a change means updating both. There are no fallback chains: a silent switch of model would change what a result means.

| Slot | Model (2026-12-23) | USD per million tokens, in / out |
|---|---|---|
| `profiler` | `claude-sonnet-5` | 2 / 10 |
| `anonymizer` | `claude-opus-4-8` | 5 / 25 |
| `feedback_adversary` | `claude-opus-5-5` | 4 / 20 |
| `adversary` | `claude-sonnet-5-5` | 2 / 10 |
| `judge`, `tagger` | `claude-haiku-5-5` | 0.10 / 0.50 |

- **Before changing a model:** the pinned LiteLLM must know its price. A model without a price counts as free and the budget never stops it. LiteLLM 1.108.33 has no price for Claude 5.6.
- **Engine pin:** results are stored with prompt version, slot, model and effort, so calibration measured on one model is never applied to another.
- **Version pin:** the image is pinned by digest. LiteLLM 1.107.0 was backdoored on 2026-10-21, and a floating tag pointed at it.

## Budget caps — the spend ceiling
1. **The app's virtual key** has a budget of **60 USD in total**. It never resets, and it is valid for the text slots and the chat route only. `make gateway-key` issues it once.
2. **A spend limit in the Claude Console** on a workspace of its own, so that Anthropic stops the spending if the proxy's budget ever fails. Console limits are per calendar month.
3. **Job deadlines:** 30 minutes for an audit, 2 hours for an edit test.

Three keys, kept apart: the **Anthropic key** and the proxy's **master key** live only in `gateway/.env`, which only the proxy container reads. The app holds the **virtual key**, and refuses to start if it can read either of the other two.

## Structured output
- The client (`app/gateway/client.py`) sends our Pydantic schema with every call and validates the answer against it. `instructor` was removed on 2026-12-23.
- **Local Ollama slots:** constrained decoding against the full schema.
- **Settings:** Claude takes an **effort** and rejects a temperature; local models take a temperature. The proxy no longer drops settings that a model rejects.
- **Failure policy:** an answer that breaks the schema is asked for again, a bounded number of times. A refusal, a cut-off answer and a failed call each have their own error, which never contains the answer or the provider's text.

## Caching (cost lever, privacy-bounded)
- **Provider-native prompt caching** for the large shared system prompts / repeated context. Not used yet. One edit test sends the same posts up to 15 times per version, so it is worth measuring in the first real run, together with how much of the cost is output, which caching does not reduce.
- **Response caching (Redis):** *dev-only* for identical re-runs. **Privacy rule:** never cache across users; if used, key strictly by content hash within a single subject's run. Per-user response caching is risky → default off in production (revisit in `08-security-privacy/*`).

## Instrumentation
- The proxy emits per-call **tokens / cost / latency** → captured into `run_metrics` (the optimize loop).
- **No content logging:** request/response bodies are disabled in the proxy; only metadata is logged (privacy rule). LiteLLM writes failed calls, which can repeat the user's text, at level ERROR even so. Hence `LITELLM_LOG: CRITICAL`, and no error or spend logs in its database.
- Richer tracing (Langfuse/Helicone) is a roadmap add-on, not v1.

## Separation enforcement (operationalizing rigor)
The gateway is *where* editor ≠ judge ≠ adversary becomes real. The full **separation chain** (`defend/text-remediation.md` §1): `profiler` ≠ `anonymizer` ≠ `feedback-adversary` ≠ `adversary` (evaluator) ≠ `judge`. Enforce in config and **assert at startup** (fail fast on a forbidden collision). Two assertions matter most: the **evaluator `adversary` must differ from the `feedback-adversary`** (so the proof isn't graded by the model the edit was tuned to beat), and the `anonymizer` (editor) must differ from every adversary and judge. The match-`judge` and `utility`-judge may share a model with each other, but not with the editor.

## Resilience
Per-call timeouts and job deadlines. The app retries only an answer that breaks the schema; the proxy never retries, because a second layer would multiply the cost.

## Cross-references
- **`02-architecture/system-overview.md`** — add the **LiteLLM Proxy** as a component (Redis already present for the queue/cache).
- **`05-backend/modules/llm-gateway.md`** — the module is a **thin proxy client** (OpenAI client at `base_url`), not the in-process SDK.
- **`09-infra-devops/*`** — the Proxy is a Docker service with its YAML config; provider keys as secrets; budget-cap config; Redis.

## Deferred
- Langfuse/Helicone tracing (roadmap).
- Production response-caching policy → `08-security-privacy/*`.
