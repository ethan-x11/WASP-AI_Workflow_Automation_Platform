# ADR-007: All-Python 3.15 Microservices with Hexagonal Boundaries

- **Status**: Accepted
- **Date**: 2026-12-14
- **Supersedes**: Language selections in SDD §6.1, §10.1, §11.1
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §6.1)

## Context

SDD §6.1, §10.1, and §11.1 mix Rust, Go, TypeScript, and Python across backend services. The engineering team standardizes on Python latest (`3.15.x`) across all backend APIs, workers, connectors, and adapters.

## Decision

Build all 18 backend services in Python 3.15 using `asyncio`, FastAPI (REST edges), `grpc.aio` (internal RPCs), and Pydantic v2. Translate SDD §11.1 Go interfaces (`ObjectStorageAdapter`, `SecretVaultAdapter`, `ModelEndpointAdapter`) into async `typing.Protocol` ports in `libs/wasp-adapters`. Do **not** assume free-threaded (no-GIL) Python; isolate CPU-bound tasks (sandbox scripts, OCR/document parsing, Rust/Go batch jobs) in dedicated services/containers.

### Python 3.15 Wheel Exception Clause

If a third-party C-extension dependency (such as `spaCy` inside Presidio) lacks published Python 3.15 wheels at build time, that individual service may inherit `wasp/python-base:3.14` and document the pin and upstream tracker URL in `docs/versions.md`. All other services stay on `3.15`.

## Consequences

- Unified toolchain, shared libraries (`libs/wasp-*`), and single CI quality matrix (`ruff`, `mypy --strict`, `import-linter`, `pytest`).
- Hexagonal architecture (`api -> application -> domain`) is enforced statically via `import-linter`.
