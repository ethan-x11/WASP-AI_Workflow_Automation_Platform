# ADR-012: Tiered `SandboxRuntime` Port (gVisor Default, Dev-Only Hardened Docker, Phase 3 Firecracker)

- **Status**: Accepted
- **Date**: 2026-12-14
- **Amends**: SDD `ADR-002` (Tiered Sandbox Runtime)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, `P1-AI-001`, `P3-SBX-001`..`005`)

## Context

Untrusted user-authored or AI-generated Python/TS scripts cannot safely run in standard shared-kernel Docker containers in production, yet Windows Docker Desktop lacks `/dev/kvm` and `runsc`.

## Decision

`sandbox-service` routes execution through a `SandboxRuntime` protocol with three backends:
1. **`gvisor`** (`runsc` systrap container runtime on Linux / K8s `RuntimeClass: gvisor`) — **mandatory default whenever `WASP_ENV != dev`**.
2. **`docker-dev`** (plain Docker hardened with `--network` isolated to egress-proxy or `none`, `--read-only`, `--cap-drop ALL`, `--security-opt no-new-privileges`, default seccomp, `--pids-limit 64`, strict CPU/RAM caps, UID `10001`, size-capped `/tmp` tmpfs) — **hard-refuses to start unless `WASP_ENV=dev`**.
3. **`firecracker`** (Phase 3 KVM microVMs with pre-warmed <150 ms snapshot pool and zero cross-tenant reuse).

Inline TypeScript runs in permission-scoped **Deno** (`--deny-read --deny-write --deny-env --deny-run`, allowlisted `--allow-net` via egress proxy) inside the same runtime boundary. Inline SQL never spawns a sandbox; it executes via a parameterized async DB proxy policed by `sqlglot` AST rules.

## Consequences

- Smooth Windows Docker Desktop development without compromising Linux/Kubernetes production isolation.
- Mandatory Linux CI escape suites validate `gvisor` and `firecracker` boundaries (`RSK-105`).
