# ADR-018: Workflow-Native Bounded Multi-Agent Execution on Temporal

- **Status**: Accepted
- **Date**: 2026-12-14
- **Implements**: SDD §8.2 (`REQ-015`)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §8.5, `P2-GOV-004`, `P2-GOV-005`)

## Context

Running an autonomous multi-agent loop inside a single worker activity loses intermediate state on worker crash, holds worker RAM during HITL approvals, and makes tool interception opaque.

## Decision

Execute `agent.supervisor` and `agent.parallel_specialists` directly inside `WaspRunWorkflow`. Temporal workflow state stores the JSON-Schema validated **Shared Blackboard State**, `iteration_count`, `tool_call_count`, and cumulative `step_cost_usd`. Each LLM reasoning turn dispatches a `model-router` Activity; each tool invocation dispatches the corresponding capability Activity (`connector-worker`, `sandbox-service`, `retrieval-service`). Any tool annotated `mutating: true` or `destructive: true` is automatically intercepted by the interpreter to suspend for an inline `hitl.approval` Update or push a registered LIFO Saga compensation. Exceeding compile-time mandatory `max_iterations` (hard ceiling 25), `max_tool_calls`, `timeout_seconds`, or `max_step_cost_usd` halts deterministically and routes to the `on_bound_exceeded` edge.

## Consequences

- Mid-loop worker crashes resume from the exact turn without re-running prior LLM or tool calls.
- Every agent turn and tool decision is inspectable in the Visual Execution Inspector with deterministic HITL/Saga protection.
