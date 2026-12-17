# ADR-016: Offline Ed25519-Signed License File & Event-Driven Metering (No Billing)

- **Status**: Accepted
- **Date**: 2026-12-14
- **Implements**: SDD §2.2, §2.3
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, `P1-CTL-004`)

## Context

SDD §2 defines Self-Hosted Core (Apache 2.0), Enterprise BYOC, and Air-Gapped Regulated editions plus commercial usage metering units, without requiring an integrated payment processor.

## Decision

`metering` ingests usage events (Billable Node Transitions excluding transient 5xx retries, sandbox/OCI compute-seconds, active builder seats, LLM token/USD spend) and serves tenant/period reports. Edition feature flags (`core`, `enterprise_byoc`, `air_gapped`) are unlocked via an **offline Ed25519-signed license file** verified against a public key compiled into `libs/wasp-common`—requiring zero outbound network calls for air-gapped deployments. Absence of a license runs `core` features. No Stripe or payment billing integration is built.

## Consequences

- Works identically in connected, BYOC, and zero-egress air-gapped enclaves.
- Clean separation between usage metering and external commercial billing systems.
