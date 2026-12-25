# Module — `gateway/` (LLM gateway client)

> **Depends on:** `04-ai-engine/llm-gateway.md` (the Proxy), `output-schema.md` + `output-formats.md` (the contract) · **Consumed by:** all services that call a model · **Hard invalidations:** slot/separation change → proxy config + startup assertion · **Version:** v2 (thin proxy client — supersedes the in-process gateway)

A **thin client** to the self-hosted **LiteLLM Proxy** — not an in-process SDK.

- **`client.py`** — an OpenAI-compatible client pointed at the proxy's internal `base_url`, holding only the proxy **virtual key**. The proxy owns provider keys, routing and the budget.
- **Structured output** — every call sends the **emission Pydantic model** (`output-schema.md`) and validates the answer against it; a bounded number of repeats, then an error that names the slot and at most an HTTP status. (`instructor` was removed on 2026-12-23.)
- **`slots.py`** — named slots (`profiler`, `vlm`, `anonymizer`, `feedback_adversary`, `adversary`, `judge`, `inpaint`, `tagger`) resolved by the active profile (`local` or `claude`). **Checked at start-up, in the API and the worker:** the five slots of the separation chain are different models, and no provider or master key is readable by the app.
- **Settings** — Claude slots send an effort, local slots a temperature.
- **No content logging** — request/response bodies disabled; only `run_metrics` (tokens/cost/latency).

The module is the *operationalization* of `04-ai-engine/llm-gateway.md`; the proxy is a Docker service (`09-infra-devops/*`).
