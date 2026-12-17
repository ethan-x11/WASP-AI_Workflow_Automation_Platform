# WASP — Pinned Versions & Toolchain Registry

Every runtime, package, and infrastructure dependency version below was verified against official registries and local lockfiles (`uv.lock`, `pnpm-lock.yaml`) per `WASP-DEV-001 §5.1`.

| Last Verified | Verification Policy |
| --- | --- |
| `2026-12-15` | Exact hashes locked in `uv.lock` and `pnpm-lock.yaml`; container images pinned by `@sha256:` digest in Helm/release manifests |

---

## 1. Local & CI Toolchains

| Tool | Pinned / Verified Version | License | Source Registry / Reference | Notes |
| --- | --- | --- | --- | --- |
| Python (CPython) | `3.15.2` (target `>=3.15,<3.16`; `3.15.3` latest stable) | PSF-2.0 | https://www.python.org/downloads/ | Standard GIL build (`ADR-007`). `3.14.10` fallback allowed per-service only for lagging C-extension wheels |
| `uv` | `0.13.13` | Apache-2.0 / MIT | https://pypi.org/project/uv/ | Python workspace & lockfile manager (`uv sync --frozen`) |
| Node.js | `26.14.0` (container runtime `node:22.24.0-alpine`) | MIT | https://nodejs.org/ | Next.js 16 BFF & workspace tooling |
| `pnpm` | `12.29.0` | MIT | https://www.npmjs.com/package/pnpm | Managed via `packageManager` + Corepack (`pnpm install --frozen-lockfile`) |
| `just` (`rust-just`) | `1.59.0` | CC0-1.0 | https://pypi.org/project/rust-just/ | Cross-platform task runner (`justfile`) |
| Buf CLI (`@bufbuild/buf`) | `1.76.0` | Apache-2.0 | https://www.npmjs.com/package/@bufbuild/buf | Protobuf linting, breaking-change detection & codegen (`pnpm exec buf`) |
| Docker Engine / Desktop | `29.10.1` | Apache-2.0 | https://docs.docker.com/ | BuildKit + `buildx` multi-arch container builds |

---

## 2. Python Workspace Dependencies (Locked in `uv.lock`)

| Package | Locked Version | License | Source | Purpose |
| --- | --- | --- | --- | --- |
| `ruff` | `0.17.7` | MIT | https://pypi.org/project/ruff/ | Python linter & formatter |
| `mypy` | `2.4.1` | MIT | https://pypi.org/project/mypy/ | Strict static type checker (`--strict`) |
| `pytest` | `9.2.0` | MIT | https://pypi.org/project/pytest/ | Unit, contract, integration & E2E runner |
| `pytest-asyncio` | `1.5.0` | Apache-2.0 | https://pypi.org/project/pytest-asyncio/ | Async test support (`asyncio_mode = "auto"`) |
| `import-linter` | `2.17` | BSD-2-Clause | https://pypi.org/project/import-linter/ | Hexagonal architecture boundary enforcement |
| `pre-commit` | `4.7.0` | MIT | https://pypi.org/project/pre-commit/ | Local & CI git hook verification |
| `pyyaml` | `6.0.4` | MIT | https://pypi.org/project/PyYAML/ | Canonical IR & config YAML parsing |
| `protobuf` | `7.37.0` | BSD-3-Clause | https://pypi.org/project/protobuf/ | Protobuf runtime (`libs/wasp-proto`) |
| `grpcio` | `1.86.1` | Apache-2.0 | https://pypi.org/project/grpcio/ | Internal `grpc.aio` RPC transport |
| `grpcio-tools` | `1.86.1` | Apache-2.0 | https://pypi.org/project/grpcio-tools/ | Offline `protoc` + gRPC Python generator |
| `grpcio-status` | `1.86.1` | Apache-2.0 | https://pypi.org/project/grpcio-status/ | Rich `google.rpc.Status` / `ErrorInfo` mapping |
| `grpcio-health-checking` | `1.86.1` | Apache-2.0 | https://pypi.org/project/grpcio-health-checking/ | Standard `grpc.health.v1` probes |
| `googleapis-common-protos` | `1.76.0` | Apache-2.0 | https://pypi.org/project/googleapis-common-protos/ | `google.rpc` standard protobuf types |
| `mypy-protobuf` | `5.1.0` | Apache-2.0 | https://pypi.org/project/mypy-protobuf/ | Strict `.pyi` stub generation for protobuf/gRPC |
| `types-protobuf` | `7.35.1.20261122` | Apache-2.0 | https://pypi.org/project/types-protobuf/ | Mypy stubs for `google.protobuf` |
| `grpc-stubs` | `1.53.0.6` | MIT | https://pypi.org/project/grpc-stubs/ | Mypy stubs for `grpc` / `grpc.aio` |
| `pydantic` | `2.14.4` | MIT | https://pypi.org/project/pydantic/ | Strict boundary schemas & Canonical IR models |
| `pydantic-settings` | `2.16.4` | MIT | https://pypi.org/project/pydantic-settings/ | Fail-fast service environment configuration |
| `structlog` | `26.1.0` | Apache-2.0 / MIT | https://pypi.org/project/structlog/ | Structured JSON logging + inline secret scrubber |
| `cryptography` | `51.0.1` | Apache-2.0 / BSD-3-Clause | https://pypi.org/project/cryptography/ | Offline Ed25519 license verification & AES-GCM |
| `fastapi` | `0.168.1` | MIT | https://pypi.org/project/fastapi/ | Async health probes & REST/SSE APIs |
| `uvicorn` | `0.57.0` | BSD-3-Clause | https://pypi.org/project/uvicorn/ | ASGI server |
| `opentelemetry-sdk` | `1.46.1` | Apache-2.0 | https://pypi.org/project/opentelemetry-sdk/ | OTLP 1.12.0 traces, metrics & scrubbing span processor |
| `httpx` | `0.29.0` | BSD-3-Clause | https://pypi.org/project/httpx/ | Async HTTP client, JWKS fetch & ASGI test transport |
| `pytest-cov` | `7.1.0` | MIT | https://pypi.org/project/pytest-cov/ | Line & branch coverage gates |
| `sqlalchemy` | `2.1.10` | MIT | https://pypi.org/project/SQLAlchemy/ | Async ORM + PostgreSQL RLS session layer |
| `asyncpg` | `0.32.0` | Apache-2.0 | https://pypi.org/project/asyncpg/ | High-performance PostgreSQL 18 async driver |
| `greenlet` | `3.5.6` | MIT | https://pypi.org/project/greenlet/ | Async coroutine bridge required by SQLAlchemy asyncio |
| `alembic` | `1.20.1` | MIT | https://pypi.org/project/alembic/ | Forward-only per-service schema migrations & RLS DDL helpers |
| `uuid-utils` | `1.3.0` | BSD-3-Clause | https://pypi.org/project/uuid-utils/ | Monotonic UUIDv7 primary keys (§6.8) |
| `PyJWT` | `2.15.1` | MIT | https://pypi.org/project/PyJWT/ | EdDSA internal principal JWT signing & JWKS verification |
| `testcontainers` | `4.15.0` | Apache-2.0 | https://pypi.org/project/testcontainers/ | Ephemeral PostgreSQL 18 & infrastructure integration tests |
| `aioboto3` | `15.5.0` | Apache-2.0 | https://pypi.org/project/aioboto3/ | Async S3 and MinIO operations |
| `botocore` | `1.40.61` | Apache-2.0 | https://pypi.org/project/botocore/ | S3 signing, timeouts and client errors |
| `redis` | `8.2.1` | MIT | https://pypi.org/project/redis/ | Async Redis Streams and Lua coordination |
| `temporalio` | `1.38.0` | MIT | https://pypi.org/project/temporalio/ | Temporal SDK and local time-skipping environment (`ADR-006`) |
| `respx` | `0.23.1` | BSD-3-Clause | https://pypi.org/project/respx/ | Strict HTTPX request mocks |
| `hypothesis` | `6.174.1` | MPL-2.0 | https://pypi.org/project/hypothesis/ | Deterministic property-based testing for Canonical IR, CEL, Patch Guard & Sagas |
| `jsonschema` | `4.26.0` | MIT | https://pypi.org/project/jsonschema/ | JSON Schema Draft 2020-12 & strict `FormatChecker` validation (`libs/wasp-ir`) |
| `jsonpatch` | `1.49` | BSD-3-Clause | https://pypi.org/project/jsonpatch/ | RFC 6902 workflow patches and JSON Pointer handling (`libs/wasp-ir`) |
| `types-jsonschema` | `4.26.0.20261006` | Apache-2.0 | https://pypi.org/project/types-jsonschema/ | Strict mypy type stubs for `jsonschema` |
| `cel-python` | `0.5.0` | Apache-2.0 | https://pypi.org/project/cel-python/ | Sandboxed CEL condition & compute expression evaluator (`libs/wasp-ir`, `ADR-015`) |
| `lark` | `1.3.1` | MIT | https://pypi.org/project/lark/ | Parser AST substrate used by `cel-python` |
| `aiosmtplib` | `5.1.3` | MIT | https://pypi.org/project/aiosmtplib/ | Async SMTP client for HITL & incident email delivery (`services/notifier`) |
| `jinja2` | `3.1.6` | BSD-3-Clause | https://pypi.org/project/Jinja2/ | Sandboxed notification template rendering (`services/notifier`) |
| `sqlglot` | `30.40.0` | MIT | https://pypi.org/project/sqlglot/ | Parameterized SQL AST inspection & read-only proxy (`libs/wasp-connector-sdk`) |

### Verified Target Backend Libraries (Pinned as Services Are Added in Waves 1.1–1.6)

| Package | Verified Stable (Dec 2026) | License | Source | Notes |
| --- | --- | --- | --- | --- |
| `litellm` | `1.113.4` | MIT | https://pypi.org/project/litellm/ | Exact pin + hash in `model-router`, `telemetry=False` (`ADR-010`) |

---

## 3. Frontend & TypeScript Workspace Dependencies (Locked in `pnpm-lock.yaml`)

| Package | Locked / Verified Version | License | Source | Notes |
| --- | --- | --- | --- | --- |
| `next` | `16.5.1` | MIT | https://www.npmjs.com/package/next | App Router BFF (`apps/web/app/`, strictly no `src/`) |
| `react` / `react-dom` | `19.3.1` | MIT | https://www.npmjs.com/package/react | UI runtime |
| `tailwindcss` / `@tailwindcss/turbopack` | `4.3.3` | MIT | https://www.npmjs.com/package/tailwindcss | Styling & semantic dual-theme tokens |
| `eslint` / `eslint-config-next` | `10.x` / `16.5.1` | MIT | https://www.npmjs.com/package/eslint-config-next | Lint rules |
| `typescript` | `5.x` (`5.9.3`) | Apache-2.0 | https://www.npmjs.com/package/typescript | Strict TS compilation |
| `zod` | `4.6.7` | MIT | https://www.npmjs.com/package/zod | Runtime TypeScript validation for `@wasp/ir-types` (`ADR-013`) |
| `vitest` | `4.1.12` | MIT | https://www.npmjs.com/package/vitest | TypeScript unit & contract test runner |
| `json-schema-to-typescript` | `15.0.4` | MIT | https://www.npmjs.com/package/json-schema-to-typescript | Generates `packages/ir-types/src/types.ts` from `schemas/wasp.ir.v1.json` |
| `json-schema-to-zod` | `2.8.1` | ISC | https://www.npmjs.com/package/json-schema-to-zod | Generates `packages/ir-types/src/zod.ts` from `schemas/wasp.ir.v1.json` |
| `js-yaml` | `4.3.3` | MIT | https://www.npmjs.com/package/js-yaml | YAML parsing for SDD §5.1 IR contract tests |
| `@xyflow/react` *(P1-WEB-002 target)* | `13.0.3` | MIT | https://www.npmjs.com/package/@xyflow/react | 60 FPS visual workflow canvas |
| `better-auth` *(P1-WEB-001 target)* | `1.7.30` | MIT | https://www.npmjs.com/package/better-auth | Keycloak OIDC BFF client (`ADR-009`) |
| `zustand` *(P1-WEB-002 target)* | `5.1.0` | MIT | https://www.npmjs.com/package/zustand | Client canvas/editor store |
| `@tanstack/react-query` *(P1-WEB-001 target)* | `5.108.7` | MIT | https://www.npmjs.com/package/@tanstack/react-query | Client server-state synchronization |

---

## 4. Local infrastructure images

[`compose.yaml`](../compose.yaml) pins each image by digest.

| Component | Version | License | Notes |
| --- | --- | --- | --- |
| PostgreSQL + `pgvector` | `18.7` + `1.0.0` | PostgreSQL | Schema-per-service + RLS + Temporal/Keycloak DBs |
| Temporal Server + UI | `1.29.3` + `2.60.1` | MIT | Fair matching enabled (`ADR-006`) |
| Keycloak | `26.8.2` | Apache-2.0 | OIDC/SAML IdP (`ADR-009`) |
| Redis | `8.12.2` | AGPL-3.0 / RSALv2 | Streams EventBus, locks, rate limits, budgets |
| MinIO | `2025.7.23` | AGPL-3.0 | Local S3 storage using the Bitnami legacy image |
| OpenBao | `2.7.3` | MPL-2.0 | Local KV v2 and Transit |
| OPA | `1.23.2-debug` | Apache-2.0 | Rego v1 with default deny |
| Envoy | `1.37.11` | Apache-2.0 | Local HTTP reverse proxy |
| Mailpit | `1.35.1` | MIT | Local SMTP capture |

---

## 5. Python 3.14 Wheel-Lag Exceptions (`ADR-007`)

*None active as of `2026-12-15`.* Any service temporarily pinning `wasp/python-base:3.14` must record its package name, upstream wheel issue link, and removal target here.
