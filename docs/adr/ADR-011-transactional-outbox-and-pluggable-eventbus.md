# ADR-011: Transactional Outbox + Pluggable `EventBus` (Redis Streams → Kafka)

- **Status**: Accepted
- **Date**: 2026-12-14
- **Refines**: SDD `ADR-004` (Integration event transport)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §6.7, §6.9)

## Context

Microservices require reliable asynchronous delivery for audit logging, run-step read-model projections, usage metering, and notifications without dual-write inconsistencies or mandating Apache Kafka in local development.

## Decision

Every stateful service writes integration events into an `outbox` table inside the same PostgreSQL transaction as its business mutation. A leader-elected background relay (PostgreSQL advisory lock) publishes CloudEvents 1.0.2 JSON envelopes to the `EventBus` port. Consumers enforce idempotency via a transactional `inbox(consumer, event_id)` table. Default implementation is **Redis Streams** (`XADD`/`XREADGROUP`, consumer groups, poison-message DLQ stream). Phase 2 adds an **Apache Kafka (`aiokafka`)** adapter selectable via `WASP_EVENTBUS_BACKEND=kafka` with zero service code changes.

## Consequences

- Eliminates dual-write bugs and ensures at-least-once delivery with idempotent consumers.
- Keeps default Docker Compose lean (reuses Redis 8) while providing a seamless high-scale cutover to Kafka.
