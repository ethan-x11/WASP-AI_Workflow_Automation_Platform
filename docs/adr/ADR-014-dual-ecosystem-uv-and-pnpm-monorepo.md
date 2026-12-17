# ADR-014: Dual-Ecosystem Monorepo (`uv` Workspace + `pnpm` Workspace)

- **Status**: Accepted
- **Date**: 2026-12-14
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §4)

## Context

Sharing Python libraries across 18 microservices and sharing generated IR and OpenAPI TypeScript packages across `apps/web` requires deterministic lockfiles and fast Docker layer caching.

## Decision

Use a single `uv` workspace at root `pyproject.toml` (`libs/*`, `services/*`, `tools/*`, single `uv.lock`) and a `pnpm` workspace via Corepack at root `pnpm-workspace.yaml` (`apps/*`, `packages/*`, single `pnpm-lock.yaml`). Migrate `apps/web` from legacy `yarn 1.22.22` to `pnpm` in `P1-FND-001` and remove `apps/web/yarn.lock`.

## Consequences

- Deterministic frozen installs (`uv sync --frozen`, `pnpm install --frozen-lockfile`) across local dev, Docker builds, and CI.
- Supply-chain protection via pnpm `allowBuilds` allowlisting and `uv.lock` hashes.
