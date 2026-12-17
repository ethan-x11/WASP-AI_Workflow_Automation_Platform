# ADR-006: Temporal as the Durable Execution Substrate (Supersedes SDD ADR-001)

- **Status**: Accepted
- **Date**: 2026-12-14
- **Supersedes**: `ADR-001` (SDD §14.2 — Purpose-Built Orchestrator)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §8)

## Context

Building a crash-proof event-sourced orchestrator with lease reclamation, durable multi-month timers, replay semantics, and tenant-fair task queues from scratch in Python is the single highest schedule and correctness risk.

## Decision

Deploy self-hosted **Temporal Server** backed by PostgreSQL (`temporal` and `temporal_visibility` databases on the shared PostgreSQL 18 cluster). Implement one deterministic Python interpreter workflow (`WaspRunWorkflow` in `orchestrator-worker`) capable of executing any `wasp.ir/v1` graph. Side-effecting nodes execute as idempotent Activities on capability-specific task queues. Enable Temporal's GA **Task Queue Priority & Fairness** (`matching.enableFairness: true`, `matching.useNewMatcher: true`), passing `Priority(priority_key=tier, fairness_key=str(tenant_id), fairness_weight=weight)` on every run and activity.

## Consequences

- **Positive**: Built-in crash recovery, heartbeat leases, durable multi-month sleeps (`REQ-021`), zero-compute HITL suspension via Workflow Updates/Signals (`REQ-016`), and native workflow replay testing (`Replayer`).
- **Trade-off (History limits)**: Temporal enforces a ~51,200-event / 50 MB single-execution history limit. Mitigated by mandatory Claim-Check `PayloadCodec` offloading payloads >256 KB to `ObjectStorage` (`REQ-025`), Child Workflows for `map.parallel` fan-out, and automatic `workflow.continue_as_new()` at 10,000 events or 10 MB history carrying forward frontier, memoized outputs, and the LIFO saga stack.
- **Trade-off (Read model)**: Temporal history is opaque to UI queries. Mitigated by emitting step lifecycle projections to `run-service` (`runs.run_step_event`, monthly partitioned) powering the Visual Execution Inspector, FinOps attribution, metering, and `ReplayFromStep`.
- **Trade-off (50k steps/sec scale)**: Reaching 50,000 steps/sec (SDD §13.3) requires high-shard Temporal configuration (`numHistoryShards=4096`) and optional Cassandra/multi-node Postgres tuning (`RSK-101`, `P3-SCL-002`).
