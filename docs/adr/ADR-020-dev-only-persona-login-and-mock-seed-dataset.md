# ADR-020: Dev-Only Persona Login (`/dev-login`) & Isolated Mock Seed Dataset

- **Status**: Accepted
- **Date**: 2026-12-14
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §11.6, `P1-WEB-007`)

## Context

Exercising all 5 RBAC roles, multi-tenant RLS boundaries, HITL approval queues, LIFO saga rollbacks, Co-Builder diffs, and Inspector traces during local development and automated Playwright runs is slow and brittle if every test requires manual Keycloak logins and external SaaS/LLM API keys, yet dev shortcuts must never weaken production authentication or pollute regular dev tenants.

## Decision

- **Double-Gated Activation**: Mount `/dev-login`, `/api/dev-auth/*`, and `/api/v1/dev/*` **only** when BOTH `WASP_ENV == "dev"` AND `WASP_ENABLE_DEV_LOGIN == "true"` (default `false` in code; set `true` only in `.env.example` / `compose.override.yaml`). Both `api-gateway` and `apps/web` **refuse to start** (`DEV_AUTH_FORBIDDEN_IN_NON_DEV`) if `WASP_ENABLE_DEV_LOGIN=true` while `WASP_ENV != "dev"` or `WASP_AIRGAP_MODE == "true"`. *(Gating on `WASP_ENV` rather than `NODE_ENV` ensures Next.js standalone production-built containers running inside local `compose --profile core` still support dev testing while staging/prod containers stay hard-locked.)*
- **Dedicated Issuer & Tenant Isolation**: `api-gateway` mints dev-login bearer JWTs using a separate dev-only Ed25519 keypair (`iss="wasp-dev-login"`, `kid="dev-only-key"`), strictly allowlisted to the 6 predefined `dev_*` personas and 2 dedicated mock tenant UUIDs (`DEV_MOCK_TENANT_IDS`). A `dev-login` session can never touch real or Keycloak-backed tenants, yet still passes through the exact same `x-wasp-principal` → PostgreSQL RLS → OPA RBAC/ABAC → `iam.audit_log` execution path.
- **Isolated Mock Data & Upstreams**: `tools/dev-seed` (`just seed-dev`) idempotently seeds and resets rich mock workflows, runs, HITL tasks, sagas, RAG chunks, partitions, metering, and audit records strictly inside `DEV_MOCK_TENANT_IDS`, paired with a lightweight `mock-upstreams` container in `compose.override.yaml` so the full app is testable offline with zero external API keys.

## Consequences

- Instant 1-click persona switching and rich offline mock scenarios in local dev and Playwright tests.
- Zero production attack surface, proven by blocking CI security test `tests/security/test_dev_login_disabled_in_prod.py` (`RSK-111`).
