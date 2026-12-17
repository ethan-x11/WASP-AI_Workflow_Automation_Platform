# ADR-010: LiteLLM In-Process SDK Inside `model-router` Wrapped by WASP Governance

- **Status**: Accepted
- **Date**: 2026-12-14
- **Implements**: SDD §8.1 (`REQ-013`, `REQ-014`)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, `P1-AI-002`)

## Context

Supporting OpenAI, Anthropic, Google Gemini, self-hosted vLLM, and local Ollama requires normalizing rapidly changing provider APIs while enforcing enterprise governance that standalone proxy tools do not guarantee.

## Decision

Embed **`litellm` Python SDK** (`litellm.acompletion`, `litellm.aembedding`) directly in-process inside `model-router`—**never** deploy the standalone LiteLLM proxy server. Pin `litellm` by exact version and hash in `uv.lock`, set `litellm.telemetry = False`, and prohibit third-party LiteLLM callbacks. WASP owns all governance around every call: named routing policies, sliding-window provider circuit breakers, ordered fallback chains (<500 ms failover), fail-closed Presidio+regex PII Guard, pre-call FinOps budget ledger, provider capability shims (`model_router/providers/*.py` handling Anthropic `stop_reason: refusal`, Gemini stateless `store=false`, vLLM `xgrammar`, and blocking Ollama Cloud for structured-output nodes), post-call Draft 2020-12 JSON Schema validation with max-2 repair retries, and authoritative cost calculation from WASP's versioned rate card.

## Consequences

- Rapid multi-provider coverage while retaining deterministic WASP control over security, structured outputs, circuit breakers, and cost attribution.
- Mitigates LiteLLM supply-chain churn through hash pinning and recorded-fixture contract tests (`RSK-104`).
