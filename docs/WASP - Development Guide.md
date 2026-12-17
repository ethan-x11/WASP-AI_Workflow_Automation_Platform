# WASP — End-to-End Development Guide for Coding Agents

| Field                             | Value                                                                                                                                                                       |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document ID**             | `WASP-DEV-001`                                                                                                                                                            |
| **Version**                 | `1.0.0`                                                                                                                                                                   |
| **Date**                    | `2026-12-14`                                                                                                                                                              |
| **Implements**              | `WASP-SDD-001` v1.0.0-RC1 ([WASP - Software Definition Document.md](<./WASP%20-%20Software%20Definition%20Document.md>)) and [System Ideation.md](<./System%20Ideation.md>) |
| **Design Interview Record** | [QnA.md](./QnA.md)                                                                                                                                                          |
| **Audience**                | Autonomous coding agents and human reviewers building WASP end-to-end across Phases 1, 2, and 3                                                                             |
| **Status**                  | Approved implementation specification. Decisions below are binding unless superseded by a formal ADR                                                                        |

---

## Table of Contents

- [0. How to Use This Guide (Read First)](#0-how-to-use-this-guide-read-first)
- [1. Binding Decisions &amp; Deviations from the SDD](#1-binding-decisions--deviations-from-the-sdd)
- [2. Architecture Decision Records (ADR-006 – ADR-020)](#2-architecture-decision-records-adr-006--adr-020)
- [3. System Architecture](#3-system-architecture)
- [4. Repository Layout](#4-repository-layout)
- [5. Technology Stack &amp; Version Pinning Policy](#5-technology-stack--version-pinning-policy)
- [6. Cross-Cutting Engineering Conventions](#6-cross-cutting-engineering-conventions)
- [7. Canonical IR `wasp.ir/v1` — Implementation Spec](#7-canonical-ir-waspirv1--implementation-spec)
- [8. Durable Execution on Temporal — Implementation Spec](#8-durable-execution-on-temporal--implementation-spec)
- [9. Service Data Ownership &amp; Core Schemas](#9-service-data-ownership--core-schemas)
- [10. API Surfaces (REST, gRPC, CloudEvents, Connectors)](#10-api-surfaces-rest-grpc-cloudevents-connectors)
- [11. Frontend (`apps/web`, Next.js 16) Architecture](#11-frontend-appsweb-nextjs-16-architecture)
- [12. Docker, Compose, Helm &amp; Release Engineering](#12-docker-compose-helm--release-engineering)
- [13. CI/CD Pipelines &amp; Developer Automation (`justfile`)](#13-cicd-pipelines--developer-automation-justfile)
- [14. Delivery Backlog — Phase 1 (Core Durable Studio MVP)](#14-delivery-backlog--phase-1-core-durable-studio-mvp)
- [15. Delivery Backlog — Phase 2 (Enterprise Governance, GitOps &amp; Governed RAG)](#15-delivery-backlog--phase-2-enterprise-governance-gitops--governed-rag)
- [16. Delivery Backlog — Phase 3 (Scale, Air-Gapped &amp; Polyglot Data DAGs)](#16-delivery-backlog--phase-3-scale-air-gapped--polyglot-data-dags)
- [17. Requirements Traceability Matrix (`REQ-001` – `REQ-029`)](#17-requirements-traceability-matrix-req-001--req-029)
- [18. Implementation Risk Register (`RSK-101` – `RSK-111`)](#18-implementation-risk-register-rsk-101--rsk-111)
- [19. Appendices](#19-appendices)

---

## 0. How to Use This Guide (Read First)

### 0.1 Precedence of Instructions

When working in this repository, resolve conflicts in strict descending priority:

1. **Explicit user instructions** in the active conversation.
2. **Root [`AGENTS.md`](../AGENTS.md)**: workspace engineering rules (mode confirmation, change hygiene, fault handling, deterministic tests, security defaults, confirmation before destructive commands).
3. **Nested [`apps/web/AGENTS.md`](../apps/web/AGENTS.md)**: Next.js 16 agent rules. **Mandatory**: read relevant guides in `apps/web/node_modules/next/dist/docs/` before writing or editing Next.js code (`middleware.ts` is now `proxy.ts`, `cacheComponents: true` is active, standalone builds copy `.env*` if not scrubbed). Keep auto-generated Next.js blocks intact.
4. **This guide (`WASP-DEV-001`)**: authoritative *how-to-build* blueprint, contracts, schemas, ADRs, and ordered task backlog.
5. **The SDD (`WASP-SDD-001`)**: authoritative *product requirements* (`REQ-001`..`REQ-029`, Journeys 1–4, SLOs). Wherever this guide intentionally diverges from the SDD, the deviation is documented explicitly in §1 and §2.

### 0.2 Coding Agent Execution Loop (Per Task)

All 116 tasks carry unique IDs (`P1-FND-001` … `P3-VER-005`) tracked in [`Checkpoints.md`](../Checkpoints.md). Execute each task using this exact loop:

1. **Select**: Pick the lowest-numbered unchecked task (`[ ]`) in [`Checkpoints.md`](../Checkpoints.md) whose `Depends on` tasks are all marked `[x]`. Independent tasks within the same wave may be parallelized across isolated workspaces/branches.
2. **Read**: Read the task card, all referenced sections of this guide, and every cited SDD `REQ-*` ID.
3. **Contract-First**: If the task introduces or changes a `.proto` contract, `wasp.ir/v1` model, REST endpoint, CloudEvent payload, or DB table, update the contract source of truth first and run the matching codegen recipe (`just gen-proto`, `just gen-ir`, `just gen-api`, `just gen-events`).
4. **Implement**: Write clean, strongly typed, single-responsibility code adhering to §6. Keep diffs tightly scoped to the task card's files. Use Conventional Commits referencing the task ID (e.g., `feat(orchestrator): add LIFO saga compensation stack [P1-ORC-003]`).
5. **Verify**: Run unit tests, contract tests, integration tests (testcontainers), linters, type-checkers, and codegen drift checks (`just verify <scope>`). For tasks with runtime surfaces, verify container build and `docker compose --profile <profile> up` healthchecks.
6. **Record**: Update [`Checkpoints.md`](../Checkpoints.md) with `[x]`, completion date, commit SHA, exact verification command output summary, and any approved deviations.
7. **Escalate**: Pause and ask the user before introducing any unapproved infrastructure component, copyleft/BSL dependency, destructive schema migration, or security-boundary change.

### 0.3 Universal Definition of Done (DoD)

Every task is **not done** until all applicable items pass:

- [ ] Every acceptance criterion on the task card is satisfied and proven by automated tests (happy path + failure/edge-case path).
- [ ] Static gates pass with zero errors: `ruff check`, `ruff format --check`, `mypy --strict`, `import-linter` (Python); `eslint`, `tsc --noEmit` (TypeScript); `buf lint` & `buf breaking` (Protobuf).
- [ ] Generated artifacts (`libs/wasp-proto`, `schemas/wasp.ir.v1.json`, `packages/ir-types`, `packages/api-client`, `schemas/events`) are freshly generated and clean (`git diff --exit-code` after codegen).
- [ ] Any new environment variable is validated by `pydantic-settings` / Zod at startup, documented in `.env.example` (non-secret dev value) and the service `README.md`.
- [ ] All error paths raise typed `WaspError` / `ErrorCode` (§6.2, Appendix A). Zero secrets or PII appear in logs, error details, or OTel spans.
- [ ] Database changes ship as forward-only Alembic migrations with `FORCE ROW LEVEL SECURITY` on every tenant-scoped table (§6.3), verified on both an empty DB and an upgrade from the prior revision.
- [ ] Service Dockerfile builds cleanly (non-root UID `10001`, read-only rootfs compatible), passes `hadolint`, and reaches healthy `/healthz` + `/readyz` under Compose.
- [ ] [`Checkpoints.md`](../Checkpoints.md) is updated.

### 0.4 Hard Prohibitions (Never Violate)

- **Never** create a `src/` folder inside `apps/web/`. Next.js App Router lives directly at `apps/web/app/`, with `components/`, `lib/`, `stores/`, `hooks/`, and `proxy.ts` at `apps/web/` root. *(Python services under `services/*` and `libs/*` DO use the standard Python `src/` layout—this prohibition is strictly for Next.js.)*
- **Never** let the browser invoke Python backend services directly. All browser traffic flows through Next.js BFF Route Handlers / Server Actions (public `/hooks/*` webhooks route via Envoy directly to `event-ingress`).
- **Never** call external LLM APIs outside `model-router`, vector databases outside `retrieval-service`, or secret vaults outside `secrets-broker`.
- **Never** execute non-deterministic I/O, `datetime.now()`, `random`, or direct network calls inside Temporal workflow code (`orchestrator-worker` workflow definitions; §8.2).
- **Never** implement post-filtering on vector search results (SDD ADR-005). Every vector query must enforce index-level `SecurityContext` pre-filtering.
- **Never** bypass or downgrade a fail-closed security control (PII Guard, FinOps budget gate, PostgreSQL RLS, IR Patch Guard, `WASP_ENV=dev` guard on `docker-dev` sandbox) to make a test green.
- **Never** enable `WASP_ENABLE_DEV_LOGIN=true` or mount `/dev-login`, `/api/dev-auth/*`, or `/api/v1/dev/*` when `WASP_ENV != "dev"` or `WASP_AIRGAP_MODE == "true"`, and never permit a `dev-login` session to access non-mock tenants.
- **Never** commit `.env`, plaintext secrets, private keys, or build artifacts (`.next/`, `.venv/`, `dist/`).
- **Never** run destructive Git/DB/Docker commands (`git reset --hard`, `docker volume rm`, `DROP SCHEMA`, force-push) without explicit user confirmation.

---

## 1. Binding Decisions & Deviations from the SDD

All 25 decisions below were locked during the `/grill-me` design interview ([QnA.md](./QnA.md) Q1–Q20, Q5b, Q6b, plus Q21–Q23 and dev-testing login follow-up). They are binding across all three phases.

| ID            | Topic                                           | Binding Decision                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | SDD Deviation / Impact                                                                                                                             |
| ------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **D1**  | Scope                                           | All 3 SDD phases (**Phase 1 MVP**, **Phase 2 Enterprise Governance/RAG**, **Phase 3 Scale/Air-Gap/Batch DAGs**) are specified and built in equal, full task-level detail (116 tasks).                                                                                                                                                                                                                                                                                                                                                                                                      | Matches SDD §14.1.                                                                                                                                |
| **D2**  | Backend language                                | **Python 3.15** (`3.15.3+`, `asyncio`) for all backend microservices. A single service may temporarily pin Python `3.14` only if a native C-extension wheel (e.g., `spaCy`/Presidio) lags on 3.15, recorded in `docs/versions.md`.                                                                                                                                                                                                                                                                                                                                                           | **Deviates**: SDD §6.1, §10.1, §11.1 name Rust/Go/TS for orchestrator, adapters, and connectors. Superseded by `ADR-007`.               |
| **D3**  | Backend topology                                | **Microservices**: 18 independently deployable Python services (`services/<name>/`), each with its own `pyproject.toml`, `Dockerfile`, image, and internal **gRPC (`grpc.aio`)** contracts.                                                                                                                                                                                                                                                                                                                                                                                              | Matches SDD §6.1 component boundaries.                                                                                                            |
| **D4**  | Monorepo & code sharing                         | Single Git repository using a **uv workspace** (`libs/*`, `services/*`, `tools/*`). Shared libraries: `wasp-common`, `wasp-proto`, `wasp-ir`, `wasp-adapters`, `wasp-connector-sdk`, `wasp-temporal`, `wasp-testing`. Protobuf contracts in `/proto` compiled with **buf**.                                                                                                                                                                                                                                                                                                | —                                                                                                                                                 |
| **D5**  | Frontend & API management                       | **Next.js 16 App Router (`apps/web`, NO `src/` folder)** serves as the **Backend-for-Frontend (BFF)**. Browser communicates solely with Next.js (`app/api/**` Route Handlers + Server Actions). Next.js owns httpOnly session cookies, fetches/refreshes tokens server-side, and calls Python `api-gateway` (FastAPI `/api/v1/*`) over REST/JSON. Live execution streams via **SSE** proxied through Next.js. Envoy sits at the outer edge (TLS 1.3, `/` → `web`, `/hooks/*` → `event-ingress`).                                                                       | **Refines**: SDD §6.1 puts Envoy directly as the API gateway and names a React SPA. Superseded by `ADR-008`.                              |
| **D6**  | Identity & Auth                                 | **Keycloak** (in Docker, realm `wasp`) is the IdP (OIDC, SAML 2.0 brokering, groups, **Organizations = WASP tenants** via `organization` scope + `oidc-organization-membership-mapper` with *Add organization ID*). **Better Auth** (`genericOAuth`, scopes `openid profile email offline_access organization`, server-side sessions in Postgres `web` schema, `encryptTokens: true`) runs in Next.js. `api-gateway` validates Keycloak JWTs via JWKS. `iam` owns tenants, RBAC/ABAC (**OPA sidecar**), **SCIM 2.0**, and SHA-256 hash-chained audit logs. | Concrete product realization of SDD §12.2 (`ADR-009`). Replaced Auth.js v5 (maintenance mode) with Better Auth (Q5b).                           |
| **D7**  | Durable execution engine                        | Self-hosted **Temporal** (`temporalio/server` + `temporalio/ui`, PostgreSQL persistence). One generic deterministic **IR interpreter workflow** (`WaspRunWorkflow`) runs any `wasp.ir/v1` graph; every side-effecting node = idempotent Activity on capability task queues; HITL = Workflow Updates/Signals; sleep = durable timers; sagas = in-workflow LIFO stack; >256 KB offload + `continue_as_new`; GA Task Queue Priority & Fairness (`fairness_key=tenant_id`).                                                                                                              | **Deviates**: Supersedes SDD `ADR-001` (purpose-built orchestrator) and `ADR-004` (custom queue adapter for execution). See `ADR-006`. |
| **D8**  | Sandboxed code runtime                          | `sandbox-service` behind a `SandboxRuntime` port: (1) **`gvisor` (`runsc`)** default on Linux/K8s; (2) **`docker-dev`** hardened Docker (no-net/egress-proxy, read-only rootfs, cap-drop ALL, seccomp, cgroup caps) **strictly restricted to `WASP_ENV=dev`** (supports Windows Docker Desktop); (3) **`firecracker`** KVM microVM snapshot pool in Phase 3. Python 3.15 with `uv`-cached lockfiles; TypeScript via permission-scoped **Deno**; SQL via parameterized **`sqlglot`** proxy (never OS exec).                                             | Replaces SDD standalone V8 isolate (`workerd`) with Deno inside the same isolation boundary (`ADR-012`).                                       |
| **D9**  | Python service stack                            | Python 3.15 · `uv` · FastAPI + Pydantic v2 · `grpcio` (`grpc.aio`) via `buf` · SQLAlchemy 2.x async + `asyncpg` + Alembic (**schema-per-service** on shared PostgreSQL 18 cluster with mandatory **RLS on `tenant_id`**) · `httpx` · `structlog` + OTel SDK · `pytest` + `pytest-asyncio` + `hypothesis` + `testcontainers` + `respx` · `ruff` + `mypy --strict` + `import-linter`.                                                                                                                                                                      | —                                                                                                                                                 |
| **D10** | Frontend stack (`apps/web`)                   | Next.js `16.5.1+` App Router (no `src/`, `proxy.ts`, `cacheComponents: true`) · TypeScript strict · Tailwind CSS 4 + `shadcn/ui` · `@xyflow/react` + `elkjs` · Zustand · TanStack Query · Monaco editor · `@rjsf/core` + `@rjsf/validator-ajv8` (custom `shadcn` theme) · Zod · `openapi-typescript` + `openapi-fetch` · Vitest + Testing Library + Playwright + axe-core.                                                                                                                                                                                                 | —                                                                                                                                                 |
| **D11** | JS package manager                              | **pnpm** (via Corepack) workspace (`pnpm-workspace.yaml` covering `apps/*` and `packages/*`). Migrate `apps/web` off `yarn 1.22.22` and remove `yarn.lock`.                                                                                                                                                                                                                                                                                                                                                                                                                                | `ADR-014`.                                                                                                                                       |
| **D12** | Canonical IR source of truth                    | **Pydantic v2 models** in `libs/wasp-ir` → exported to `schemas/wasp.ir.v1.json` (Draft 2020-12) → TS types + Zod generated into `packages/ir-types`. CI fails on drift. Server-side validation in `workflow-service` is authoritative.                                                                                                                                                                                                                                                                                                                                                      | `ADR-013`.                                                                                                                                       |
| **D13** | Containers & deployment                         | Reusable base images (`wasp/python-base`, `wasp/node-base`), multi-stage non-root builds (`UID 10001`). Single root `compose.yaml` with **profiles** (`infra`, `core`, `ai`, `rag`, `rag-ocr`, `local-llm`, `observability`, `sandbox`, `scale`, `full`) + `compose.override.yaml` for dev hot-reload. **Helm umbrella chart** (`deploy/helm/wasp/`) with per-service subcharts for K8s HA, BYOC, and air-gapped. Multi-arch (`amd64`/`arm64`), digest-pinned, `syft` SBOM, `cosign`-signed.                                                             | Implements SDD REQ-026.                                                                                                                            |
| **D14** | Infrastructure baseline                         | PostgreSQL 18 + `pgvector` (`0.8+`), Temporal Server + UI, Keycloak, MinIO, Redis 8, **OpenBao** (MPL-2.0 Vault fork; default secret vault), OPA, Envoy edge proxy, OTel Collector + Grafana LGTM, Qdrant (`rag`), Presidio Analyzer/Anonymizer (`ai`), Docling OCR worker (`rag-ocr`), Ollama (`local-llm`), Mailpit (dev SMTP), Kafka KRaft (`scale`).                                                                                                                                                                                                                                 | Replaces HashiCorp Vault (BSL) with OpenBao as the default; Vault remains supported via `SecretVault` adapter.                                   |
| **D15** | LLM provider integration                        | **LiteLLM Python SDK** (in-process `acompletion`/`aembedding`, exact version+hash pinned, `telemetry=False`) inside `model-router`, wrapped by WASP governance: routing policies, circuit breakers, Presidio+regex PII guard, FinOps budget ledger, provider capability shims, post-call JSON Schema validation + max-2 repair retries, and refusal trapping. Co-Builder calls `model-router` exclusively.                                                                                                                                                                                   | Implements SDD §8.1 via LiteLLM + WASP shims (`ADR-010`).                                                                                       |
| **D16** | Connector framework                             | **Python Connector SDK** (`libs/wasp-connector-sdk`): declarative `manifest.yaml` (`connector-manifest.v1`) executed by a generic HTTP/SQL runtime, with optional `handler.py` escape hatch. Ship **30 curated connectors** with recorded-fixture contract tests. OpenAPI 3.1.1, Webhook, and MCP (`2026-07-28`) importers emit the exact same manifest format.                                                                                                                                                                                                                        | **Deviates**: SDD §10.1 specifies TS/Go handlers. Superseded by `ADR-007`.                                                                |
| **D17** | CI/CD & GitOps                                  | **GitHub Actions** for WASP repo CI. `GitProvider` port in `gitops-sync`: **GitHub first** (Phase 2), then **GitLab** and **Bitbucket**. Ship customer workflow-repo CI templates for GitHub Actions and GitLab CI invoking `wasp-cli`.                                                                                                                                                                                                                                                                                                                                        | —                                                                                                                                                 |
| **D18** | Documentation output                            | Single master guide [`docs/WASP - Development Guide.md`](<./WASP%20-%20Development%20Guide.md>) + root tracker [`Checkpoints.md`](../Checkpoints.md).                                                                                                                                                                                                                                                                                                                                                                                                                                                      | —                                                                                                                                                 |
| **D19** | Commercial packaging                            | Usage **metering** (Billable Node Transitions, compute-seconds, active builder seats, LLM tokens/USD) as events + reports, and an **offline Ed25519-signed license file** toggling `core` / `enterprise_byoc` / `air_gapped` entitlements. **No payment or Stripe billing integration.**                                                                                                                                                                                                                                                                                             | Implements SDD §2.2–§2.3 minus payment collection (`ADR-016`).                                                                                |
| **D20** | Service decomposition                           | **18 deployable Python microservices**: 7 Control Plane + 11 Data Plane (16 in P1/P2 + `data-plane-agent` in P2 + `task-runner` in P3). See §3.2.                                                                                                                                                                                                                                                                                                                                                                                                                                                 | —                                                                                                                                                 |
| **D21** | Async event backbone                            | **Transactional outbox** in each service's Postgres schema → leader-elected relay publishes CloudEvents 1.0.2 to `EventBus` port. Default = **Redis Streams** (consumer groups + `inbox` dedupe table); **Apache Kafka** (`aiokafka`) adapter added in Phase 2.                                                                                                                                                                                                                                                                                                                     | `ADR-011`.                                                                                                                                       |
| **D22** | RAG parsing & hybrid search (Q21)               | Two-tier `DocumentParser` port in `retrieval-service`: lean pure-Python default (`pypdf`, `python-docx`, `markdown-it-py`, HTML/CSV/JSON, `<300 MB` image) + optional `docling-worker` container (`rag-ocr` profile) for complex PDF layout/OCR. Native per-store dense+sparse/BM25 hybrid search with RRF across `pgvector` (`0.8+` iterative scan + `tsvector`), `Qdrant` (Strict Mode), `Pinecone` (namespaces), and `Weaviate` (`acorn`/`pathseer`), all enforcing mandatory ACL pre-filters.                                                                            | `ADR-017`.                                                                                                                                       |
| **D23** | Bounded multi-agent execution (Q22)             | `agent.supervisor` and `agent.parallel_specialists` execute natively inside `WaspRunWorkflow` (Temporal workflow state owns the JSON-Schema Shared Blackboard and iteration/tool/cost counters; each LLM turn = `model-router` Activity; each tool call = capability Activity; `mutating`/`destructive` tools automatically pause for HITL Update or register LIFO Saga compensation).                                                                                                                                                                                                           | `ADR-018`.                                                                                                                                       |
| **D24** | Studio UI theme & dev footprint (Q23)           | Dual theme (dark-default high-density operator Studio + light mode, semantic Tailwind 4 tokens, WCAG 2.2 AA, `PRODUCT.md` & `DESIGN.md` governed by `.agent/skills/impeccable` in `Operate` mode). Local dev supports both `--profile infra` (host-run services) and memory-capped `<8 GB` `--profile core` on Windows Docker Desktop.                                                                                                                                                                                                                                                         | `ADR-019`.                                                                                                                                       |
| **D25** | Dev-only `/dev-login` & isolated mock dataset | Provide a strictly double-gated (`WASP_ENV=dev` AND `WASP_ENABLE_DEV_LOGIN=true`) `/dev-login` route in `apps/web` backed by a **separate predefined 6-persona test user set**, **2 isolated mock tenants** (`sandbox-finops-mock`, `sandbox-health-mock`), an idempotent mock dataset seeder (`tools/dev-seed/`, `just seed-dev`), and a local `mock-upstreams` responder. Hard-disabled (`404` / startup fail-closed) outside `WASP_ENV=dev`.                                                                                                                            | `ADR-020`. Zero impact on prod OIDC/SAML security boundary.                                                                                      |

---

## 2. Architecture Decision Records (ADR-006 – ADR-020)

SDD §14.2 defines `ADR-001` through `ADR-005`. Status of SDD ADRs under this guide:

- `ADR-001` (Purpose-Built Orchestrator): **Superseded by `ADR-006`** (Temporal substrate).
- `ADR-002` (Tiered Sandbox Runtime): **Amended by `ADR-012`** (adds `docker-dev` dev-only backend; Deno replaces standalone V8 isolate).
- `ADR-003` (Single Canonical Graph IR + Checksum Locks): **Adopted verbatim**, refined by `ADR-013` and `ADR-015`.
- `ADR-004` (PostgreSQL-First State & Queue): **Superseded for execution queuing by `ADR-006`** (Temporal task queues) and **refined for integration events by `ADR-011`** (Outbox → Redis Streams / Kafka).
- `ADR-005` (Mandatory Index-Level Vector ACL Pre-Filtering): **Adopted verbatim**, extended by `ADR-017`.

Task `P1-FND-001` exports `ADR-006`..`ADR-020` into individual files under `docs/adr/ADR-0NN-<slug>.md`.

### ADR-006: Temporal as the Durable Execution Substrate (Supersedes SDD ADR-001)

- **Context**: Building a crash-proof event-sourced orchestrator with lease reclamation, durable multi-month timers, replay semantics, and tenant-fair task queues from scratch in Python is the single highest schedule and correctness risk.
- **Decision**: Deploy self-hosted **Temporal Server** backed by PostgreSQL (`temporal` and `temporal_visibility` databases on the shared Postgres 18 cluster). Implement one deterministic Python interpreter workflow (`WaspRunWorkflow` in `orchestrator-worker`) capable of executing any `wasp.ir/v1` graph. Side-effecting nodes execute as idempotent Activities on capability-specific task queues. Enable Temporal's GA **Task Queue Priority & Fairness** (`matching.enableFairness: true`, `matching.useNewMatcher: true`), passing `Priority(priority_key=tier, fairness_key=str(tenant_id), fairness_weight=weight)` on every run and activity.
- **Consequences**:
  - (+) Built-in crash recovery, heartbeat leases, durable multi-month sleeps (`REQ-021`), zero-compute HITL suspension via Workflow Updates/Signals (`REQ-016`), and native workflow replay testing (`Replayer`).
  - (−) Temporal enforces a ~51,200-event / 50 MB single-execution history limit. **Mitigations**: mandatory Claim-Check `PayloadCodec` offloading payloads >256 KB to `ObjectStorage` (`REQ-025`), Child Workflows for `map.parallel` fan-out, and automatic `workflow.continue_as_new()` at 10,000 events or 10 MB history carrying forward frontier, memoized outputs, and LIFO saga stack.
  - (−) Temporal history is opaque to UI queries. **Mitigation**: `orchestrator-worker` emits step lifecycle projections to `run-service` (`runs.run_step_event`, monthly partitioned) powering the Visual Execution Inspector, FinOps attribution, metering, and `ReplayFromStep`.
  - (−) Reaching 50,000 steps/sec (SDD §13.3) requires high-shard Temporal configuration (`numHistoryShards=4096`) and optional Cassandra/multi-node Postgres tuning—tracked as `RSK-101` and engineered in `P3-SCL-002`.

### ADR-007: All-Python 3.15 Microservices with Hexagonal Boundaries

- **Context**: SDD §6.1/§10.1/§11.1 mix Rust, Go, TypeScript, and Python across backend services. The team standardizes on Python latest (`3.15.x`) across all backend APIs, workers, connectors, and adapters.
- **Decision**: Build all 18 backend services in Python 3.15 using `asyncio`, FastAPI (REST edges), `grpc.aio` (internal RPCs), and Pydantic v2. Translate SDD §11.1 Go interfaces (`ObjectStorageAdapter`, `SecretVaultAdapter`, `ModelEndpointAdapter`) into async `typing.Protocol` ports in `libs/wasp-adapters`. Do **not** assume free-threaded (no-GIL) Python; isolate CPU-bound tasks (sandbox scripts, OCR/document parsing, Rust/Go batch jobs) in dedicated services/containers.
- **3.15 Wheel Exception Clause**: If a third-party C-extension dependency (such as `spaCy` inside Presidio) lacks published Python 3.15 wheels at build time, that individual service may inherit `wasp/python-base:3.14` and document the pin + upstream tracker URL in `docs/versions.md`. All other services stay on `3.15`.

### ADR-008: Next.js 16 App Router as BFF; Python `api-gateway` as API Authority

- **Context**: Browser SPAs storing OIDC access/refresh tokens in `localStorage` expose tokens to XSS and require complex CORS rules across microservices.
- **Decision**: `apps/web` (Next.js 16 App Router, strictly **no `src/` directory**) acts as the **Backend-for-Frontend**. The browser holds only an httpOnly, `Secure`, `SameSite=Lax` session cookie. Next.js Server Components, Server Actions, and an allowlisted `/api/bff/[...path]` Route Handler fetch Keycloak access tokens server-side and call Python `api-gateway` (`/api/v1/*`) over the private container network. Live execution events stream as SSE (`run-service` gRPC stream → `api-gateway` SSE → `apps/web/app/api/runs/[runId]/events/route.ts` → browser `EventSource`). Envoy terminates TLS 1.3 at the edge, routing `/` → `apps/web` and `/hooks/*` → `event-ingress`.
- **Consequences**: Zero tokens in browser JS; single origin; `api-gateway` remains the sole security authority (zero-trust toward Next.js for authorization). Adds ~1–3 ms in-cluster hop.

### ADR-009: Keycloak IdP + Better Auth Client + OPA-Backed `iam` Service

- **Context**: WASP requires enterprise OIDC/SAML 2.0 SSO, multi-tenant org switching, SCIM 2.0 provisioning (including RFC 9865 cursor pagination), fine-grained RBAC/ABAC, and tamper-evident audit logs. Auth.js (next-auth v5) is in maintenance mode.
- **Decision**:
  - **Keycloak** (single realm `wasp`) manages authentication, MFA, SAML/OIDC IdP brokering, groups, and **Keycloak Organizations** (1 Organization = 1 WASP `tenant_id`). Enable the `organization` scope with `oidc-organization-membership-mapper` (*Add organization ID* = ON) so immutable tenant UUIDs appear in JWTs.
  - **Better Auth** runs inside `apps/web` (`genericOAuth` plugin configured for Keycloak with `scope: ["openid", "profile", "email", "offline_access", "organization"]`, server-side sessions persisted in PostgreSQL schema `web`, `advanced.encryptTokens = true`, automatic refresh via `auth.api.getAccessToken`).
  - **`iam` service** owns tenant metadata, RBAC/ABAC policy evaluation via an **OPA sidecar** (Rego v1), the **SCIM 2.0** server (syncing users/groups into Keycloak Admin API), and the SHA-256 hash-chained `iam.audit_log`.

### ADR-010: LiteLLM In-Process SDK Inside `model-router` Wrapped by WASP Governance

- **Context**: Supporting OpenAI, Anthropic, Google Gemini, self-hosted vLLM, and local Ollama requires normalizing rapidly changing provider APIs while enforcing enterprise governance that proxy tools do not guarantee.
- **Decision**: Embed **`litellm` Python SDK** (`litellm.acompletion`, `litellm.aembedding`) directly in-process inside `model-router`—**never** deploy the standalone LiteLLM proxy server. Pin `litellm` by exact version and hash in `uv.lock`, set `litellm.telemetry = False`, and prohibit third-party LiteLLM callbacks. WASP owns all governance around every call: named routing policies, sliding-window provider circuit breakers, ordered fallback chains (<500 ms failover), fail-closed Presidio+regex PII Guard, pre-call FinOps budget ledger, provider capability shims (`model_router/providers/*.py` handling Anthropic `stop_reason: refusal`, Gemini stateless `store=false`, vLLM `xgrammar`, and blocking Ollama Cloud for structured-output nodes), post-call Draft 2020-12 JSON Schema validation with max-2 repair retries, and authoritative cost calculation from WASP's versioned rate card.

### ADR-011: Transactional Outbox + Pluggable `EventBus` (Redis Streams → Kafka)

- **Context**: Microservices need reliable asynchronous delivery for audit logging, run-step read-model projections, usage metering, and notifications without dual-write inconsistencies or requiring Kafka in local dev.
- **Decision**: Every stateful service writes integration events into an `outbox` table inside the same PostgreSQL transaction as its business mutation. A leader-elected background relay (PostgreSQL advisory lock) publishes CloudEvents 1.0.2 JSON envelopes to `EventBus`. Consumers enforce idempotency via a transactional `inbox(consumer, event_id)` table. Default implementation = **Redis Streams** (`XADD`/`XREADGROUP`, consumer groups, poison-message DLQ stream). Phase 2 adds an **Apache Kafka (`aiokafka`)** adapter selectable via `WASP_EVENTBUS_BACKEND=kafka` with zero service code changes.

### ADR-012: Tiered `SandboxRuntime` Port (gVisor Default, Dev-Only Hardened Docker, Phase 3 Firecracker)

- **Context**: Untrusted user-authored or AI-generated Python/TS scripts cannot safely run in standard shared-kernel Docker containers in production, yet Windows Docker Desktop lacks `/dev/kvm` and `runsc`.
- **Decision**: `sandbox-service` routes execution through a `SandboxRuntime` protocol with three backends:
  1. `gvisor` (`runsc` systrap container runtime on Linux / K8s `RuntimeClass: gvisor`) — **mandatory default whenever `WASP_ENV != dev`**.
  2. `docker-dev` (plain Docker hardened with `--network` isolated to egress-proxy or `none`, `--read-only`, `--cap-drop ALL`, `--security-opt no-new-privileges`, default seccomp, `--pids-limit 64`, strict CPU/RAM caps, UID `10001`, size-capped `/tmp` tmpfs) — **hard-refuses to start unless `WASP_ENV=dev`**.
  3. `firecracker` (Phase 3 KVM microVMs with pre-warmed <150 ms snapshot pool and zero cross-tenant reuse).
- Inline TypeScript runs in permission-scoped **Deno** (`--deny-read --deny-write --deny-env --deny-run`, allowlisted `--allow-net` via egress proxy) inside the same runtime boundary. Inline SQL never spawns a sandbox; it executes via a parameterized async DB proxy policed by `sqlglot` AST rules.

### ADR-013: Pydantic v2 Models as Canonical IR (`wasp.ir/v1`) Source of Truth

- **Context**: Both the Python execution/validation plane and the TypeScript visual canvas must agree on `wasp.ir/v1` without manual schema drift.
- **Decision**: Author `wasp.ir/v1` as strict Pydantic v2 models in `libs/wasp-ir/src/wasp_ir/models.py`. `just gen-ir` exports `schemas/wasp.ir.v1.json` (JSON Schema Draft 2020-12) and generates `packages/ir-types/src/{types.ts,zod.ts}`. CI runs `just gen-ir && git diff --exit-code` to fail on any drift. Client-side Zod provides instant UX hints; `workflow-service` validation is authoritative.

### ADR-014: Dual-Ecosystem Monorepo (`uv` Workspace + `pnpm` Workspace)

- **Context**: Sharing Python libs across 18 microservices and sharing generated IR/API TS packages across `apps/web` requires deterministic lockfiles and fast Docker layer caching.
- **Decision**: Use a single `uv` workspace at root `pyproject.toml` (`libs/*`, `services/*`, `tools/*`, one `uv.lock`) and a `pnpm` workspace via Corepack at root `pnpm-workspace.yaml` (`apps/*`, `packages/*`, one `pnpm-lock.yaml`). Migrate `apps/web` from `yarn 1.22.22` to `pnpm` in `P1-FND-001` and remove `apps/web/yarn.lock`.

### ADR-015: Single Server-Side Expression Evaluator (`${…}` + `cel-python`)

- **Context**: Maintaining parallel expression evaluators in Python and TypeScript inevitably causes subtle evaluation bugs between canvas preview and runtime execution.
- **Decision**: Support `${path}` template interpolation (over `inputs`, `nodes.<id>.output`, `run`, `env`, `item`, `blackboard`) and **CEL** (`cel-python`) for edge conditions and computed expressions, implemented **once** in `libs/wasp-ir`. The canvas calls `POST /api/v1/expressions:preview` (target <100 ms, `REQ-005`) against sample payloads. No TypeScript evaluator is written.

### ADR-016: Offline Ed25519-Signed License File & Event-Driven Metering (No Billing)

- **Context**: SDD §2 defines Self-Hosted Core (Apache 2.0), Enterprise BYOC, and Air-Gapped Regulated editions plus usage metering units, without requiring an integrated payment processor.
- **Decision**: `metering` ingests usage events (Billable Node Transitions excluding transient 5xx retries, sandbox/OCI compute-seconds, active builder seats, LLM token/USD spend) and serves tenant/period reports. Edition feature flags (`core`, `enterprise_byoc`, `air_gapped`) are unlocked via an **offline Ed25519-signed license file** verified against a public key compiled into `libs/wasp-common`—requiring zero outbound network calls for air-gapped deployments. Absence of a license runs `core` features. No Stripe/payment integration is built.

### ADR-017: Two-Tier RAG Document Parsing & Native Per-Store Hybrid RRF Retrieval

- **Context**: Bundling PyTorch/OCR document parsers directly into `retrieval-service` bloats the core image to ~3 GB and breaks fast deploys, while naïve post-filtered vector search violates SDD `ADR-005`.
- **Decision**: Put document extraction behind a `DocumentParser` port in `retrieval-service`: (1) lean pure-Python default (`pypdf`, `python-docx`, `markdown-it-py`, HTML, CSV/JSON) keeping `retrieval-service` `<300 MB`, and (2) optional `docling-worker` container (`rag-ocr` compose profile) for complex PDF tables and OCR. Implement hybrid dense+sparse/BM25 retrieval natively per vector store with Reciprocal Rank Fusion (RRF) and mandatory index-level `SecurityContext` pre-filtering:
  - `pgvector` (`0.8.0+`): RLS on `tenant_id` + GIN `allowed_groups && $groups` + `SET LOCAL hnsw.iterative_scan = strict_order` + Postgres `tsvector` GIN RRF.
  - `Qdrant`: Strict Mode payload indexes (`tenant_id` tenant index + `allowed_groups` keyword index; fail-closed `ACL_INDEX_MISSING`) + dense/sparse RRF.
  - `Pinecone`: physical `namespace = tenant_id` + sparse-dense vectors + group-compressed `$in` (`<=10,000` ceiling).
  - `Weaviate`: native multi-tenancy shards + `hybrid` BM25/vector with `acorn`/`pathseer` pre-filtering.

### ADR-018: Workflow-Native Bounded Multi-Agent Execution on Temporal

- **Context**: Running an autonomous multi-agent loop inside a single worker activity loses intermediate state on worker crash, holds worker RAM during HITL approvals, and makes tool interception opaque.
- **Decision**: Execute `agent.supervisor` and `agent.parallel_specialists` directly inside `WaspRunWorkflow`. Temporal workflow state stores the JSON-Schema validated **Shared Blackboard State**, `iteration_count`, `tool_call_count`, and cumulative `step_cost_usd`. Each LLM reasoning turn dispatches a `model-router` Activity; each tool invocation dispatches the corresponding capability Activity (`connector-worker`, `sandbox-service`, `retrieval-service`). Any tool annotated `mutating: true` or `destructive: true` is automatically intercepted by the interpreter to suspend for an inline `hitl.approval` Update or push a registered LIFO Saga compensation. Exceeding compile-time mandatory `max_iterations` (hard ceiling 25), `max_tool_calls`, `timeout_seconds`, or `max_step_cost_usd` halts deterministically and routes to the `on_bound_exceeded` edge.

### ADR-019: Dual-Theme Studio Design System (`impeccable` `Operate` Mode) & Hybrid Local Dev Profiles

- **Context**: Running 18 microservices + full infrastructure inside Docker Desktop on Windows can exhaust laptop RAM, while an enterprise automation canvas demands high-density visual precision and accessibility.
- **Decision**:
  - **Studio UI**: Build a dual-theme workspace (**dark-default** high-density operator Studio + first-class **light mode** via semantic Tailwind 4 CSS custom properties, WCAG 2.2 AA). Capture `PRODUCT.md` and `DESIGN.md` in `P1-WEB-001` and run the repository's `.agent/skills/impeccable/SKILL.md` playbooks in **`Operate` mode** (`init`/`shape`, `document`, `audit`, `harden`, `onboard`, `polish`).
  - **Local Dev Ergonomics**: Provide `--profile infra` in `compose.yaml` (Postgres, Temporal, Keycloak, MinIO, Redis, OpenBao, OPA, Envoy, Mailpit) so engineers can run individual Python services via `uv run` or Next.js via `pnpm dev` natively on the host, alongside `--profile core` tuned with explicit container memory limits and Keycloak `-Xmx512m` so the entire core stack fits under **~8 GB RAM** on Windows Docker Desktop.

### ADR-020: Dev-Only Persona Login (`/dev-login`) & Isolated Mock Seed Dataset

- **Context**: Exercising all 5 RBAC roles, multi-tenant RLS boundaries, HITL approval queues, LIFO saga rollbacks, Co-Builder diffs, and Inspector traces during local development and automated Playwright runs is slow and brittle if every test requires manual Keycloak logins and external SaaS/LLM API keys, yet dev shortcuts must never weaken production authentication or pollute regular dev tenants.
- **Decision**:
  - **Double-Gated Activation**: Mount `/dev-login`, `/api/dev-auth/*`, and `/api/v1/dev/*` **only** when BOTH `WASP_ENV == "dev"` AND `WASP_ENABLE_DEV_LOGIN == "true"` (default `false` in code; set `true` only in `.env.example` / `compose.override.yaml`). Both `api-gateway` and `apps/web` **refuse to start** (`DEV_AUTH_FORBIDDEN_IN_NON_DEV`) if `WASP_ENABLE_DEV_LOGIN=true` while `WASP_ENV != "dev"` or `WASP_AIRGAP_MODE == "true"`. *(Gating on `WASP_ENV` rather than `NODE_ENV` ensures Next.js standalone production-built containers running inside local `compose --profile core` still support dev testing while staging/prod containers stay hard-locked.)*
  - **Dedicated Issuer & Tenant Isolation**: `api-gateway` mints dev-login bearer JWTs using a separate dev-only Ed25519 keypair (`iss="wasp-dev-login"`, `kid="dev-only-key"`), strictly allowlisted to the 6 predefined `dev_*` personas and 2 dedicated mock tenant UUIDs (`DEV_MOCK_TENANT_IDS`). A `dev-login` session can never touch real or Keycloak-backed tenants, yet still passes through the exact same `x-wasp-principal` → PostgreSQL RLS → OPA RBAC/ABAC → `iam.audit_log` execution path.
  - **Isolated Mock Data & Upstreams**: `tools/dev-seed` (`just seed-dev`) idempotently seeds and resets rich mock workflows, runs, HITL tasks, sagas, RAG chunks, partitions, metering, and audit records strictly inside `DEV_MOCK_TENANT_IDS`, paired with a lightweight `mock-upstreams` container in `compose.override.yaml` so the full app is testable offline with zero external API keys.

---

## 3. System Architecture

### 3.1 End-to-End Topology

```mermaid
flowchart LR
  subgraph Edge["Edge Layer"]
    ENVOY["Envoy Edge Proxy (TLS 1.3)"]
  end

  subgraph Frontend["Frontend / BFF"]
    WEB["apps/web (Next.js 16, no src/)"]
  end

  subgraph ControlPlane["Control Plane (7 Services)"]
    GW["api-gateway (FastAPI REST/SSE)"]
    IAM["iam (+ OPA sidecar)"]
    WFS["workflow-service"]
    COB["co-builder"]
    CREG["connector-registry"]
    GIT["gitops-sync (P2)"]
    MTR["metering"]
  end

  subgraph DataPlane["Data / Execution Plane (11 Services)"]
    ING["event-ingress"]
    RUN["run-service"]
    ORC["orchestrator-worker"]
    CW["connector-worker"]
    SEC["secrets-broker"]
    SBX["sandbox-service"]
    MDL["model-router"]
    RAG["retrieval-service (P2)"]
    NOT["notifier"]
    DPA["data-plane-agent (P2 BYOC)"]
    TSK["task-runner (P3 OCI)"]
  end

  subgraph Infra["Pluggable Infrastructure Adapters"]
    PG[("PostgreSQL 18 + pgvector")]
    TMP[("Temporal Server + UI")]
    RDS[("Redis 8 / Kafka (P2)")]
    S3[("MinIO / S3 / GCS / Blob")]
    BAO[("OpenBao / Vault / KMS / HSM")]
    KC[("Keycloak (OIDC/SAML/Orgs)")]
    VEC[("Qdrant / Pinecone / Weaviate")]
    PII[("Presidio PII Guard (P2)")]
    OTEL[("OTel Collector -> Grafana LGTM")]
  end

  ENVOY -->|"/"| WEB
  ENVOY -->|"/hooks/*"| ING
  WEB -->|"REST + SSE (in-cluster)"| GW
  WEB -->|"OIDC + PKCE"| KC
  GW -->|gRPC| IAM & WFS & COB & CREG & GIT & MTR & RUN
  COB -->|gRPC| MDL & WFS & CREG & RUN
  ING -->|gRPC| RUN
  DPA -.->|"Outbound mTLS Tunnel"| WFS & GIT
  RUN -->|"Start / Signal / Update"| TMP
  ORC <-->|"wasp-orchestrator"| TMP
  CW & SBX & MDL & RAG & NOT & TSK <-->|"Capability Task Queues"| TMP
  CW & SBX & TSK -->|"JIT Secrets (mTLS)"| SEC
  MDL --> PII & MTR
  RAG --> VEC & MDL & S3
  IAM --> KC & S3
  SEC --> BAO
  RUN & WFS & IAM & MTR & CREG --> PG & RDS
  ORC & CW & SBX & TSK --> S3
  GW & IAM & WFS & RUN & ORC & MDL --> OTEL
```

### 3.2 Complete 18-Service Catalog

| #  | Service                 | Plane   | Phase           | Core Responsibilities                                                                                                                                                                                                                                                                                      | Postgres Schema         | External / Internal Surfaces                             | Key Dependencies                                                                |
| -- | ----------------------- | ------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1  | `api-gateway`         | Control | P1              | Public REST `/api/v1/*`, Keycloak JWKS validation, tenant resolution (`organization` claim), EdDSA internal principal JWT minting, Redis rate limits, `Idempotency-Key` dedupe, RFC 9457 error mapping, SSE fan-out, OpenAPI 3.1 spec                                                                | none (stateless)        | HTTP `:8080` (in-cluster only; called by `apps/web`) | All Control Plane gRPC + `run-service`, Redis, Keycloak JWKS                  |
| 2  | `iam`                 | Control | P1 (P2 ext.)    | Tenant↔Keycloak Org registry, RBAC/ABAC decisions via OPA sidecar, service accounts, API keys, SCIM 2.0 server (P2), SHA-256 hash-chained `audit_log` consumer, WORM anchoring & SIEM export (P2)                                                                                                       | `iam`                 | gRPC `:50051`; SCIM via gateway                        | Keycloak Admin API, OPA, EventBus, ObjectStorage                                |
| 3  | `workflow-service`    | Control | P1 (P2 ext.)    | Workflow CRUD, drafts with optimistic concurrency (`base_ir_hash`), IR validation, RFC 6902 Patch Guard, 3-way structural diff, expression preview, immutable versions, signed releases & Dev→Staging→Prod pointers (P2), OpenLineage metadata (P3)                                                    | `workflow`            | gRPC `:50052`                                          | `connector-registry`, EventBus, ObjectStorage                                 |
| 4  | `co-builder`          | Control | P1              | NL-to-IR generation, scoped subgraph patching (`scope_node_ids`), bidirectional schema auto-wiring, missing credential checklist, mock sandbox dry-run + max-2 auto-fix loop, 4-way safety diff                                                                                                          | `cobuilder`           | gRPC `:50053`                                          | `model-router`, `workflow-service`, `connector-registry`, `run-service` |
| 5  | `connector-registry`  | Control | P1              | Versioned semver connector catalog (30 curated connectors), deprecation metadata, canvas node-type schemas, OpenAPI 3.1.1 / REST & GraphQL Webhook / MCP (`2026-07-28`) importers, connection metadata                                                                                                   | `connectors`          | gRPC `:50054`                                          | ObjectStorage (spec uploads), `secrets-broker`                                |
| 6  | `gitops-sync`         | Control | P2              | `GitProvider` port (GitHub → GitLab → Bitbucket), deterministic YAML/script export & import, PR creation, inbound webhook sync, signed release bundle attestation                                                                                                                                      | `gitops`              | gRPC `:50055`; webhook via `event-ingress`           | `workflow-service`, `secrets-broker`, ObjectStorage/OCI                     |
| 7  | `metering`            | Control | P1 (P2 ext.)    | Ingests usage events (BNT, compute-seconds, active builder seats, LLM tokens/USD), reports, real-time FinOps budget ledger (P2), offline Ed25519 license verification & `GetEntitlements`                                                                                                                | `metering`            | gRPC `:50056`                                          | EventBus, Redis                                                                 |
| 8  | `event-ingress`       | Data    | P1              | Public `/hooks/{tenant}/{trigger}` webhooks, HMAC/RSA signature verification, CloudEvents 1.0.2 envelope normalization, idempotency dedupe, Temporal Schedules sync, MCP `InputRequired` resume callbacks                                                                                              | `ingress`             | HTTP `:8081` (public via Envoy), gRPC `:50061`       | `run-service`, `secrets-broker`, Temporal, Redis                            |
| 9  | `run-service`         | Data    | P1 (P2/P3 ext.) | `StartRun` (with Temporal Fairness priority), `CancelRun`, `SubmitHitlDecision`, monthly-partitioned `run` & `run_step_event` read-model projections, `ReplayFromStep` + shard-selective replay (P3), DLQ + batch replay (P2), partition/backfill registry (P3), gRPC event stream for SSE     | `runs`                | gRPC `:50062` (incl. server streaming)                 | Temporal client, EventBus, `workflow-service`, ObjectStorage                  |
| 10 | `orchestrator-worker` | Data    | P1 (P2/P3 ext.) | Temporal worker hosting deterministic `WaspRunWorkflow` IR interpreter, LIFO Saga stack, durable timers, HITL Updates, workflow-native `agent.supervisor` & `agent.parallel_specialists` (P2), `map.parallel` chunked Child Workflows, `continue_as_new`                                         | none (Temporal history) | Temporal queue `wasp-orchestrator`                     | Temporal, PayloadCodec (ObjectStorage + `secrets-broker`)                     |
| 11 | `connector-worker`    | Data    | P1              | Temporal activities for `connector.*`, `http.request`, `sql.query` (via `sqlglot` SQL proxy), pagination engine, SSRF guard, outbound rate limits & concurrency semaphores, `Idempotency-Key` injection                                                                                          | none                    | Temporal queue `wasp-connectors`                       | `secrets-broker`, `connector-registry`, Redis, ObjectStorage                |
| 12 | `secrets-broker`      | Data    | P1 (P3 ext.)    | `secret://` JIT resolution, `SecretVault` adapters (OpenBao, HashiCorp Vault, AWS/GCP/Azure KMS, K8s Secrets, HSM/KMIP in P3), per-tenant envelope DEKs + cryptographic erasure, OAuth 2.1 PKCE lifecycle & single-flight token refresh                                                                | `secrets`             | gRPC `:50063` (strict mTLS allowlist)                  | OpenBao/Vault/KMS/HSM, Redis, EventBus                                          |
| 13 | `sandbox-service`     | Data    | P1 (P3 ext.)    | `SandboxRuntime` port (`gvisor` default, dev-only `docker-dev`, Phase 3 `firecracker` snapshot pool), Python 3.15 (`uv`) & Deno TS runners, content-addressed lockfile layers, transparent Envoy egress proxy, `DryRunCode` RPC                                                                | `sandbox`             | gRPC `:50064`; Temporal queue `wasp-sandbox`         | Docker/containerd/Firecracker, ObjectStorage, `secrets-broker`                |
| 14 | `model-router`        | Data    | P1 (P2 ext.)    | LiteLLM in-process SDK (OpenAI, Anthropic, Gemini, vLLM, Ollama), provider capability shims, sliding-window circuit breakers & fallback chains, Draft 2020-12 post-validation + max-2 repair, Presidio+regex PII Guard + reversible tokenization (P2), FinOps budget gate (P2), rate-card cost attribution | `models`              | gRPC `:50065`; Temporal queue `wasp-models`          | LLM providers, Presidio (P2), `metering`, Redis                               |
| 15 | `retrieval-service`   | Data    | P2              | Two-tier `DocumentParser` (lean pure-Python + optional `docling-worker`), chunking, embeddings via `model-router`, mandatory index-level ACL pre-filtered hybrid RRF retrieval across `pgvector`, `Qdrant`, `Pinecone`, `Weaviate`                                                           | `retrieval`           | gRPC `:50066`; Temporal queue `wasp-rag`             | Vector DBs, `model-router`, ObjectStorage, `docling-worker`                 |
| 16 | `notifier`            | Data    | P1              | Delivers HITL review requests, `AUTH_EXPIRED` notices, `COMPENSATION_FAILED` & `AUDIT_CHAIN_TAMPER_DETECTED` incidents via SMTP (Mailpit dev), Slack/Teams webhooks, PagerDuty, generic webhooks                                                                                                     | `notifier`            | EventBus consumer; Temporal queue `wasp-notify`        | `secrets-broker`, EventBus                                                    |
| 17 | `data-plane-agent`    | Data    | P2              | Outbound-only mTLS SPIFFE/SPIRE reverse tunnel from Customer VPC BYOC Data Plane to Managed Control Plane; pulls signed IR bundles & syncs heartbeats/metadata only (zero payloads, zero secrets)                                                                                                          | none (local cache)      | Outbound gRPC client                                     | Control-plane `workflow-service` / `gitops-sync`, local Data Plane          |
| 18 | `task-runner`         | Data    | P3              | Dispatches polyglot OCI container images (Rust, Go, CUDA ML, DuckDB) as ephemeral K8s Jobs (`gvisor`/`kata`) or routes to external polling `wasp-worker` GPU/on-prem pools; captures `$wasp_ref` outputs & 64 KB stderr tail                                                                       | `tasks`               | gRPC `:50067`; Temporal queues `wasp-tasks:<tag>`    | K8s API / Docker, ObjectStorage, `secrets-broker`                             |

### 3.3 Internal Communication & Transport Security Matrix

| Boundary                                | Protocol & Encoding                    | Auth / Transport Security                                                                                                                   | Timeout / Semantics                                                   |
| --------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Browser → Envoy → `apps/web`        | HTTPS/2 (HTML/RSC/JSON/SSE)            | TLS 1.3 + httpOnly `Secure` `SameSite=Lax` cookie; Origin CSRF check                                                                    | Standard HTTP; SSE heartbeat every 15 s                               |
| `apps/web` → Keycloak                | HTTPS OIDC Auth Code + PKCE (`S256`) | Confidential client secret + `offline_access`                                                                                             | 5 s token endpoint timeout                                            |
| `apps/web` → `api-gateway`         | HTTP/1.1 REST JSON + SSE               | In-cluster private network + `Authorization: Bearer <Keycloak JWT>`                                                                       | 10 s unary; streaming exempt                                          |
| `api-gateway` → Control/Run Services | gRPC (`grpc.aio` / Protobuf)         | mTLS (prod) + `x-wasp-principal` (60 s EdDSA JWT minted by gateway)                                                                       | Default 5 s deadline (overrideable up to 60 s for Co-Builder dry-run) |
| Service → Service (background/worker)  | gRPC (`grpc.aio`)                    | mTLS (SPIFFE/SPIRE in K8s) + service identity JWT from `iam`                                                                              | Explicit deadline required on every call                              |
| Data Plane → `secrets-broker`        | gRPC (`grpc.aio`)                    | Strict mTLS caller allowlist (`connector-worker`, `sandbox-service`, `task-runner`, `notifier`, `gitops-sync`, `event-ingress`) | 3 s deadline; zero caching of raw secrets across steps                |
| Services ↔ Temporal                    | gRPC                                   | mTLS (prod), namespace per environment; Encryption + Claim-Check `PayloadCodec`                                                           | Heartbeat interval ≤1/3 `heartbeat_timeout`                        |
| Services ↔ `EventBus`                | Redis Streams (P1) / Kafka (P2)        | Redis ACL per service / Kafka mTLS+SASL; CloudEvents 1.0.2 JSON                                                                             | At-least-once with transactional outbox + inbox dedupe                |
| BYOC VPC ↔ Control Plane (P2)          | Outbound-only gRPC reverse stream      | mTLS via SPIFFE/SPIRE short-lived X.509                                                                                                     | Metadata & signed IR bundles only; zero raw payloads or secrets       |
| All Services → OTel Collector          | OTLP 1.12.0 gRPC                       | TLS 1.3 / mTLS; W3C `traceparent`/`tracestate`/`baggage`                                                                              | Non-blocking batch span/metric processor                              |

### 3.4 Core End-to-End Sequence Flows

#### 3.4.1 Visual Canvas Edit with Optimistic Concurrency (`ETag` / `409 Conflict`)

```mermaid
sequenceDiagram
  participant B as Browser (React Flow Canvas)
  participant N as Next.js BFF (/api/bff)
  participant G as api-gateway
  participant W as workflow-service
  B->>N: PATCH /api/bff/workflows/{id}/draft (RFC 6902 patch, If-Match: base_ir_hash)
  N->>N: verify Better Auth session + auth.api.getAccessToken("keycloak")
  N->>G: PATCH /api/v1/workflows/{id}/draft (Bearer JWT, If-Match: base_ir_hash)
  G->>G: verify JWKS, resolve tenant_id from organization claim, mint EdDSA principal token
  G->>W: ApplyDraftPatch(workflow_id, patch, base_ir_hash)
  W->>W: Patch Guard (locks + scope) -> validate IR -> canonicalize -> compute new ir_hash
  alt base_ir_hash is stale
    W-->>G: gRPC ABORTED (IR_CONFLICT) + 3-way structural diff
    G-->>N: 409 application/problem+json
    N-->>B: 409 -> open Three-Way Merge Dialog
  else patch valid
    W-->>G: Draft(new_ir_hash, diagnostics)
    G-->>N: 200 OK (ETag: new_ir_hash)
    N-->>B: 200 OK -> update Zustand store
  end
```

#### 3.4.2 Journey 1: Webhook → Mutating Step → Zero-Compute HITL → Downstream 422 → LIFO Saga Rollback

```mermaid
sequenceDiagram
  participant S as Stripe Webhook
  participant E as event-ingress
  participant R as run-service
  participant T as Temporal
  participant O as orchestrator-worker
  participant C as connector-worker
  participant U as Finance Reviewer (Web)
  S->>E: POST /hooks/{tenant}/stripe-dispute (HMAC-SHA256)
  E->>E: verify HMAC, dedupe idempotency key, wrap CloudEvents 1.0.2
  E->>R: StartRun(release_ptr, inputs, trigger_event)
  R->>T: start_workflow(WaspRunWorkflow, id="{tenant}:{run_id}", Priority(fairness_key=tenant))
  T->>O: dispatch workflow task
  O->>C: Activity connector.netsuite.credit_hold (Idempotency-Key)
  C-->>O: OK {hold_id: "CH-9021"}
  O->>O: push Compensation(release_credit_hold, hold_id="CH-9021") onto LIFO stack
  O->>R: record step projection HITL_SUSPENDED (0 worker compute held)
  O->>O: await Temporal Update "hitl_decision" OR timeout timer (72h)
  U->>R: POST /api/v1/approvals/{task_id}:decide {action: "approve", edits: {approved_amount_cents}}
  R->>R: OPA RBAC group check + JSON Schema check on editable_fields + audit outbox
  R->>T: execute_update("hitl_decision", payload)
  T-->>O: resume immediately with approved payload
  O->>C: Activity connector.stripe.payout
  C-->>O: ApplicationError(type="HTTP_422_TERMINAL", non_retryable=True)
  O->>O: state = COMPENSATING; pop LIFO stack
  O->>C: Activity connector.netsuite.release_credit_hold (comp idem key, max_attempts=10)
  C-->>O: OK
  O->>R: record COMP_EXECUTED + run status = COMPENSATED
  O-->>T: workflow complete (COMPENSATED)
```

#### 3.4.3 Journey 2: Co-Builder Scoped Subgraph Edit, Dry-Run Auto-Fix & 4-Way Safety Diff

```mermaid
sequenceDiagram
  participant B as Studio Co-Builder UI
  participant G as api-gateway
  participant CB as co-builder
  participant MR as model-router
  participant W as workflow-service
  participant R as run-service
  B->>G: POST /api/v1/cobuilder/sessions/{sid}/proposals {prompt, scopeNodeIds, baseIrHash}
  G->>CB: CreateProposal(...)
  CB->>W: GetDraft(workflow_id) -> extract scope nodes + read-only neighbour schemas + secret refs only
  CB->>MR: InvokeStructured(policy="cobuilder-default", schema=IrPatchProposal)
  MR-->>CB: Proposed RFC 6902 JSON Patch + rationale
  CB->>W: ValidatePatch(patch, scope_node_ids, enforce_locks=True)
  W-->>CB: Valid (zero out-of-scope or locked-code mutations)
  loop max 2 repair passes
    CB->>R: DryRunPatch(patched_ir, mock_payloads, timeout=30s)
    alt dry-run detects schema/expression error
      R-->>CB: Trace + error diagnostics
      CB->>MR: InvokeStructured(auto-fix prompt + error diagnostics)
    else dry-run passes
      R-->>CB: Step I/O trace (OK)
    end
  end
  CB->>W: DiffIr(base_ir, patched_ir) -> topology + YAML + permission delta + USD cost estimate
  CB-->>G: Proposal(patch, dry_run_trace, four_way_diff)
  G-->>B: Render visual/YAML/permission/cost diffs -> user clicks [Accept] or [Reject]
```

#### 3.4.4 Journey 3: ACL Pre-Filtered Hybrid RAG + Fail-Closed PII Guard + FinOps Budget Gate

```mermaid
sequenceDiagram
  participant U as Employee (Auto-UI Form)
  participant G as api-gateway
  participant O as orchestrator-worker
  participant RAG as retrieval-service
  participant V as Vector Store (pgvector/Qdrant/Pinecone/Weaviate)
  participant MR as model-router
  participant PII as Presidio PII Guard
  participant M as metering (Budget Ledger)
  U->>G: POST /api/v1/forms/{slug}/submit (OIDC JWT with SCIM groups)
  G->>O: StartRun with verified SecurityContext(tenant_id, principal_id, group_ids[])
  O->>RAG: Activity rag.retrieve(query, SecurityContext)
  RAG->>RAG: assert tenant_id & group_ids present (reject otherwise)
  RAG->>V: Hybrid Dense+Sparse query WITH mandatory index-level ACL pre-filter
  V-->>RAG: Authorized chunks only (zero post-filtering)
  O->>MR: Activity llm.completion(prompt + chunks, schema=CitedAnswer, budget_id)
  MR->>PII: Analyze + Redact/Tokenize (Presidio + deterministic regex/Luhn)
  alt PII Guard unreachable (regulated profile)
    PII--xMR: FAIL CLOSED -> EGRESS_BLOCKED_PII_GUARD_DOWN
  else sanitized
    MR->>M: ReserveBudget(run_id, tenant_id, worst_case_micros)
    alt budget exceeded
      M-->>MR: BUDGET_EXCEEDED (abort before opening provider socket)
    else within budget
      MR->>MR: LiteLLM acompletion + circuit breaker + fallback + JSON Schema check
      MR->>M: CommitActualCost(actual_tokens, actual_micros)
      MR-->>O: Validated CitedAnswer JSON (+ optional VPC re-hydration)
    end
  end
```

---

## 4. Repository Layout

### 4.1 Complete Monorepo Directory Tree

Folders introduced in later phases are annotated `(P2)` or `(P3)`.

```text
AI_Workflow_Automation_Platform/
├── AGENTS.md                                  # Root engineering guidelines (existing)
├── Checkpoints.md                             # Live task/milestone tracker (116 tasks)
├── README.md                                  # Quickstart, prerequisites, `just up`, local URLs
├── LICENSE                                    # Apache-2.0 (Self-Hosted Core)
├── justfile                                   # Cross-platform task runner (PowerShell + bash)
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .dockerignore
├── .pre-commit-config.yaml                    # ruff, mypy, eslint, buf lint, gitleaks, hadolint
├── .env.example                               # All env vars with non-secret dev defaults
├── pyproject.toml                             # uv workspace root + ruff/mypy/pytest/import-linter
├── uv.lock                                    # Exact pinned Python lockfile with hashes
├── package.json                               # pnpm workspace root scripts
├── pnpm-workspace.yaml                        # apps/*, packages/*
├── pnpm-lock.yaml                             # Pinned JS/TS lockfile
├── buf.yaml                                   # Protobuf lint + breaking change rules
├── buf.gen.yaml                               # Protobuf Python + mypy-protobuf generation
├── compose.yaml                               # Master Compose with 10 profiles
├── compose.override.yaml                      # Dev hot-reload mounts & debug ports
├── proto/
│   └── wasp/
│       ├── common/v1/{principal,errors,pagination,money,artifact}.proto
│       ├── iam/v1/iam.proto
│       ├── workflow/v1/workflow.proto
│       ├── cobuilder/v1/cobuilder.proto
│       ├── connectors/v1/registry.proto
│       ├── runs/v1/runs.proto
│       ├── secrets/v1/secrets.proto
│       ├── sandbox/v1/sandbox.proto
│       ├── models/v1/models.proto
│       ├── metering/v1/metering.proto
│       ├── ingress/v1/ingress.proto
│       ├── retrieval/v1/retrieval.proto       # (P2)
│       ├── gitops/v1/gitops.proto             # (P2)
│       ├── dataplane/v1/tunnel.proto          # (P2)
│       └── tasks/v1/tasks.proto               # (P3)
├── schemas/
│   ├── wasp.ir.v1.json                        # GENERATED from libs/wasp-ir (do not edit manually)
│   ├── connector-manifest.v1.json             # GENERATED from libs/wasp-connector-sdk
│   └── events/                                # GENERATED CloudEvents 1.0.2 data schemas
├── libs/                                      # Shared Python workspace packages
│   ├── wasp-common/                           # Settings, structlog+scrubber, WaspError, OTel, DB/RLS, gRPC bootstrap, outbox/inbox, entitlements
│   ├── wasp-proto/                            # GENERATED protobuf/gRPC stubs + .pyi
│   ├── wasp-ir/                               # IR Pydantic v2 models, validator, CEL/${} evaluator, Patch Guard, canonicalizer, differ
│   ├── wasp-adapters/                         # Async Protocol ports + impls (ObjectStorage, SecretVault, EventBus, Lock, RateLimit, Semaphore, VectorStore, GitProvider)
│   ├── wasp-connector-sdk/                    # connector-manifest.v1, generic HTTP runtime, SQL proxy, pagination, SSRF guard, idempotency
│   ├── wasp-temporal/                         # Temporal client/worker factory, Encryption+Claim-Check codec, OTel+context interceptors, activity contracts
│   └── wasp-testing/                          # Shared testcontainers (PG18+pgvector, Redis8, MinIO, OpenBao, Qdrant), Temporal time-skipping env, fixtures
├── services/                                  # 18 deployable Python microservices
│   └── <service-name>/
│       ├── pyproject.toml                     # package name = "wasp-<service-name>"
│       ├── Dockerfile                         # multi-stage from wasp/python-base, non-root UID 10001
│       ├── README.md                          # responsibilities, env vars, RPCs, events, runbook link
│       ├── alembic.ini                        # present if service owns a Postgres schema
│       ├── migrations/                        # Alembic versions (forward-only, RLS mandatory)
│       ├── src/wasp_<pkg>/
│       │   ├── __init__.py
│       │   ├── main.py                        # entrypoints: serve / worker / relay
│       │   ├── config.py                      # pydantic-settings (WASP_<SERVICE>_, extra="forbid")
│       │   ├── domain/                        # pure domain logic (zero I/O imports)
│       │   ├── application/                   # use cases + port protocols
│       │   ├── adapters/                      # SQLAlchemy repos, gRPC clients, external adapters
│       │   ├── api/                           # gRPC servicers, FastAPI routers, Temporal workflows/activities
│       │   └── events/                        # CloudEvents producers & idempotent inbox consumers
│       └── tests/{unit,contract,integration}/
├── connectors/                                # 30 curated connectors (data manifests + optional handlers)
│   └── <vendor>/
│       ├── manifest.yaml                      # connector-manifest.v1
│       ├── handler.py                         # optional custom Python handler
│       ├── fixtures/                          # recorded HTTP/SQL fixtures
│       └── tests/test_contract.py
├── sandbox-images/
│   ├── python-runner/Dockerfile               # python:3.15-slim + uv runner, UID 10001
│   ├── deno-runner/Dockerfile                 # pinned denoland/deno runner, UID 10001
│   ├── egress-proxy/envoy.yaml                # transparent per-tenant DNS/CIDR allowlist proxy
│   └── firecracker/                           # (P3) guest kernel config, rootfs builder, vsock agent
├── apps/
│   └── web/                                   # Next.js 16 App Router BFF + Studio (STRICTLY NO src/)
├── packages/                                  # Shared pnpm TypeScript packages
│   ├── ir-types/                              # GENERATED TS interfaces + Zod schemas from wasp.ir.v1.json
│   └── api-client/                            # GENERATED openapi-typescript + openapi-fetch client from api-gateway
├── deploy/
│   ├── docker/
│   │   ├── python-base/Dockerfile             # wasp/python-base:3.15 (and Dockerfile.fips in P3)
│   │   ├── python-base-314/Dockerfile         # optional 3.14 wheel-lag fallback (ADR-007)
│   │   └── node-base/Dockerfile               # wasp/node-base:22-alpine (pnpm + standalone runner)
│   ├── compose/
│   │   ├── postgres/init/*.sql                # DBs, per-service schemas, NOBYPASSRLS roles
│   │   ├── keycloak/realm-wasp.json           # realm, Organizations, mappers, clients, dev users
│   │   ├── envoy/envoy.yaml                   # TLS edge routing: / -> web, /hooks/* -> event-ingress
│   │   ├── temporal/dynamicconfig.yaml        # matching.enableFairness=true, useNewMatcher=true
│   │   ├── openbao/bootstrap.sh               # dev Transit + KV v2 mount setup
│   │   ├── opa/config.yaml                    # policy bundle loader -> services/iam/policies
│   │   ├── otel/collector.yaml                # OTLP 1.12.0 -> Loki, Tempo, Mimir/Prometheus
│   │   └── grafana/{provisioning,dashboards}/ # provisioned JSON dashboards
│   └── helm/
│       └── wasp/                              # Umbrella Helm chart + charts/<service>/ + values-{ha,byoc-control,byoc-dataplane,airgap}.yaml
├── tools/
│   ├── wasp-cli/                              # Typer CLI: ir, expr, test, gitops, airgap, license, worker
│   ├── codegen/                               # Scripts behind `just gen-*` + service-template scaffold
│   ├── cobuilder-bench/                       # 100-scenario NL prompt benchmark suite + scorer
│   ├── dev-seed/                              # Idempotent dev-login persona/mock-data seeder + mock-upstreams responder
│   ├── airgap/                                # (P3) OCI digest bundler, mirror importer, offline verifier
│   └── ci-templates/                          # (P2) Customer workflow-repo GitHub Actions & GitLab CI templates
├── tests/
│   ├── e2e/                                   # Cross-service API E2E tests (Journeys 1–4)
│   ├── chaos/                                 # SIGKILL recovery, LIFO saga, broker partitions, DR failover
│   ├── load/                                  # k6 + Temporal 1k & 50k steps/sec load harnesses
│   └── security/                              # RLS matrix, ZAP, RBAC/ABAC exhaustive, sandbox escape, RAG zero-leak
├── docs/
│   ├── System Ideation.md
│   ├── WASP - Software Definition Document.md
│   ├── QnA.md
│   ├── WASP - Development Guide.md            # This document
│   ├── adr/                                   # ADR-006 through ADR-020 individual records
│   ├── versions.md                            # Verified pinned versions + dates + source URLs
│   └── runbooks/                              # Per-service & incident operational runbooks
└── .github/workflows/                         # ci.yml, images.yml, e2e.yml, chaos-nightly.yml, release.yml, codeql.yml
```

### 4.2 `apps/web` Directory Layout (Strictly NO `src/` Folder)

```text
apps/web/
├── AGENTS.md                                  # Existing Next.js 16 agent rules (preserve verbatim)
├── PRODUCT.md                                 # Product brief captured via `impeccable` (P1-WEB-001)
├── DESIGN.md                                  # Design system tokens & Operate-mode rules (P1-WEB-001)
├── app/                                       # App Router root directly under apps/web/
│   ├── layout.tsx                             # Root HTML, fonts, ThemeProvider (dark default), QueryProvider, Toaster
│   ├── globals.css                            # Tailwind 4 @import + semantic dark/light design tokens
│   ├── (public)/
│   │   ├── sign-in/page.tsx                   # Keycloak OIDC sign-in landing
│   │   ├── dev-login/page.tsx                 # Dev-only persona & mock-scenario switcher (404 outside WASP_ENV=dev)
│   │   └── forms/[formSlug]/page.tsx          # Schema-driven Auto-UI intake forms (P2)
│   ├── (studio)/                              # Authenticated Operator Studio shell
│   │   ├── layout.tsx                         # Sidebar, topbar, tenant org switcher, command palette (Cmd+K)
│   │   ├── page.tsx                           # Operational dashboard (recent runs, pending HITL, cost summary)
│   │   ├── workflows/page.tsx                 # Workflow catalog + search + create
│   │   ├── workflows/new/page.tsx             # Template or Co-Builder prompt start
│   │   ├── workflows/[workflowId]/page.tsx    # 60 FPS Visual Canvas + Config Drawer + Co-Builder panel
│   │   ├── workflows/[workflowId]/versions/page.tsx
│   │   ├── workflows/[workflowId]/runs/page.tsx
│   │   ├── workflows/[workflowId]/partitions/page.tsx  # Batch partition heatmap & backfill (P3)
│   │   ├── runs/[runId]/page.tsx              # Visual Execution Inspector + Waterfall + Replay From Here
│   │   ├── approvals/page.tsx                 # HITL approval queue
│   │   ├── approvals/[taskId]/page.tsx        # Side-by-side evidence + editable_fields form
│   │   ├── connectors/page.tsx                # Curated 30+ connector catalog
│   │   ├── connectors/import/page.tsx         # OpenAPI 3.1.1 / Webhook / MCP (2026-07-28) importer wizard
│   │   ├── connections/page.tsx               # Secret refs & OAuth 2.1 PKCE connections
│   │   ├── environments/page.tsx              # Dev / Staging / Prod bindings (P2)
│   │   ├── releases/page.tsx                  # Signed bundles, Promote & <5s Rollback (P2)
│   │   ├── dlq/page.tsx                       # Tenant-isolated DLQ & batch replay (P2)
│   │   ├── knowledge/page.tsx                 # RAG document sources & ACL collections (P2)
│   │   ├── workers/page.tsx                   # External GPU/on-prem worker pool fleet (P3)
│   │   ├── lineage/page.tsx                   # OpenLineage dataset lineage explorer (P3)
│   │   ├── usage/page.tsx                     # Metering (BNT, compute, seats, tokens) & FinOps budgets
│   │   └── admin/{members,groups,roles,policies,audit,budgets,license,git,data-planes}/page.tsx
│   └── api/
│       ├── auth/[...all]/route.ts             # Better Auth OIDC route handler
│       ├── dev-auth/{login,logout,seed}/route.ts  # Dev-only persona login/logout/reset (404 outside WASP_ENV=dev)
│       ├── bff/[...path]/route.ts             # Strict allowlisted JSON BFF proxy -> api-gateway
│       ├── runs/[runId]/events/route.ts       # SSE streaming proxy -> api-gateway SSE
│       ├── uploads/presign/route.ts           # Presigned ObjectStorage upload broker
│       └── health/route.ts                    # Liveness/readiness endpoint
├── components/
│   ├── ui/                                    # shadcn/ui Radix primitives
│   ├── shell/                                 # AppSidebar, TopBar, TenantSwitcher, CommandPalette, ThemeToggle, DevPersonaBanner
│   ├── canvas/                                # React Flow canvas, typed nodes/edges, Palette, MiniMap, PortValidator
│   ├── node-config/                           # NodeConfigDrawer, JsonFieldMapper, CelExpressionInput, CompensationEditor
│   ├── code/                                  # MonacoCodeEditor (locked SHA-256 badge), MonacoDiffViewer
│   ├── cobuilder/                             # CoBuilderPanel, ScopeNodeChips, SafetyDiffTabs, DryRunTraceViewer
│   ├── inspector/                             # RunCanvasOverlay, StepWaterfall, ArtifactPreview, SagaStackView, ReplayModal
│   ├── autoui/                                # ShadcnRjsfForm, PresignedFileWidget, FallbackJsonWidget, EvidencePanel
│   └── common/                                # DataTable, EmptyState, ErrorBoundary, StatusBadge
├── lib/
│   ├── server/                                # Every file imports 'server-only': gateway.ts, session.ts, bff-allowlist.ts, sse.ts
│   ├── client/                                # Browser fetch wrapper for /api/bff/*, TanStack query key factories
│   ├── ir/                                    # IR <-> React Flow bidirectional adapter, elkjs auto-layout, RFC 6902 patch builders
│   ├── auth.ts                                # Better Auth server instance (Keycloak genericOAuth + Postgres web schema)
│   ├── auth-client.ts                         # Better Auth React client
│   └── env.ts                                 # Strict Zod server/client env validation
├── stores/                                    # Zustand stores (canvasStore, selectionStore, coBuilderStore)
├── hooks/                                     # useRunEventsSSE, useAutosaveDraft, useKeyboardCanvas
├── proxy.ts                                   # Next.js 16 Proxy (optimistic cookie redirect ONLY)
├── e2e/                                       # Playwright specs + axe-core checks
├── next.config.ts                             # output: 'standalone', outputFileTracingRoot: '../../', cacheComponents: true
├── components.json                            # shadcn/ui aliases -> @/components, @/lib (NO src/)
├── vitest.config.ts
├── playwright.config.ts
├── tsconfig.json                              # paths: { "@/*": ["./*"] }
└── package.json
```

---

## 5. Technology Stack & Version Pinning Policy

### 5.1 Pinning Rules

1. **Verify latest stable at bootstrap (`P1-FND-001`)**: Never guess package versions from training data. Query PyPI, npm, and OCI registries for the latest stable versions and record them in `docs/versions.md` with date, source URL, and license.
2. **Python (`uv.lock`)**: Root `pyproject.toml` declares compatible bounds (`>=X.Y,<X+1`), except supply-chain sensitive packages (`litellm`, `cryptography`, `temporalio`) pinned tightly; `uv.lock` commits exact hashes and CI runs `uv sync --frozen`.
3. **TypeScript (`pnpm-lock.yaml`)**: Exact versions for `next`, `react`, `react-dom`, `@xyflow/react`, `better-auth`, `tailwindcss`; CI runs `pnpm install --frozen-lockfile`.
4. **Containers**: Production Helm values and air-gapped bundles pin every image by immutable `@sha256:` digest. Dev `compose.yaml` pins minor versions (`postgres:18-alpine`, `redis:8-alpine`) and CI resolves digests nightly.
5. **Protocol constants** (in `libs/wasp-common/src/wasp_common/protocols.py`):
   - CloudEvents: `1.0.2`
   - OpenAPI: `3.1.1`
   - MCP: `2026-07-28`
   - OTLP: `1.12.0`
   - SCIM: `2.0` (RFC 7643 / RFC 7644 / RFC 9865)
   - OAuth: `2.1` (PKCE `S256` mandatory)

### 5.2 Baseline Technology Matrix

| Layer                      | Technology                                                                                                                                                                                                               | Notes / Policy                                                                            |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Python runtime             | CPython `3.15.3+` (standard GIL build)                                                                                                                                                                                 | Per-service `3.14` exception allowed via `ADR-007` only for lagging native wheels     |
| Python tooling             | `uv`, `ruff`, `mypy --strict`, `import-linter`, `pip-audit`                                                                                                                                                    | Single `uv.lock` at repo root                                                           |
| REST APIs                  | FastAPI + Uvicorn (`uvloop`, `httptools`) + Pydantic v2 + `pydantic-settings`                                                                                                                                      | Used in `api-gateway`, `event-ingress`, and service health servers                    |
| Internal RPC               | `grpcio`, `grpcio-tools`, `grpcio-health-checking`, `grpcio-reflection`, `mypy-protobuf`, `buf`                                                                                                              | Async `grpc.aio` everywhere                                                             |
| Persistence                | PostgreSQL `18` + `pgvector 0.8+`, SQLAlchemy 2.x async, `asyncpg`, Alembic, `uuid-utils` (UUIDv7)                                                                                                               | Schema-per-service, `NOBYPASSRLS` roles, `FORCE ROW LEVEL SECURITY`                   |
| Durable engine             | Temporal Server + Temporal UI + `temporalio` Python SDK                                                                                                                                                                | PostgreSQL persistence; `matching.enableFairness=true`, `matching.useNewMatcher=true` |
| Expressions & Schemas      | `cel-python`, `jsonschema` (Draft 2020-12 + `referencing` + format checkers), `jsonpatch` (RFC 6902), `sqlglot`                                                                                                | Single authoritative Python evaluator (`ADR-015`)                                       |
| Outbound HTTP & Testing    | `httpx` (HTTP/2), `respx`, `pytest`, `pytest-asyncio`, `hypothesis`, `testcontainers`, `syrupy`                                                                                                            | Zero real network in unit/contract/integration tests                                      |
| LLM & PII                  | `litellm` (in-process SDK, pinned + `telemetry=False`), `presidio-analyzer`, `presidio-anonymizer`                                                                                                               | Wrapped by WASP governance in `model-router` (`ADR-010`)                              |
| RAG & Vectors (P2)         | `pypdf`, `python-docx`, `markdown-it-py`, `trafilatura` (lean default); `docling` (optional `rag-ocr`); `pgvector`, `qdrant-client`, `pinecone`, `weaviate-client`                                   | Mandatory ACL pre-filter hybrid RRF (`ADR-017`)                                         |
| Policy & Security          | OPA sidecar (Rego v1), `cryptography` (AES-256-GCM, Ed25519), `PyJWT[crypto]`, `hvac` (OpenBao/Vault), `aioboto3` (S3/MinIO)                                                                                     | Zero plaintext secrets in IR/DB/logs                                                      |
| Observability              | `structlog`, `opentelemetry-sdk`, OTLP exporters, `temporalio.contrib.opentelemetry`, Grafana LGTM                                                                                                                 | W3C Trace Context + Span Links across HITL waits                                          |
| Frontend (`apps/web`)    | Next.js `16.5.1+`, React `19.3.1+`, TypeScript `5.x` strict, Tailwind `4.3.3+`, `pnpm` (Corepack)                                                                                                              | Strictly **NO `src/` directory**; preserve `apps/web/AGENTS.md`                 |
| Frontend UI & State        | `shadcn/ui` (Radix), `lucide-react`, `sonner`, `@xyflow/react`, `elkjs`, `zustand`, `@tanstack/react-query`, `@monaco-editor/react`, `@rjsf/core` + `@rjsf/validator-ajv8`, `zod`, `better-auth` | Dual theme (`impeccable` `Operate` mode)                                              |
| Frontend Contracts & Tests | `openapi-typescript`, `openapi-fetch`, `json-schema-to-typescript`, Vitest, Testing Library, Playwright, `@axe-core/playwright`                                                                                  | Generated from Python sources of truth                                                    |
| Infrastructure             | PostgreSQL 18 + pgvector, Temporal, Keycloak (Organizations), MinIO, Redis 8, OpenBao, OPA, Envoy, OTel Collector, Grafana LGTM, Qdrant, Presidio, Docling, Ollama, Mailpit, Kafka KRaft (P2)                            | Managed via `compose.yaml` profiles & Helm umbrella chart                               |
| Packaging & Security CI    | Docker BuildKit / `buildx` (amd64+arm64), `hadolint`, `trivy`, `syft` (SBOM), `cosign`, `gitleaks`, CodeQL, `k6`, `just`                                                                                 | Multi-arch signed images; air-gapped OCI bundler in P3                                    |

---

## 6. Cross-Cutting Engineering Conventions

### 6.1 Python Microservice Hexagonal Template

Every service under `services/<name>/` is scaffolded from `tools/codegen/service-template` (`P1-FND-006`). Dependency direction is strictly inward (`api -> application -> domain`; `adapters -> application, domain`; `domain` has **zero** imports from `adapters`, `api`, `sqlalchemy`, `grpc`, `fastapi`, or `httpx`), enforced in CI by `import-linter`:

```toml
# Root pyproject.toml snippet for import-linter
[tool.importlinter]
root_packages = ["wasp_common", "wasp_ir", "wasp_run_service"]

[[tool.importlinter.contracts]]
name = "Hexagonal domain purity"
type = "forbidden"
source_modules = ["wasp_*.domain"]
forbidden_modules = ["wasp_*.adapters", "wasp_*.api", "sqlalchemy", "grpc", "fastapi", "httpx", "redis"]
```

Standard `config.py` and `main.py` pattern:

```python
# services/run-service/src/wasp_run_service/config.py
from pydantic import Field, PostgresDsn, RedisDsn
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="WASP_RUN_", env_file=None, extra="forbid")

    env: str = Field("dev", alias="WASP_ENV")              # dev | test | staging | prod
    airgap_mode: bool = Field(False, alias="WASP_AIRGAP_MODE")
    grpc_port: int = 50062
    http_port: int = 8080                                   # /healthz, /readyz
    database_url: PostgresDsn                               # role: run_service_svc (NOBYPASSRLS)
    redis_url: RedisDsn
    temporal_target: str = "temporal:7233"
    temporal_namespace: str = "wasp-dev"
    principal_jwks_url: str = "http://api-gateway:8080/.well-known/internal-jwks.json"
    otel_endpoint: str | None = Field(None, alias="OTEL_EXPORTER_OTLP_ENDPOINT")
```

```python
# services/run-service/src/wasp_run_service/main.py
import asyncio
from wasp_common.app import ServiceApp
from wasp_proto.wasp.runs.v1 import runs_pb2_grpc
from .config import Settings
from .api.grpc import RunServicer

def main() -> None:
    settings = Settings()  # Fails fast on missing/invalid env vars
    app = ServiceApp(name="run-service", settings=settings)
    app.register_readiness_check("postgres", app.check_postgres)
    app.register_readiness_check("redis", app.check_redis)
    app.register_readiness_check("temporal", app.check_temporal)
    app.add_grpc_servicer(runs_pb2_grpc.add_RunServiceServicer_to_server, RunServicer.factory(app))
    app.add_background(app.outbox_relay(schema="runs", stream="wasp.events.runs"))
    asyncio.run(app.run())  # SIGTERM -> unready -> drain <=25s -> close pools

if __name__ == "__main__":
    main()
```

**Mandatory in every service**:

- `GET /healthz` (process alive) and `GET /readyz` (all required DB/Redis/Temporal/Adapter health checks passing; failure removes pod from K8s readiness per `REQ-027`), plus `grpc.health.v1`.
- Graceful `SIGTERM`/`SIGINT` drain (`<=25 s`, matching K8s `terminationGracePeriodSeconds: 30`).
- Explicit timeouts on every outbound call (`grpc` deadline, `httpx.Timeout(connect=3.0, read=15.0, write=10.0, pool=5.0)`, Postgres role `statement_timeout = '15s'`).
- Bounded exponential backoff with full jitter (`wasp_common.retry`) **only** on idempotent operations.
- `README.md` with service overview, env var table, RPC list, events emitted/consumed, and runbook reference.

### 6.2 Closed Error Taxonomy & Wire Mapping

All application errors subclass `wasp_common.errors.WaspError(code: ErrorCode, message: str, details: dict[str, Any], retryable: bool)` using the closed `ErrorCode` `StrEnum` (full table in Appendix A).

- **gRPC**: `ErrorInterceptor` catches `WaspError` → maps `ErrorCode` to `grpc.StatusCode` + attaches `google.rpc.ErrorInfo(reason=err.code, domain="wasp.dev", metadata=...)`. Unhandled exceptions return `INTERNAL` with `trace_id` only (never raw tracebacks).
- **REST (`api-gateway`)**: Returns **RFC 9457 `application/problem+json`**:
  ```json
  {
    "type": "https://docs.wasp.dev/errors/IR_CONFLICT",
    "title": "Workflow Draft Conflict",
    "status": 409,
    "detail": "Draft base_ir_hash sha256:abc... is stale; current head is sha256:def...",
    "instance": "/api/v1/workflows/wf_123/draft",
    "code": "IR_CONFLICT",
    "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
    "details": { "currentIrHash": "sha256:def...", "threeWayDiff": {} }
  }
  ```
- **Temporal**: Activities raise `temporalio.exceptions.ApplicationError(err.message, type=err.code.value, non_retryable=not err.retryable, details=[err.details])`.
- **Forbidden**: Empty `except:` blocks or swallowing exceptions without re-raising or recording structured error telemetry. Always chain causes (`raise WaspError(...) from exc`).

### 6.3 Multi-Tenancy & PostgreSQL Row-Level Security (RLS)

Every tenant-scoped table MUST include `tenant_id UUID NOT NULL` as the leading key/index column and enable **forced** RLS:

```sql
ALTER TABLE runs.run ENABLE ROW LEVEL SECURITY;
ALTER TABLE runs.run FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON runs.run
  USING (tenant_id = NULLIF(current_setting('wasp.tenant_id', true), '')::uuid)
  WITH CHECK (tenant_id = NULLIF(current_setting('wasp.tenant_id', true), '')::uuid);
```

- Each service connects via its own PostgreSQL role `<service>_svc` created with `NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS`, granted privileges solely on its own schema.
- Migrations run under `<service>_migrator`. Cross-tenant background jobs (reapers, partition droppers, hash-chain verifiers) run under `<service>_system` with explicit audited policies.
- Every DB query executes inside `wasp_common.db.tenant_tx(session_factory, tenant_id)`:
  ```python
  async with tenant_tx(session_factory, principal.tenant_id) as session:
      # Internally executes: SELECT set_config('wasp.tenant_id', :tid, true) (transaction-local!)
      ...
  ```
- **Mandatory RLS test**: Every schema-owning service ships `tests/integration/test_rls.py` asserting that (a) Tenant A cannot read/update/delete Tenant B's rows, (b) inserting a row with mismatched `tenant_id` fails with PostgreSQL RLS violation, and (c) executing without `wasp.tenant_id` set returns zero rows.
- Key prefixes across non-Postgres stores: Object Storage `<tenant_id>/...`, Redis `t:<tenant_id>:...`, Temporal workflow IDs `<tenant_id>:<run_id>`, Temporal fairness key `str(tenant_id)`.

### 6.4 Identity, Principal & Context Propagation

1. `api-gateway` validates incoming Keycloak access tokens (`iss`, `aud="wasp-api"`, `exp`, RS256/ES256 signature via cached JWKS refreshed on unknown `kid`).
2. `api-gateway` extracts immutable tenant UUID from Keycloak's `organization` claim (matching `X-Wasp-Tenant` header if user belongs to multiple organizations) and resolves roles/groups via `iam.ResolvePrincipal` (60 s Redis cache invalidated on SCIM/role change events).
3. `api-gateway` mints a short-lived (60 s TTL) **internal principal JWT** signed with its rotating Ed25519 key (`/.well-known/internal-jwks.json`), containing `{sub, tenant_id, roles[], groups[], clearance_level, scopes[], session_id, jti}`, passed in gRPC metadata `x-wasp-principal`.
4. Downstream services verify `x-wasp-principal` via `wasp_common.auth.PrincipalInterceptor` and bind `current_principal()`, `current_tenant()`, and `current_trace()` via `contextvars`.
5. Non-user service/worker RPCs present a service identity token minted by `iam.IssueServiceToken` (mTLS SPIFFE ID in K8s; scoped client credentials in dev).
6. `wasp_temporal.interceptors.ContextPropagation` serializes `SecurityContext` + W3C `traceparent` into Temporal headers so every workflow task and downstream activity preserves identity and trace continuity.
7. **Dev-only exception (`ADR-020`)**: Solely when `WASP_ENV == "dev"` AND `WASP_ENABLE_DEV_LOGIN == "true"`, `api-gateway` additionally accepts dev-login JWTs signed by its dedicated dev-only keypair (`iss="wasp-dev-login"`), strictly asserting `sub in DEV_PERSONA_IDS` and `tenant_id in DEV_MOCK_TENANT_IDS` before minting the standard internal `x-wasp-principal` token. Downstream services never bypass RLS, OPA, or audit logging for dev-login sessions.

### 6.5 Protobuf & gRPC Standards

- Package structure: `wasp.<domain>.v1`. Follow Google AIP naming (`Get*`, `List*` with `page_size`/`page_token`, `Create*`, `Update*` with `google.protobuf.FieldMask`, `Delete*`, and custom verbs like `ApplyDraftPatch`, `ReplayFromStep`).
- `buf lint` (`DEFAULT` ruleset) and `buf breaking --against '.git#branch=main'` run on every PR. Breaking changes require `v2`.
- Maximum gRPC message size: `4 MiB`. Any payload exceeding `256 KiB` is offloaded to `ObjectStorage` and transmitted as `wasp.common.v1.ArtifactRef`.
- Generated stubs live in `libs/wasp-proto/src/wasp_proto/` (with `mypy-protobuf` `.pyi` typing) and are checked for drift in CI.

### 6.6 REST API Standards (`api-gateway`)

- Base URL: `/api/v1`. Wire JSON uses **camelCase** (`alias_generator=to_camel`, `populate_by_name=True` on FastAPI DTOs).
- Cursor pagination: `?limit=50&cursor=<opaque_base64>` → `{ "items": [...], "nextCursor": "..." | null }`.
- Optimistic concurrency: `ETag` response header = `ir_hash` (drafts) or `etag` version; mutating `PATCH`/`PUT` requests require `If-Match` and return `409 IR_CONFLICT` or `412 Precondition Failed` on mismatch.
- Idempotency: All creating/triggering `POST` endpoints honor `Idempotency-Key` (cached 24 h in Redis keyed by `tenant_id + route + key + request_body_sha256`; mismatched body returns `422 IDEMPOTENCY_KEY_REUSED`).
- OpenAPI 3.1 schema exported deterministically by `just gen-api` to `packages/api-client/openapi.json` → `packages/api-client/src/schema.d.ts` via `openapi-typescript`.

### 6.7 Integration Events (Transactional Outbox + Inbox)

- Format: **CloudEvents 1.0.2** JSON.
  - `type`: `dev.wasp.<domain>.<entity>.<verb>.v1`
  - `source`: `/services/<service-name>`
  - `subject`: `<tenant_id>/<entity_id>`
  - Required extensions: `tenantid`, `traceparent`, `principalid`
- Every stateful service schema includes identical `outbox` and `inbox` tables:
  ```sql
  CREATE TABLE <schema>.outbox (
    id           UUID PRIMARY KEY,
    tenant_id    UUID NOT NULL,
    event_type   TEXT NOT NULL,
    subject      TEXT NOT NULL,
    traceparent  TEXT,
    principal_id TEXT,
    payload      JSONB NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at TIMESTAMPTZ
  );
  CREATE INDEX idx_<schema>_outbox_unpub ON <schema>.outbox (created_at) WHERE published_at IS NULL;

  CREATE TABLE <schema>.inbox (
    consumer     TEXT NOT NULL,
    event_id     UUID NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer, event_id)
  );
  ```
- Relay uses PostgreSQL `pg_try_advisory_lock(hashtext('<schema>_outbox'))`, polls batches of 100 rows (`FOR UPDATE SKIP LOCKED`), publishes to `EventBus`, and marks `published_at = now()`.
- Poison events failing 10 consumer attempts move to `wasp.events.dlq.<consumer>` and increment `wasp_dlq_messages_total`.

### 6.8 Database & Migration Conventions

- Shared PostgreSQL 18 cluster in dev and standard HA; one schema per service (`iam`, `workflow`, `cobuilder`, `connectors`, `gitops`, `metering`, `ingress`, `runs`, `secrets`, `sandbox`, `models`, `retrieval`, `notifier`, `tasks`, `web`). Zero cross-schema joins or foreign keys.
- Separate databases on the cluster: `wasp` (all WASP service schemas + `web`), `temporal`, `temporal_visibility`, `keycloak`.
- Primary keys use **UUIDv7** (`uuid_utils.uuid7()`) for monotonic B-tree locality.
- Append-heavy tables (`runs.run_step_event`, `iam.audit_log`, `metering.usage_event`) use **native PostgreSQL monthly range partitioning** on `recorded_at`/`created_at`, enabling instant partition drop/archive without MVCC vacuum bloat (`SDD RSK-003`).
- Every service maintains its own `migrations/` directory with `version_table_schema=<schema>`. Heavy indexes run in non-transactional migrations using `CREATE INDEX CONCURRENTLY`.

### 6.9 Pluggable Adapter Ports (`libs/wasp-adapters`)

All infrastructure adapters implement async `typing.Protocol` interfaces and expose `health_check()` wired into `/readyz`:

```python
from collections.abc import AsyncIterator, Sequence
from contextlib import AbstractAsyncContextManager
from datetime import timedelta
from typing import Protocol
from uuid import UUID

class ObjectStorage(Protocol):
    async def put_object(
        self, tenant_id: UUID, key: str, data: AsyncIterator[bytes],
        *, expected_sha256: str | None = None, content_type: str = "application/octet-stream",
    ) -> ArtifactRef: ...
    async def get_object(
        self, tenant_id: UUID, ref: ArtifactRef, *, verify_sha256: bool = True,
    ) -> AsyncIterator[bytes]: ...  # Raises ARTIFACT_INTEGRITY_ERROR on hash mismatch
    async def presign_upload(self, tenant_id: UUID, key: str, *, ttl: timedelta, max_bytes: int) -> PresignedUpload: ...
    async def presign_download(self, tenant_id: UUID, ref: ArtifactRef, *, ttl: timedelta) -> str: ...
    async def delete_prefix(self, tenant_id: UUID, prefix: str) -> None: ...
    async def health_check(self) -> None: ...

class SecretVault(Protocol):
    async def resolve_secret(self, tenant_id: UUID, ref: SecretRef) -> ZeroizableSecret: ...
    async def put_secret(self, tenant_id: UUID, ref: SecretRef, value: bytes, *, metadata: dict[str, str]) -> str: ...
    async def delete_secret(self, tenant_id: UUID, ref: SecretRef) -> None: ...
    async def encrypt_dek(self, tenant_id: UUID, plaintext_dek: bytes) -> WrappedKey: ...
    async def decrypt_dek(self, tenant_id: UUID, wrapped: WrappedKey) -> bytes: ...
    async def destroy_tenant_kek(self, tenant_id: UUID) -> None: ...  # Cryptographic erasure (GDPR)
    async def health_check(self) -> None: ...

class EventBus(Protocol):
    async def publish(self, stream: str, events: Sequence[CloudEvent]) -> None: ...
    def subscribe(self, stream: str, group: str, consumer: str) -> AsyncIterator[EventDelivery]: ...
    async def health_check(self) -> None: ...

class DistributedLock(Protocol):
    def acquire(self, key: str, *, ttl: timedelta, wait: timedelta) -> AbstractAsyncContextManager[LockLease]: ...

class RateLimiter(Protocol):
    async def acquire(self, key: str, *, rate_per_sec: float, burst: int, cost: int = 1) -> RateLimitDecision: ...

class ConcurrencySemaphore(Protocol):
    def slot(self, key: str, *, limit: int, ttl: timedelta) -> AbstractAsyncContextManager[None]: ...

# Phase 2 Ports
class VectorStore(Protocol):
    async def verify_acl_indexes(self, collection: str) -> None: ...  # Raises ACL_INDEX_MISSING
    async def upsert_chunks(self, collection: str, tenant_id: UUID, chunks: Sequence[IndexedChunk]) -> None: ...
    async def hybrid_search(
        self, collection: str, security_ctx: SecurityContext, query: HybridQuery, *, top_k: int,
    ) -> list[RetrievedChunk]: ...  # Mandatory index-level pre-filter ONLY
    async def delete_document(self, collection: str, tenant_id: UUID, doc_id: str) -> None: ...
    async def health_check(self) -> None: ...

class GitProvider(Protocol):
    async def get_tree(self, repo: RepoRef, ref: str) -> dict[str, bytes]: ...
    async def create_branch_and_pr(self, repo: RepoRef, pr: PullRequestSpec) -> PullRequestRef: ...
    async def verify_webhook(self, headers: dict[str, str], body: bytes, secret: bytes) -> GitWebhookEvent: ...
    async def health_check(self) -> None: ...
```

### 6.10 Secrets Hygiene & Inline Log Scrubbing

- Plaintext secrets are **never** stored in IR YAML, Git repos, Postgres journal/projection tables, Redis caches, browser storage, or Co-Builder LLM prompts.
- `ZeroizableSecret` wraps a `bytearray` context manager that zeroes its bytes on `__exit__` (best-effort in CPython) and overrides `__repr__`/`__str__` to return `"[REDACTED_SECRET]"`.
- `structlog` processor `wasp_common.logging.scrub_secrets` and OTel `ScrubbingSpanProcessor` redact: (a) any secret value registered in the active activity context, (b) `Bearer ...`, JWTs (`eyJ...`), AWS/Stripe/OpenAI/Anthropic key patterns, and (c) dictionary keys matching `(?i)(secret|token|password|api[_-]?key|authorization|private[_-]?key|dsn)`.

### 6.11 Observability (OTLP 1.12.0)

- Every service configures OTLP gRPC export conforming to OTLP `1.12.0` (hex `traceId`/`spanId`, integer enum JSON).
- W3C `traceparent`/`tracestate`/`baggage` propagate through HTTP, gRPC, CloudEvents, Temporal headers, MCP `_meta`, and outbound connector calls. Multi-day HITL resumes link back to the root run span via **OTel Span Links**.
- Mandatory metric catalog (matching SDD §13.1):
  - `wasp_step_transition_latency_ms` (histogram, labels: `tenant`, `node_type`)
  - `wasp_queue_depth_by_tenant` (gauge, labels: `tenant`, `task_queue`)
  - `wasp_sandbox_cold_start_ms` (histogram, labels: `runtime`, `language`)
  - `wasp_llm_tokens_total` (counter, labels: `provider`, `model`, `tenant`, `direction`)
  - `wasp_llm_cost_micros_total` (counter, labels: `provider`, `model`, `tenant`)
  - `wasp_saga_compensations_total` (counter, labels: `status`, `tenant`)
  - `wasp_dlq_messages_total` (counter, labels: `source`, `tenant`)

### 6.12 Security Baseline

- **SSRF Guard** (`libs/wasp-connector-sdk/src/wasp_connector_sdk/ssrf.py`): Resolves hostnames via `socket.getaddrinfo`, rejects `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16` (cloud metadata), `::1`, `fc00::/7`, `fe80::/10`, and `fd00:ec2::254` unless explicitly allowlisted in tenant egress policy. Pins the resolved IP on connect and re-validates every HTTP redirect hop.
- **Subprocess safety**: Always invoke binaries via `asyncio.create_subprocess_exec(binary, *args)`—never `shell=True`.
- **Container hardening**: Multi-stage minimal images, `USER 10001:10001`, `read_only: true`, `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`, K8s Pod Security Standard `restricted`.
- **Supply-chain gates**: `gitleaks` (pre-commit + CI), `hadolint` (Dockerfiles), `trivy` (fail on `CRITICAL`), `pip-audit` + `pnpm audit` (fail on unwaived `HIGH`), GitHub CodeQL.

### 6.13 Testing Pyramid & Coverage Gates

| Level                | Python Tools                                                                                     | Frontend Tools                         | Cadence                  |
| -------------------- | ------------------------------------------------------------------------------------------------ | -------------------------------------- | ------------------------ |
| Unit & Property      | `pytest`, `hypothesis` (IR/CEL/Patch Guard/Saga)                                             | `Vitest`, `@testing-library/react` | Every push               |
| Contract             | In-process gRPC server tests, `respx` recorded connector & LLM fixtures                        | `openapi-fetch` + `msw`            | Every push               |
| Integration          | `testcontainers` (Postgres 18+pgvector, Redis 8, MinIO, OpenBao, Qdrant) + RLS isolation tests | —                                     | Every push               |
| Workflow Determinism | `temporalio.testing.WorkflowEnvironment` (time-skipping) + `Replayer` over golden histories  | —                                     | Every push               |
| E2E                  | Cross-service `pytest` (`tests/e2e`, Journeys 1–4) against Compose                          | Playwright + `@axe-core/playwright`  | PR to `main` + nightly |
| Chaos                | Mid-step `docker kill -s SIGKILL` workers, Toxiproxy latency/partitions, DB failover           | —                                     | Nightly                  |
| Load & Soak          | `k6` (gateway) + Temporal 1k / 50k steps/sec & 250k sleeping-run harness                       | Canvas 100-node 60 FPS check           | Weekly + release         |
| Security             | OWASP ZAP, RBAC/ABAC matrix, sandbox breakout suite, RAG zero-leak probes                        | CSP / header checks                    | Nightly + release        |

**Coverage minimums**: `libs/wasp-ir` ≥ **95%** line & branch; other `libs/*` ≥ **85%**; `services/*` ≥ **80%**; `apps/web/lib/` ≥ **80%**. Tests must be 100% deterministic (frozen clocks, seeded RNG, zero real external network).

### 6.14 Frontend Next.js 16 & `impeccable` Conventions Summary

- **Strictly no `src/` folder** in `apps/web/`. Path alias `@/*` resolves to `apps/web/*`.
- Before implementing or modifying Next.js features, read the matching guide in `apps/web/node_modules/next/dist/docs/`.
- `apps/web/proxy.ts` (Next.js 16 replacement for `middleware.ts`) performs optimistic cookie presence checks **only**; real session & tenant authorization run in Server Components, Server Actions, and Route Handlers.
- Server-only files under `apps/web/lib/server/` begin with `import "server-only";`.
- Because `cacheComponents: true` is active in `next.config.ts`, wrap request-time dynamic Server Components (`cookies()`, `headers()`) in `<Suspense>` and cache static/catalog fetches explicitly with `'use cache'`, `cacheLife`, and `cacheTag`.
- Visual craft & UX governance follow `.agent/skills/impeccable/SKILL.md` in **`Operate` mode** (`PRODUCT.md`, `DESIGN.md`, dual-theme dark-default + light Tailwind 4 semantic tokens, WCAG 2.2 AA, full keyboard operability on the canvas).

---

## 7. Canonical IR `wasp.ir/v1` — Implementation Spec

### 7.1 Pydantic v2 Source-of-Truth Model Hierarchy (`libs/wasp-ir`)

Every WASP workflow—whether created via drag-and-drop, AI Co-Builder, or GitOps—serializes to one deterministic `WorkflowIR` (`apiVersion: wasp.ir/v1`). Layout coordinates live in a non-executable `ui_layout` sidecar/section so dragging a node on the canvas never changes `ir_hash` or triggers CI re-certification (`SDD ADR-003`).

```python
# libs/wasp-ir/src/wasp_ir/models.py (abbreviated authoritative contract)
from typing import Annotated, Any, Literal
from pydantic import BaseModel, ConfigDict, Field, model_validator

class StrictModel(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True, populate_by_name=True)

class SecretBinding(StrictModel):
    ref: str = Field(pattern=r"^secret://[a-z0-9_-]+/[a-zA-Z0-9._-]+$")
    required: bool = True

class RetryPolicySpec(StrictModel):
    max_attempts: int = Field(4, ge=1, le=20)
    initial_backoff_ms: int = Field(500, ge=100, le=60_000)
    max_backoff_ms: int = Field(30_000, ge=500, le=3_600_000)
    jitter: Literal["full", "none"] = "full"

class WorkflowPolicies(StrictModel):
    max_run_duration_sec: int = Field(604_800, ge=1, le=31_536_000)
    max_total_cost_usd: float = Field(1.50, ge=0.0)
    pii_redaction_profile: str = "default"               # e.g. "strict-pci-hipaa" | "off"
    pii_mode: Literal["irreversible", "reversible_scoped"] = "irreversible"
    pii_fail_closed: bool = True
    default_retry: RetryPolicySpec = RetryPolicySpec()

class CompensationSpec(StrictModel):
    node_type: str
    version: str
    auth_ref: str | None = None
    inputs: dict[str, Any] = Field(default_factory=dict)
    retry: RetryPolicySpec = RetryPolicySpec(max_attempts=10, initial_backoff_ms=1000, max_backoff_ms=300_000)

class BaseNode(StrictModel):
    id: str = Field(pattern=r"^[a-z][a-z0-9_]{1,63}$")
    label: str | None = None
    timeout_sec: int = Field(30, ge=1, le=86_400)
    retry: RetryPolicySpec | None = None
    idempotency_key_expr: str | None = None
    input_schema: dict[str, Any] | None = None           # JSON Schema Draft 2020-12
    output_schema: dict[str, Any] | None = None          # JSON Schema Draft 2020-12
    compensation: CompensationSpec | None = None
    on_error_edge: str | None = None

class EdgeSpec(StrictModel):
    id: str = Field(pattern=r"^[a-zA-Z0-9_-]{1,64}$")
    source: str = Field(alias="from")
    target: str = Field(alias="to")
    port: Literal["default", "true", "false", "error", "refusal", "bound_exceeded", "timeout", "rejected"] = "default"
    condition: str = "true"                              # CEL expression

class WorkflowMetadata(StrictModel):
    workflow_id: str
    tenant_id: str
    version: str                                         # semver
    ir_hash: str | None = None                           # sha256 over canonical JSON excl. ir_hash & ui_layout
    environment_bindings: dict[str, list[SecretBinding]] = Field(default_factory=lambda: {"secrets": []})

class WorkflowIR(StrictModel):
    api_version: Literal["wasp.ir/v1"] = Field("wasp.ir/v1", alias="apiVersion")
    kind: Literal["Workflow"] = "Workflow"
    metadata: WorkflowMetadata
    policies: WorkflowPolicies = WorkflowPolicies()
    inputs_schema: dict[str, Any]                        # JSON Schema Draft 2020-12
    outputs_schema: dict[str, Any] | None = None
    nodes: list[NodeUnion]                               # Discriminated union on `type`
    edges: list[EdgeSpec]
```

### 7.2 Complete Node Type Catalog (`NodeUnion`)

| Node `type`                         | Phase        | Key Required Fields                                                                                                                                                                                                   | Determinism / Governance Rules                                                                                                                   |
| ------------------------------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `trigger.webhook`                   | P1           | `path_slug`, `signature_scheme` (`hmac_sha256` \| `rsa_pss` \| `none`), `secret_ref`, `output_schema`                                                                                                   | Entry node; inbound payload validated against `inputs_schema`                                                                                  |
| `trigger.schedule`                  | P1           | `cron` (5-field UTC), `timezone`, `partition_scheme` (P3: `daily` \| `hourly` \| `custom`)                                                                                                                | Synced to Temporal Schedules by `event-ingress`                                                                                                |
| `trigger.manual` / `trigger.form` | P1/P2        | `form_slug`, `rbac_groups[]`, `require_auth`                                                                                                                                                                    | Renders Auto-UI intake form from `Workflow.inputs_schema` (`REQ-006`)                                                                        |
| `control.if` / `control.switch`   | P1           | `cases: [{name, condition_cel, target_port}]`, `default_port`                                                                                                                                                     | Pure CEL evaluated inside workflow; zero external I/O                                                                                            |
| `control.loop.for`                  | P1           | `items_expr`, `item_var`, `max_iterations` (`<= 1000`), `body_entry_node`                                                                                                                                   | Hard compile-time `max_iterations` required                                                                                                    |
| `control.loop.while`                | P1           | `condition_cel`, `max_iterations` (`<= 1000`), `body_entry_node`                                                                                                                                              | One of only 2 node types allowed to close a graph cycle                                                                                          |
| `map.parallel`                      | P1 (P3 ext.) | `items_expr` (or `$wasp_ref` manifest), `max_concurrency` (`1..256`), `child_subgraph`, `reducer`                                                                                                         | Executes via chunked Temporal Child Workflows (`REQ-025`)                                                                                      |
| `timer.sleep`                       | P1           | `delay_sec` XOR `sleep_until_expr` (ISO-8601)                                                                                                                                                                     | Zero-compute durable Temporal timer (`REQ-021`)                                                                                                |
| `hitl.approval`                     | P1           | `assignee_groups[]`, `timeout_sec`, `escalation` (`reassign` \| `auto_reject` \| `compensate`), `editable_fields[]`, `evidence_expr`                                                                  | Zero-compute Temporal Update pause; edits validated against `editable_fields` schema (`REQ-016`)                                             |
| `connector.<vendor>.<op>`           | P1           | `version` (pinned `major.minor.x`), `auth_ref`, `inputs{}`, `pagination?`, `rate_limit?`                                                                                                                  | Runs on `wasp-connectors`; `idempotent: false` connectors require pre-flight guard or HITL                                                   |
| `http.request`                      | P1           | `method`, `url_expr`, `headers`, `body`, `auth_ref?`, `egress_profile`                                                                                                                                    | Enforces SSRF guard + `Idempotency-Key` + pagination                                                                                           |
| `sql.query`                         | P1           | `connection_ref`, `query` (parameterized), `params{}`, `read_only: bool`, `max_rows` (`<= 50_000`)                                                                                                        | Executed via parameterized `sqlglot` proxy (never raw string interpolation)                                                                    |
| `code.python`                       | P1           | `runtime: "python3.15-sandbox"`, `locked: bool`, `code_sha256`, `source_file` \| `inline_code`, `dependencies_lock_uri?`, `quotas{cpu_millicores, memory_mb, wall_timeout_sec}`, `egress_allowlist[]` | Runs on `wasp-sandbox` (`gvisor` / `docker-dev` / P3 `firecracker`); `locked: true` blocks Co-Builder edits (`REQ-008`, `REQ-023`) |
| `code.typescript`                   | P1           | `runtime: "deno-sandbox"`, `locked: bool`, `code_sha256`, `source_file` \| `inline_code`, `dependencies_lock_uri?`, `quotas`, `egress_allowlist[]`                                                    | Permission-scoped Deno inside `SandboxRuntime` (`ADR-012`)                                                                                   |
| `code.sql`                          | P1           | Same contract as `sql.query` with `locked` + `code_sha256`                                                                                                                                                      | Parameterized `sqlglot` AST proxy                                                                                                              |
| `llm.completion`                    | P1           | `routing_policy`, `system_prompt`, `user_prompt_expr`, `output_schema` (mandatory for structured mode), `max_output_tokens`, `pii_profile?`, `budget_usd_cap?`                                          | Runs on `wasp-models`; LiteLLM + PII Guard + Budget Gate + Draft 2020-12 post-validation (`REQ-013`, `REQ-014`)                            |
| `agent.supervisor`                  | P2           | `routing_policy`, `blackboard_schema`, `allowed_tool_node_ids[]`, `max_iterations` (`1..25`), `max_tool_calls` (`1..50`), `max_step_cost_usd`, `timeout_sec`                                        | Workflow-native loop inside `WaspRunWorkflow`; mutating tools intercepted for HITL/Saga (`ADR-018`, `REQ-015`)                             |
| `agent.parallel_specialists`        | P2           | `specialists[]`, `reducer` (`schema_merge` \| `majority_vote` \| `adjudicator_llm`), `output_schema`                                                                                                      | Parallel read-only `model-router` activities + deterministic reducer (`REQ-015`)                                                             |
| `rag.ingest`                        | P2           | `source_uri_expr` (`$wasp_ref`), `collection`, `parser_tier` (`lean` \| `docling`), `chunking`, `acl_groups_expr`, `classification_tier`                                                            | Runs on `wasp-rag`; indexes mandatory `tenant_id` + `allowed_groups` (`REQ-017`)                                                         |
| `rag.retrieve`                      | P2           | `collection`, `query_expr`, `top_k` (`1..50`), `hybrid_alpha`, `require_caller_acl: true`                                                                                                                 | Rejects missing `SecurityContext`; index-level pre-filter ONLY (`ADR-005`, `ADR-017`)                                                      |
| `task.oci`                          | P3           | `image_digest` (`repo@sha256:...`), `queue_tag`, `command[]`, `resources{cpu, memory, gpu?}`, `input_manifest_expr`, `output_schema`                                                                    | Runs on `wasp-tasks:<tag>` via ephemeral K8s Job or external `wasp-worker` (`REQ-024`)                                                     |

### 7.3 Canonicalization & Deterministic `ir_hash`

`libs/wasp-ir/src/wasp_ir/canonical.py` computes `ir_hash`:

1. Strip `metadata.ir_hash` and any external `ui_layout`.
2. Sort `nodes` by `id`, `edges` by `(source, port, target, id)`, `environment_bindings.secrets` by `ref`, and all object keys recursively (RFC 8785 JCS canonical JSON, UTF-8, no trailing whitespace).
3. Return `f"sha256:{hashlib.sha256(canonical_bytes).hexdigest()}"`.
4. YAML serialization (`dump_canonical_yaml`) writes keys in stable canonical order so Git PR diffs (`REQ-029`) have zero formatting noise.

### 7.4 Topological & Semantic Validator (`libs/wasp-ir/src/wasp_ir/validator.py`)

Validation runs synchronously on every draft save, patch proposal, publish, and CI check:

1. **Schema validation**: Pydantic v2 + `jsonschema` Draft 2020-12 with strict `FormatChecker` (`date-time`, `email`, `uuid`, `uri`).
2. **Graph & Cycle Check**: Build directed adjacency graph; compute strongly connected components (Tarjan). Reject any cycle whose back-edge does not return exclusively to a `control.loop.while` or `agent.supervisor` header carrying explicit `max_iterations` (`1 <= max_iterations <= ceiling`).
3. **Port Type Unification**: Validate every edge's upstream `output_schema` against downstream `input_schema` bindings (including `${…}` paths), emitting line/node-scoped diagnostics (`REQ-001`, `REQ-005`).
4. **Code-Node Integrity**: For every `code.*` node with `locked: true`, recompute `sha256(source_bytes + lockfile_uri)` and fail with `CODE_LOCK_VIOLATION` on mismatch.
5. **Secret Inventory**: Collect all `secret://` refs across nodes/compensations; flag unresolved tenant bindings as warnings in draft mode and `PUBLISH_BLOCKED` on `PublishVersion` (`REQ-010`).

### 7.5 Server-Side Expression Engine (`libs/wasp-ir/src/wasp_ir/expressions.py`)

- **Template syntax**: `${inputs.dispute_id}`, `${nodes.hold_credit.output.hold_id}`, `${run.id}`, `${item.region}`, `${blackboard.summary}`. Missing optional fields resolve to `None` (or explicit `?? default`); missing required fields fail pre-flight validation (`REQ-005`).
- **Condition & compute syntax**: Compiled **CEL** via `cel-python` (e.g., `inputs.amount_cents >= 500000 || nodes.custom_risk_score.output.risk_score > 0.7`).
- **Safety**: Pure evaluation with AST depth limit (32), execution timeout (50 ms), and zero filesystem/network/import access. `POST /api/v1/expressions:preview` guarantees `<100 ms` p95 response.

### 7.6 RFC 6902 IR Patch Guard & 4-Way Safety Diff (`libs/wasp-ir/src/wasp_ir/patch_guard.py`)

1. **Base Hash Check**: Reject if `base_ir_hash != current_ir_hash` (`409 IR_CONFLICT` with structured 3-way diff).
2. **Code-Node Lock Guard**: Inspect every RFC 6902 op (`add`, `remove`, `replace`, `move`, `copy`). Reject with `CODE_NODE_LOCKED` if any op targets `source_file`, `inline_code`, `dependencies_lock_uri`, `code_sha256`, or `locked` on a node where `locked == true` (unless actor passed an RBAC-verified explicit unlock action).
3. **Scoped Patch Isolation**: When `scope_node_ids` is non-empty (Co-Builder scoped edit, `REQ-009`), compute modified node IDs and reject with `PATCH_SCOPE_VIOLATION` if any node outside `scope_node_ids` is added, deleted, or modified (permitting edge re-wiring strictly on ports directly connected to `scope_node_ids`).
4. **4-Way Diff Output**:
   - `topology_diff`: `{added_nodes[], modified_nodes[], removed_nodes[], added_edges[], removed_edges[]}`
   - `yaml_diff`: unified diff of canonical YAML
   - `permission_delta`: newly added `secret://` refs, OAuth scopes, egress domains, and mutating connectors
   - `cost_delta`: static min/max per-run USD estimate (rate card × node `max_output_tokens` + sandbox quota seconds)

### 7.7 IR Codegen Pipeline (`just gen-ir`)

`tools/codegen/gen_ir.py` exports `WorkflowIR.model_json_schema(mode="serialization")` → `schemas/wasp.ir.v1.json`, then invokes `json-schema-to-typescript` + `json-schema-to-zod` into `packages/ir-types/src/{types.ts,zod.ts}` and runs `pnpm --filter @wasp/ir-types build`. CI verifies `git diff --exit-code schemas/ packages/ir-types/`.

---

## 8. Durable Execution on Temporal — Implementation Spec

### 8.1 Temporal Topology, Task Queues & Fair Queuing

- **Persistence**: Temporal Server connects to PostgreSQL 18 databases `temporal` and `temporal_visibility` (Phase 3 high-scale option: 4,096 history shards / Cassandra profile in `P3-SCL-002`).
- **Namespaces**: One Temporal namespace per logical environment (`wasp-dev`, `wasp-staging`, `wasp-prod`).
- **Workflow ID convention**: `f"{tenant_id}:{run_id}"` with `WorkflowIDReusePolicy.REJECT_DUPLICATE`.
- **Capability Task Queues**:
  - `wasp-orchestrator` → `orchestrator-worker` (workflow tasks only; zero I/O)
  - `wasp-connectors` → `connector-worker` (`connector.*`, `http.request`, `sql.query`)
  - `wasp-sandbox` → `sandbox-service` (`code.python`, `code.typescript`)
  - `wasp-models` → `model-router` (`llm.completion`, embeddings)
  - `wasp-rag` → `retrieval-service` (`rag.ingest`, `rag.retrieve`)
  - `wasp-notify` → `notifier` (HITL & incident alerts)
  - `wasp-tasks:<tag>` → `task-runner` / external `wasp-worker` pools (P3, e.g., `wasp-tasks:gpu-a100-onprem`)
- **Multi-Tenant Fair Queuing (`REQ-022`, `ADR-006`)**:
  - `deploy/compose/temporal/dynamicconfig.yaml`:
    ```yaml
    matching.enableFairness:
      - value: true
    matching.useNewMatcher:
      - value: true
    ```
  - `run-service` starts every run with `Priority(priority_key=tenant_tier_priority, fairness_key=str(tenant_id), fairness_weight=tenant_tier_weight)` (default weights: `free=1.0`, `standard=2.0`, `enterprise=4.0`), inherited automatically by all activities dispatched from `WaspRunWorkflow`.

### 8.2 `WaspRunWorkflow` Deterministic Interpreter & Determinism Rules

`services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/run_workflow.py` executes any pinned `WorkflowIR`:

```python
@dataclass
class RunState:
    ir_version_hash: str
    frontier: list[str]                                  # Node IDs ready to run
    completed_outputs: dict[str, Any]                    # Step ID -> output or $wasp_ref (seeded on replay!)
    compensation_stack: list[RegisteredCompensation]     # LIFO stack
    cumulative_cost_micros: int = 0
    history_events_at_last_check: int = 0
    status: Literal["RUNNING", "SUSPENDED_WAIT", "COMPENSATING", "COMPLETED", "COMPENSATED", "FAILED", "COMPENSATION_FAILED"] = "RUNNING"
```

**Strict Temporal Determinism Rules** (enforced by Python SDK workflow sandbox + CI `Replayer` golden tests):

1. Never call `datetime.now()`, `time.time()`, `uuid.uuid4()`, `random.*`, filesystem, or network inside `workflows/`. Always use `workflow.now()`, `workflow.uuid4()`, `workflow.random()`, and Activities.
2. Expression evaluation (`libs/wasp-ir`) is imported as a sandbox passthrough pure module (`with workflow.unsafe.imports_passed_through():`) with zero I/O or system clock access.
3. Every node execution builds a deterministic idempotency key:
   - Normal step: `sha256(f"{run_id}:{step_id}:{attempt_epoch}")`
   - Compensation step: `sha256(f"{run_id}:{step_id}:comp:{comp_index}")`
4. Every schema change to `WaspRunWorkflow` must be gated with `workflow.patched("<patch-id>")` and verified against recorded JSON histories in `services/orchestrator-worker/tests/replay/fixtures/*.json`.

### 8.3 LIFO Saga Compensation State Machine (`REQ-020`)

1. Immediately after a node declaring `compensation` succeeds, `WaspRunWorkflow` evaluates the frozen `compensation.inputs` expressions against the step's committed output and appends a `RegisteredCompensation(step_id, node_type, version, auth_ref, frozen_inputs, retry_policy)` to `state.compensation_stack` (and emits a `COMP_REGISTERED` projection event).
2. If any downstream node raises a non-retryable terminal error, exhausts its retry policy, trips a hard FinOps/PII policy error, or receives an HITL `reject` action:
   - Transition `state.status = "COMPENSATING"`.
   - Loop while `state.compensation_stack`: pop the top entry (**strict LIFO**: `N-1` down to `1`) and invoke it on its capability task queue with its compensation retry policy (default: 10 attempts, exponential backoff up to 5 min) and compensation idempotency key.
   - Emit `COMP_EXECUTED` after each rollback completes.
3. If all compensations succeed → `state.status = "COMPENSATED"`.
4. If any compensation exhausts retries → halt immediately (do **not** skip to older compensations, preventing corrupted partial state), transition to `state.status = "COMPENSATION_FAILED"`, emit `wasp_saga_compensations_total{status="failed"}`, write to tenant DLQ, trigger PagerDuty/Slack alert via `wasp-notify`, and expose a manual Temporal Update `override_compensation(action="retry"|"mark_resolved")` in the Visual Inspector.

### 8.4 Zero-Compute HITL Suspension (`REQ-016`) & Durable Timers (`REQ-021`)

- **Durable Sleep (`timer.sleep`)**: Calls `await workflow.sleep(delta)`. Temporal persists the timer in PostgreSQL and evicts workflow memory from worker cache; 250,000+ sleeping workflows consume zero worker CPU/RAM.
- **HITL Approval (`hitl.approval`)**:
  1. Workflow emits `HITL_SUSPENDED` projection (creating an approval task row in `runs.hitl_task` and notifying `assignee_groups` via `wasp-notify`).
  2. Workflow awaits `workflow.wait_condition(lambda: task_id in self._hitl_decisions, timeout=timedelta(seconds=node.timeout_sec))`.
  3. Reviewers interact through `run-service.SubmitHitlDecision`, which verifies OPA RBAC/group membership + validates `edits` strictly against `node.editable_fields` JSON Schema + writes an audit outbox event, then calls Temporal **`execute_update("hitl_decision", decision)`**.
  4. The `@workflow.update` validator rejects duplicate or stale decisions synchronously before mutating workflow state.
  5. On timeout: execute `node.escalation` (`reassign` → emit new notification + extend timer; `auto_reject` → route to `rejected` edge; `compensate` → trigger LIFO Saga rollback).

### 8.5 Workflow-Native Bounded Multi-Agent Execution (`ADR-018`, `REQ-015`)

- **`agent.supervisor`**:
  1. Validates initial `blackboard` against `node.blackboard_schema`.
  2. Loops `for iteration in range(1, node.max_iterations + 1)` inside `WaspRunWorkflow`:
     - Checks `cumulative_agent_cost_usd < node.max_step_cost_usd` and `tool_calls < node.max_tool_calls` and elapsed workflow time `< node.timeout_sec`; violation immediately emits partial blackboard to the `bound_exceeded` edge.
     - Calls `model-router` Activity (`llm.completion` with strict structured decision schema: `{action: "call_tool" | "finish", tool_node_id?, tool_args?, blackboard_patch?, final_output?}`).
     - Applies and validates `blackboard_patch` against `node.blackboard_schema`.
     - If `action == "call_tool"`: asserts `tool_node_id in node.allowed_tool_node_ids`. If tool metadata declares `mutating: true` or `destructive: true` (including MCP tool annotations), **automatically intercepts** execution to either await an inline `hitl.approval` Update or require a declared `compensation` block before dispatching the tool Activity!
     - Records each turn & tool call as indexed projection steps (`<node_id>.turn[i]`) for full Visual Inspector visibility.
- **`agent.parallel_specialists`**: Dispatches all read-only specialist `model-router` Activities concurrently via `asyncio.gather(...)`, then applies the configured deterministic reducer (`schema_merge`, `majority_vote`, or `adjudicator_llm`) validated against `node.output_schema`.

### 8.6 Encryption + Claim-Check `PayloadCodec` & `continue_as_new` (`REQ-025`)

`libs/wasp-temporal/src/wasp_temporal/codec.py` implements a custom `PayloadCodec` chained on every Temporal client and worker:

1. **Encode**:
   - If serialized payload size `> 256 KiB` (`262_144` bytes): stream bytes to `ObjectStorage.put_object(tenant_id, f"runs/{run_id}/blobs/{sha256}.bin")`, replacing the payload with a compact JSON `$wasp_ref` descriptor (`{ "$wasp_ref": "artifact://...", "bytes": N, "sha256": "...", "content_type": "..." }`) so Temporal history rows stay `< 64 KiB`.
   - Encrypt the (now small) payload using AES-256-GCM with the tenant's cached DEK wrapped by `secrets-broker` (`encoding = "wasp/aes-gcm+claim-check"`).
2. **Decode**: Decrypt with tenant DEK; if payload is a `$wasp_ref` and the caller requests materialization (or passes pointer directly in pass-by-reference batch mode), stream and verify SHA-256 (`ARTIFACT_INTEGRITY_ERROR` on mismatch).
3. **Automatic `continue_as_new`**: Before advancing each frontier step, `WaspRunWorkflow` checks `workflow.info().is_continue_as_new_suggested()` or `workflow.info().get_current_history_length() >= 10_000`. When triggered, it offloads `completed_outputs` to a `$wasp_ref` checkpoint manifest and calls `workflow.continue_as_new(ContinueAsNewInput(...))` carrying frontier, checkpoint URI, and LIFO `compensation_stack`.

### 8.7 Read-Model Projection & Deterministic Checkpoint Replay (`REQ-028`)

- **Projection**: `orchestrator-worker` emits step lifecycle events (`RUN_STARTED`, `STEP_SCHEDULED`, `STEP_COMPLETED`, `STEP_FAILED`, `COMP_REGISTERED`, `COMP_EXECUTED`, `SLEEP_SET`, `HITL_SUSPENDED`, `HITL_RESUMED`) via a lightweight local/fast projection activity → `EventBus` → `run-service` consumer writing monthly-partitioned `runs.run_step_event` (columns mirror SDD §7.1) and pushing live SSE frames to connected Inspector tabs.
- **Deterministic Checkpoint Replay (`ReplayFromStep`)**:
  1. Operator selects Step `K` on Run `R` (optionally supplying edited input overrides or a compatible patched `ir_version_hash`, or selecting failed shards only in Phase 3 `P3-DAG-003`).
  2. `run-service` reads committed `STEP_COMPLETED` outputs from `runs.run_step_event` for all steps strictly preceding `K` (`1..K-1`), validates schema compatibility against target IR (prompting explicit input migration on breaking change per `REQ-028`), and starts a new Temporal execution `R_child` (`parent_run_id = R`) with `RunState.completed_outputs` pre-populated with steps `1..K-1` and `frontier = [K]`.
  3. `WaspRunWorkflow` skips Steps `1..K-1` (zero duplicate external API calls!) and resumes live execution at Step `K`.

---

## 9. Service Data Ownership & Core Schemas

All WASP tables live in database `wasp` on PostgreSQL 18 + `pgvector 0.8+`, partitioned by one schema and one `NOBYPASSRLS` DB role per service. **Zero cross-schema foreign keys or joins are permitted.** Every tenant-owned table enforces `FORCE ROW LEVEL SECURITY` using `wasp.tenant_id` (§6.3), and every stateful schema includes `outbox` and `inbox` tables (§6.7).

### 9.1 Schema-to-Service Ownership & Core Tables

| Schema                 | Owning Service             | DB Role            | Core Tables & Key Columns                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Partitioning / Special Indexes                                                                                                                         |
| ---------------------- | -------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `iam`                | `iam`                    | `iam_svc`        | `tenant(id, keycloak_org_id, slug, tier, settings_json, status)` · `role_binding(id, tenant_id, principal_type, principal_id, role, scope_json)` · `idp_config(id, tenant_id, protocol, issuer, enforce_sso_only)` · `scim_token(id, tenant_id, token_hash, expires_at)` · `audit_log(id, tenant_id, seq_no, actor_id, action, resource_type, resource_id, metadata_json, prev_hash, entry_hash, recorded_at)` · `audit_anchor(id, tenant_id, from_seq, to_seq, root_hash, worm_uri, anchored_at)`                                                                                                                                                                                                                                                                                  | `audit_log` monthly range-partitioned on `recorded_at`; unique `(tenant_id, seq_no)`                                                             |
| `workflow`           | `workflow-service`       | `workflow_svc`   | `workflow(id, tenant_id, slug, name, description, archived_at)` · `workflow_draft(workflow_id, tenant_id, ir_yaml, ui_layout_json, ir_hash, updated_by, updated_at)` · `workflow_version(id, tenant_id, workflow_id, semver, ir_yaml, ir_hash, signature, attestation_json, published_by, published_at)` · `environment(id, tenant_id, name, secret_map_json, connector_map_json)` · `release_pointer(tenant_id, workflow_id, environment_id, version_id, previous_version_id, updated_at)` · `lineage_edge(id, tenant_id, run_id, input_uri, output_uri, ir_hash, recorded_at)` (P3)                                                                                                                                                                                               | Unique `(tenant_id, slug)`; index on `(tenant_id, ir_hash)`                                                                                        |
| `cobuilder`          | `co-builder`             | `cobuilder_svc`  | `session(id, tenant_id, workflow_id, created_by, created_at)` · `proposal(id, tenant_id, session_id, prompt, scope_node_ids, base_ir_hash, json_patch, diff_json, cost_estimate_json, dry_run_trace_json, status, created_at)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Index `(tenant_id, workflow_id, created_at DESC)`                                                                                                    |
| `connectors`         | `connector-registry`     | `connectors_svc` | `connector(id, tenant_id_nullable, slug, version, source_kind, manifest_yaml, deprecated_at, created_at)` · `connection(id, tenant_id, connector_slug, name, auth_type, secret_ref, status, metadata_json)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Unique `(COALESCE(tenant_id, nil_uuid), slug, version)`                                                                                              |
| `gitops` *(P2)*    | `gitops-sync`            | `gitops_svc`     | `repo_binding(id, tenant_id, provider, repo_url, default_branch, auth_secret_ref, webhook_secret_ref)` · `sync_event(id, tenant_id, binding_id, direction, commit_sha, pr_url, status, error_json, created_at)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Unique `(tenant_id, repo_url)`                                                                                                                       |
| `metering`           | `metering`               | `metering_svc`   | `usage_event(id, tenant_id, metric_type, quantity, cost_micros, workflow_id, run_id, labels_json, recorded_at)` · `budget_policy(id, tenant_id, scope_type, scope_id, window, limit_micros, hard_block)` · `license_state(id, edition, licensee, features_json, limits_json, expires_at, verified_at, raw_signed_blob)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | `usage_event` monthly range-partitioned on `recorded_at`; BRIN on `recorded_at`                                                                  |
| `ingress`            | `event-ingress`          | `ingress_svc`    | `webhook_endpoint(id, tenant_id, workflow_id, trigger_slug, signature_scheme, secret_ref, enabled)` · `schedule_binding(id, tenant_id, workflow_id, temporal_schedule_id, cron_expr, partition_scheme, enabled)` · `webhook_dedupe(tenant_id, trigger_id, idempotency_key, received_at)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | `webhook_dedupe` TTL-pruned (7 days); unique `(tenant_id, trigger_slug)`                                                                           |
| `runs`               | `run-service`            | `runs_svc`       | `run(id, tenant_id, workflow_id, version_id, ir_version_hash, parent_run_id, temporal_workflow_id, temporal_run_id, environment, status, trigger_kind, partition_key, total_cost_micros, traceparent, started_at, ended_at)` · `run_step_event(tenant_id, run_id, seq_no, step_id, event_type, idempotency_key, ir_version_hash, payload_inline, payload_uri, payload_sha256, cost_micros, error_code, recorded_at)` · `hitl_task(id, tenant_id, run_id, step_id, assignee_groups, editable_fields_schema, evidence_json, status, decision_json, decided_by, expires_at)` · `dlq_item(id, tenant_id, run_id, step_id, error_code, error_stack, input_ref, status, created_at)` (P2) · `partition_state(tenant_id, workflow_id, partition_key, latest_run_id, status, updated_at)` (P3) | `run_step_event` monthly range-partitioned on `recorded_at`; PK `(tenant_id, run_id, seq_no, recorded_at)`; GIN on `hitl_task.assignee_groups` |
| `secrets`            | `secrets-broker`         | `secrets_svc`    | `secret_metadata(id, tenant_id, namespace, key_name, vault_path, version, created_by, rotated_at)` · `tenant_dek(tenant_id, key_version, wrapped_dek_bytes, kms_key_id, active, created_at)` · `oauth_token_ref(id, tenant_id, connection_id, vault_path, scopes, access_expires_at, status)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Unique `(tenant_id, namespace, key_name)`; zero plaintext values ever persisted here                                                                 |
| `sandbox`            | `sandbox-service`        | `sandbox_svc`    | `dep_layer_cache(lock_sha256, runtime_version, artifact_uri, size_bytes, last_used_at)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Global immutable cache keyed by `sha256(runtime + lockfile)` (no tenant data)                                                                        |
| `models`             | `model-router`           | `models_svc`     | `routing_policy(id, tenant_id, name, chain_json, pii_profile, budget_usd_cap)` · `rate_card(provider, model, effective_from, input_micros_per_1k, output_micros_per_1k)` · `pii_token_vault(run_id, tenant_id, token_placeholder, ciphertext_bytes, expires_at)` (P2)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | `pii_token_vault` TTL-purged post-run                                                                                                                |
| `retrieval` *(P2)* | `retrieval-service`      | `retrieval_svc`  | `collection(id, tenant_id, name, backend, embedding_model, acl_strict_verified)` · `document(id, tenant_id, collection_id, external_id, source_uri, content_sha256, allowed_groups, classification_tier, status)` · `chunk_pgvector(id, tenant_id, collection_id, document_id, chunk_index, content, tsv, embedding vector(1536), allowed_groups text[])`                                                                                                                                                                                                                                                                                                                                                                                                                                    | `chunk_pgvector`: RLS on `tenant_id`, HNSW cosine index on `embedding`, GIN on `allowed_groups`, GIN on `tsv`                                |
| `notifier`           | `notifier`               | `notifier_svc`   | `channel(id, tenant_id, kind, name, secret_ref, config_json)` · `delivery_log(id, tenant_id, channel_id, event_type, status, attempts, last_error, created_at)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Index `(tenant_id, created_at DESC)`                                                                                                                 |
| `tasks` *(P3)*     | `task-runner`            | `tasks_svc`      | `worker_pool(id, tenant_id, queue_tag, spiffe_id, labels_json, last_heartbeat_at, status)` · `oci_job(id, tenant_id, run_id, step_id, image_digest, k8s_job_name, exit_code, stderr_tail, output_ref, status)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Index `(tenant_id, queue_tag)`                                                                                                                       |
| `web`                | `apps/web` (Better Auth) | `web_svc`        | Better Auth tables (`user`, `session`, `account`, `verification`) with encrypted OIDC access/refresh tokens                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Isolated from backend schemas; no backend service reads `web`                                                                                        |

### 9.2 Core Partitioned Journal Projection DDL (`runs.run_step_event`)

Matches SDD §7.1 column contract while remaining strictly `<64 KiB` per row via `payload_inline` check constraint:

```sql
CREATE TABLE runs.run_step_event (
  tenant_id       UUID        NOT NULL,
  run_id          UUID        NOT NULL,
  seq_no          BIGINT      NOT NULL,
  step_id         TEXT        NOT NULL,
  event_type      TEXT        NOT NULL CHECK (event_type IN (
                    'RUN_STARTED','STEP_SCHEDULED','STEP_COMPLETED','STEP_FAILED',
                    'COMP_REGISTERED','COMP_EXECUTED','SLEEP_SET','HITL_SUSPENDED','HITL_RESUMED'
                  )),
  idempotency_key TEXT        NOT NULL,
  ir_version_hash TEXT        NOT NULL,
  payload_inline  JSONB       CHECK (payload_inline IS NULL OR octet_length(payload_inline::text) <= 262144),
  payload_uri     TEXT,
  payload_sha256  TEXT,
  cost_micros     BIGINT      NOT NULL DEFAULT 0,
  error_code      TEXT,
  recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (tenant_id, run_id, seq_no, recorded_at)
) PARTITION BY RANGE (recorded_at);

ALTER TABLE runs.run_step_event ENABLE ROW LEVEL SECURITY;
ALTER TABLE runs.run_step_event FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON runs.run_step_event
  USING (tenant_id = NULLIF(current_setting('wasp.tenant_id', true), '')::uuid)
  WITH CHECK (tenant_id = NULLIF(current_setting('wasp.tenant_id', true), '')::uuid);
```

---

## 10. API Surfaces (REST, gRPC, CloudEvents, Connectors)

### 10.1 Public REST & SSE API (`api-gateway`, Base `/api/v1`)

Browser clients invoke these strictly via Next.js Server Components/Actions or `/api/bff/[...path]`.

| Method & Path                                                                                            | Phase             | Purpose & Key Headers / Behavior                                                                                                                                                                  | Backing gRPC Service                        |
| -------------------------------------------------------------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `GET /api/v1/me`                                                                                       | P1                | Active principal, tenants/orgs, roles, edition entitlements                                                                                                                                       | `iam` + `metering`                      |
| `GET/POST /api/v1/workflows`                                                                           | P1                | List / create workflow (`Idempotency-Key`)                                                                                                                                                      | `workflow-service`                        |
| `GET/PATCH /api/v1/workflows/{id}/draft`                                                               | P1                | Read draft (`ETag: ir_hash`) / apply RFC 6902 patch (`If-Match`, `409 IR_CONFLICT`)                                                                                                         | `workflow-service`                        |
| `POST /api/v1/workflows/{id}/draft:validate`                                                           | P1                | Full topological, port-schema, lock, and secret validation                                                                                                                                        | `workflow-service`                        |
| `POST /api/v1/workflows/{id}/versions`                                                                 | P1                | Publish immutable version (`PUBLISH_BLOCKED` on unbound required secrets)                                                                                                                       | `workflow-service`                        |
| `GET /api/v1/workflows/{id}/versions`                                                                  | P1                | List immutable versions & structural diff between two hashes                                                                                                                                      | `workflow-service`                        |
| `POST /api/v1/expressions:preview`                                                                     | P1                | Evaluate `${…}` / CEL against sample payload (`<100 ms`)                                                                                                                                     | `workflow-service`                        |
| `POST /api/v1/cobuilder/sessions`                                                                      | P1                | Start Co-Builder authoring session                                                                                                                                                                | `co-builder`                              |
| `POST /api/v1/cobuilder/sessions/{sid}/proposals`                                                      | P1                | Generate full or scoped (`scopeNodeIds`) IR patch + dry-run + 4-way diff                                                                                                                        | `co-builder`                              |
| `POST /api/v1/cobuilder/proposals/{pid}:accept`                                                        | P1                | Commit proposal patch to draft (`If-Match: base_ir_hash`)                                                                                                                                       | `co-builder` → `workflow-service`      |
| `POST /api/v1/workflows/{id}/runs`                                                                     | P1                | Start workflow run (`Idempotency-Key`, inputs validated vs `inputs_schema`)                                                                                                                   | `run-service`                             |
| `GET /api/v1/runs`, `GET /api/v1/runs/{runId}`                                                       | P1                | List/get run detail, step timeline, saga stack, cost breakdown (payload masking applied per role)                                                                                                 | `run-service`                             |
| `GET /api/v1/runs/{runId}/events`                                                                      | P1                | **SSE (`text/event-stream`)** live step/status updates (`Last-Event-ID` resume)                                                                                                         | `run-service`                             |
| `POST /api/v1/runs/{runId}:cancel`                                                                     | P1                | Cancel active run (triggers graceful cleanup)                                                                                                                                                     | `run-service`                             |
| `POST /api/v1/runs/{runId}:replay`                                                                     | P1/P3             | Deterministic checkpoint replay from step `K` (or failed shards in P3)                                                                                                                          | `run-service`                             |
| `GET /api/v1/approvals`, `POST /api/v1/approvals/{taskId}:decide`                                    | P1                | List assigned HITL tasks / submit approve, reject, or `editable_fields` edits                                                                                                                   | `run-service`                             |
| `GET /api/v1/connectors`, `POST /api/v1/connectors:import`                                           | P1                | Browse curated 30+ catalog / import OpenAPI 3.1.1, Webhook, or MCP (`2026-07-28`)                                                                                                               | `connector-registry`                      |
| `GET/POST /api/v1/connections`, `POST /api/v1/connections/{id}/oauth:start`                          | P1                | Manage tenant secret refs & OAuth 2.1 PKCE flows                                                                                                                                                  | `connector-registry` + `secrets-broker` |
| `POST /api/v1/uploads:presign`                                                                         | P1                | Presigned ObjectStorage upload URL for Auto-UI file inputs & OpenAPI specs                                                                                                                        | `workflow-service` / `ObjectStorage`    |
| `GET /api/v1/usage/summary`, `GET/PUT /api/v1/admin/budgets`                                         | P1/P2             | Metering reports (BNT, compute, seats, tokens) & FinOps budget circuit breakers                                                                                                                   | `metering`                                |
| `GET/PUT /api/v1/admin/license`                                                                        | P1                | Inspect active entitlements / upload offline Ed25519 license                                                                                                                                      | `metering`                                |
| `GET/POST /api/v1/environments`, `POST /api/v1/releases:promote`, `POST /api/v1/releases:rollback` | P2                | Dev → Staging → Prod promotion & <5 s pointer rollback                                                                                                                                          | `workflow-service`                        |
| `POST /api/v1/gitops/bindings`, `POST /api/v1/workflows/{id}:create-pr`                              | P2                | GitHub/GitLab/Bitbucket sync & PR creation                                                                                                                                                        | `gitops-sync`                             |
| `GET /api/v1/dlq`, `POST /api/v1/dlq:replay-batch`                                                   | P2                | Filter tenant DLQ items & execute rate-limited batch replay                                                                                                                                       | `run-service`                             |
| `GET/POST /api/v1/knowledge/collections`, `POST /api/v1/knowledge/ingest`                            | P2                | Manage ACL-enforced RAG collections & ingest documents                                                                                                                                            | `retrieval-service`                       |
| `GET/POST /api/v1/forms/{formSlug}`                                                                    | P2                | Fetch Auto-UI schema / submit intake form run                                                                                                                                                     | `workflow-service` + `run-service`      |
| `GET/POST/PUT/PATCH/DELETE /api/v1/scim/v2/{Users,Groups}`                                             | P2                | SCIM 2.0 server with RFC 9865 cursor pagination                                                                                                                                                   | `iam`                                     |
| `GET /api/v1/admin/audit`, `POST /api/v1/admin/audit:verify`                                         | P1/P2             | Query/export hash-chained audit logs & verify chain integrity                                                                                                                                     | `iam`                                     |
| `GET/POST /api/v1/workflows/{id}/partitions`, `POST /api/v1/workflows/{id}/backfills`                | P3                | Partition status heatmap & rate-limited range backfills                                                                                                                                           | `run-service`                             |
| `GET /api/v1/lineage`                                                                                  | P3                | OpenLineage upstream/downstream dataset graph                                                                                                                                                     | `workflow-service`                        |
| `GET /api/v1/workers/pools`                                                                            | P3                | External GPU/on-prem `wasp-worker` pool fleet health                                                                                                                                            | `task-runner`                             |
| `GET /api/v1/dev/personas`, `POST /api/v1/dev/session`, `POST /api/v1/dev/seed`                    | P1 *(dev-only)* | List predefined dev personas, mint dev-only JWT (requires `X-Wasp-Dev-Secret`), reset isolated mock tenants; **unmounted & 404 unless `WASP_ENV=dev` + `WASP_ENABLE_DEV_LOGIN=true`** | `api-gateway` + `tools/dev-seed`        |

### 10.2 Internal gRPC Service Contracts (`proto/wasp/*/v1/*.proto`)

| Proto File                                | Service Name                 | Core RPCs                                                                                                                                                                                                                    |
| ----------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `iam/v1/iam.proto`                      | `IamService`               | `ResolvePrincipal`, `Authorize` (OPA), `IssueServiceToken`, `ListAuditLogs`, `VerifyAuditChain`, `ConfigureIdp`, `TriggerTenantErasure`                                                                        |
| `workflow/v1/workflow.proto`            | `WorkflowService`          | `CreateWorkflow`, `GetDraft`, `ApplyDraftPatch`, `ValidateIr`, `ValidatePatch`, `DiffIr`, `PreviewExpression`, `PublishVersion`, `GetVersion`, `PromoteRelease`, `RollbackRelease`, `ListLineage`    |
| `cobuilder/v1/cobuilder.proto`          | `CoBuilderService`         | `CreateSession`, `CreateProposal`, `GetProposal`, `AcceptProposal`, `RejectProposal`                                                                                                                               |
| `connectors/v1/registry.proto`          | `ConnectorRegistryService` | `ListConnectors`, `GetConnectorManifest`, `ImportOpenApi`, `ImportWebhook`, `ImportMcpServer`, `CreateConnection`, `ListConnections`                                                                           |
| `runs/v1/runs.proto`                    | `RunService`               | `StartRun`, `DryRunIr`, `GetRun`, `ListRuns`, `StreamRunEvents` (server stream), `CancelRun`, `ListHitlTasks`, `SubmitHitlDecision`, `ReplayFromStep`, `ListDlq`, `ReplayDlqBatch`, `LaunchBackfill` |
| `secrets/v1/secrets.proto`              | `SecretsBrokerService`     | `PutSecret`, `ResolveSecret` (strict allowlist), `DeleteSecret`, `GetTenantDek`, `StartOAuthFlow`, `CompleteOAuthCallback`, `GetValidOAuthToken` (single-flight refresh), `RotateTenantKek`                  |
| `sandbox/v1/sandbox.proto`              | `SandboxService`           | `ExecuteCode` (Python/Deno), `ExecuteSqlProxy`, `WarmDepLayer`, `DryRunCode`                                                                                                                                         |
| `models/v1/models.proto`                | `ModelRouterService`       | `InvokeStructured`, `CreateEmbeddings`, `ListRoutingPolicies`, `UpsertRoutingPolicy`, `TestPiiRedaction`, `RehydrateTokens`                                                                                      |
| `metering/v1/metering.proto`            | `MeteringService`          | `GetUsageSummary`, `GetEntitlements`, `InstallLicense`, `ReserveBudget`, `CommitBudget`, `UpsertBudgetPolicy`                                                                                                    |
| `ingress/v1/ingress.proto`              | `IngressService`           | `RegisterWebhook`, `SyncSchedule`, `DeleteSchedule`                                                                                                                                                                    |
| `retrieval/v1/retrieval.proto` *(P2)* | `RetrievalService`         | `CreateCollection`, `VerifyCollectionIndexes`, `IngestDocument`, `HybridSearch` (mandatory `SecurityContext`), `DeleteDocument`                                                                                  |
| `gitops/v1/gitops.proto` *(P2)*       | `GitOpsService`            | `BindRepository`, `ExportToPr`, `SyncFromCommit`, `VerifyBundleAttestation`                                                                                                                                          |
| `dataplane/v1/tunnel.proto` *(P2)*    | `DataPlaneTunnelService`   | `ConnectTunnel` (bidi stream: Control Plane pushes signed IR bundle metadata; VPC Data Plane sends heartbeats & summary status only)                                                                                       |
| `tasks/v1/tasks.proto` *(P3)*         | `TaskRunnerService`        | `DispatchOciTask`, `PollExternalTasks` (mTLS `wasp-worker`), `ReportTaskResult`, `ListWorkerPools`                                                                                                                 |

### 10.3 CloudEvents 1.0.2 Integration Event Catalog

| Event Type (`dev.wasp.*`)                     | Stream                   | Producer                                     | Consumers                                                         |
| ----------------------------------------------- | ------------------------ | -------------------------------------------- | ----------------------------------------------------------------- |
| `dev.wasp.iam.audit.recorded.v1`              | `wasp.events.audit`    | All 18 services (`wasp_common.audit.emit`) | `iam` (hash-chain writer + WORM anchor)                         |
| `dev.wasp.iam.principal.changed.v1`           | `wasp.events.iam`      | `iam`                                      | `api-gateway` (cache bust)                                      |
| `dev.wasp.workflow.version.published.v1`      | `wasp.events.workflow` | `workflow-service`                         | `gitops-sync`, `metering`, `event-ingress`                  |
| `dev.wasp.runs.step.projected.v1`             | `wasp.events.runs`     | `orchestrator-worker`                      | `run-service` (projection + SSE), `metering` (BNT)            |
| `dev.wasp.runs.run.terminal.v1`               | `wasp.events.runs`     | `orchestrator-worker`                      | `run-service`, `notifier`, `model-router` (PII vault purge) |
| `dev.wasp.runs.hitl.requested.v1`             | `wasp.events.runs`     | `run-service`                              | `notifier`, `iam`                                             |
| `dev.wasp.models.call.completed.v1`           | `wasp.events.models`   | `model-router`                             | `metering` (tokens/USD), `iam` (EU AI Act provenance)         |
| `dev.wasp.sandbox.execution.completed.v1`     | `wasp.events.sandbox`  | `sandbox-service`                          | `metering` (compute-seconds)                                    |
| `dev.wasp.secrets.connection.auth_expired.v1` | `wasp.events.secrets`  | `secrets-broker`                           | `notifier`, `run-service`                                     |

### 10.4 Connector Manifest Spec (`connector-manifest.v1`) & All 30 Curated Connectors

Declarative connector manifests (`connectors/<vendor>/manifest.yaml`) are executed by `libs/wasp-connector-sdk`. OpenAPI 3.1.1, Webhook, and MCP (`2026-07-28`) importers emit this exact schema:

```yaml
apiVersion: wasp.connector/v1
slug: stripe
version: "1.2.0"
display_name: Stripe
category: payments
auth:
  type: bearer_api_key          # oauth2_pkce | bearer_api_key | basic | hmac | sql_dsn | mcp_http
  header: Authorization
  prefix: "Bearer "
base_url: "https://api.stripe.com/v1"
rate_limit: { requests_per_sec: 25, burst: 50 }
error_classification:
  retryable_statuses: [408, 425, 429, 500, 502, 503, 504]
  terminal_statuses: [400, 401, 403, 404, 409, 422]
  honor_retry_after: true
operations:
  create_refund:
    method: POST
    path: "/refunds"
    mutating: true
    idempotent: true
    idempotency_header: "Idempotency-Key"
    input_schema: { type: object, required: [charge], properties: { charge: { type: string }, amount: { type: integer, minimum: 1 } } }
    output_schema: { type: object, required: [id, status], properties: { id: { type: string }, status: { type: string } } }
  list_charges:
    method: GET
    path: "/charges"
    mutating: false
    pagination: { strategy: cursor, cursor_param: starting_after, next_cursor_path: "$.data[-1].id", has_more_path: "$.has_more", max_pages: 50 }
```

**Complete 30-Connector Catalog (`REQ-002`, shipped in `P1-CON-004` & `P1-CON-005`)**:

| Category                              | Count        | Connector Slugs                                                                            | Execution Mode                                                            |
| ------------------------------------- | ------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| **Relational & Analytical DBs** | 5            | `postgres`, `mysql`, `snowflake`, `bigquery`, `clickhouse`                       | Parameterized `sqlglot` proxy / Python handler                          |
| **CRM & Revenue Operations**    | 4            | `salesforce`, `hubspot`, `pipedrive`, `clearbit`                                   | Declarative HTTP + OAuth 2.1 / API Key                                    |
| **ERP, Finance & Payments**     | 5            | `stripe`, `netsuite`, `quickbooks`, `adyen`, `chargebee`                         | Declarative HTTP + Idempotency + OAuth 2.1 / TBA                          |
| **Messaging, Email & Ops**      | 6            | `slack`, `microsoft-teams`, `smtp`, `sendgrid`, `pagerduty`, `twilio`          | Declarative HTTP (`smtp` uses `aiosmtplib` handler)                   |
| **Engineering, Project & ITSM** | 4            | `jira`, `github`, `gitlab`, `servicenow`                                           | Declarative HTTP + OAuth 2.1 PKCE                                         |
| **Storage, Docs & Knowledge**   | 6            | `aws-s3`, `google-sheets`, `google-drive`, `gmail`, `sharepoint`, `confluence` | Declarative HTTP + `$wasp_ref` streaming (`aws-s3` uses `aioboto3`) |
| **Total**                       | **30** | Covers 100% of SDD Journeys 1–4 and `REQ-002`                                           | Every connector ships recorded-fixture contract tests                     |

---

## 11. Frontend (`apps/web`, Next.js 16) Architecture

### 11.1 Mandatory Next.js 16 Rules & Pitfalls

1. **Strictly NO `src/` directory**: `apps/web/app/`, `apps/web/components/`, `apps/web/lib/`, `apps/web/stores/`, `apps/web/hooks/`, and `apps/web/proxy.ts` sit directly under `apps/web/`. `tsconfig.json` maps `"@/*": ["./*"]`.
2. **Consult Bundled Docs First**: Per `apps/web/AGENTS.md`, read the matching file under `apps/web/node_modules/next/dist/docs/` before editing Next.js routing, caching, auth, or config code. Keep the auto-generated `nextjs-agent-*` blocks in `apps/web/AGENTS.md` intact.
3. **`proxy.ts` Replaces `middleware.ts`**: Export `export function proxy(request: NextRequest)` at `apps/web/proxy.ts`. Perform **optimistic cookie presence redirects only**—never call databases, `auth.api.getSession`, or `api-gateway` inside `proxy.ts`, and never use `'use cache'` or `'use server'` there.
4. **Cache Components (`cacheComponents: true`)**: Because `apps/web/next.config.ts` enables `cacheComponents: true` and `partialPrefetching: true`:
   - Any Server Component reading `cookies()` or `headers()` (authenticated pages) MUST sit inside a `<Suspense>` boundary.
   - Cacheable non-sensitive catalog reads (connector catalog metadata) use `'use cache'`, `cacheLife('minutes')`, and `cacheTag('connectors')`.
5. **Standalone Docker Build Safety**: Configure `output: "standalone"` and `outputFileTracingRoot: path.join(__dirname, "../../")` in `apps/web/next.config.ts`. Exclude `.env*` in `.dockerignore` AND run `rm -f .next/standalone/.env*` in the Dockerfile so runtime secrets are never baked into `.next/standalone/server.js`.

### 11.2 Better Auth + Keycloak OIDC Configuration (`apps/web/lib/auth.ts`)

```ts
// apps/web/lib/auth.ts
import "server-only";
import { betterAuth } from "better-auth";
import { genericOAuth, keycloak } from "better-auth/plugins";
import { Pool } from "pg";
import { serverEnv } from "./env";

export const auth = betterAuth({
  database: new Pool({
    connectionString: serverEnv.WEB_DATABASE_URL, // role: web_svc, search_path=web
  }),
  advanced: {
    encryptTokens: true,
    useSecureCookies: serverEnv.NODE_ENV === "production",
  },
  plugins: [
    genericOAuth({
      config: [
        keycloak({
          providerId: "keycloak",
          clientId: serverEnv.KEYCLOAK_CLIENT_ID,
          clientSecret: serverEnv.KEYCLOAK_CLIENT_SECRET,
          discoveryUrl: `${serverEnv.KEYCLOAK_ISSUER}/.well-known/openid-configuration`,
          // offline_access enables refresh tokens; organization injects tenant UUIDs
          scopes: ["openid", "profile", "email", "offline_access", "organization"],
        }),
      ],
    }),
  ],
});
```

### 11.3 BFF Server Gateway Client, Allowlist Proxy & SSE Streaming

- **`apps/web/lib/server/gateway.ts`** (`import "server-only"`): Calls `auth.api.getAccessToken({ body: { providerId: "keycloak" }, headers: await headers() })` (which auto-refreshes expired tokens via the stored Keycloak refresh token), attaches `Authorization: Bearer <accessToken>` + active `X-Wasp-Tenant` cookie value, and invokes `openapi-fetch` (`@wasp/api-client`) targeting `serverEnv.API_GATEWAY_INTERNAL_URL`.
- **`apps/web/app/api/bff/[...path]/route.ts`**: Verifies session + CSRF `Origin` header, validates `method + path` against an explicit **allowlist** (`lib/server/bff-allowlist.ts`, rejecting unknown paths or `..` traversal with `404`), forwards `If-Match` / `Idempotency-Key`, and relays RFC 9457 `problem+json` errors intact.
- **`apps/web/app/api/runs/[runId]/events/route.ts`**: Authenticates session, opens a streaming `fetch` with `Accept: text/event-stream` and `Last-Event-ID` to `api-gateway`, pipes the `ReadableStream` back with `Content-Type: text/event-stream; charset=utf-8`, `Cache-Control: no-cache, no-transform`, `X-Accel-Buffering: no`, and aborts upstream immediately when `request.signal` aborts.

### 11.4 60 FPS Visual Workflow Canvas & Inspector Architecture

- **State split**:
  - `stores/canvasStore.ts` (Zustand): ephemeral React Flow nodes/edges, viewport, drag state, undo/redo history, dirty flag, active `ir_hash`.
  - TanStack Query: server-fetched drafts, versions, connectors, runs, approvals, DLQ items.
- **Bidirectional IR ↔ React Flow (`lib/ir/adapter.ts`)**: Converts `WorkflowIR` (`@wasp/ir-types`) + `ui_layout` into typed React Flow nodes/edges; edits compute minimal RFC 6902 JSON Patches (`applyDraftPatch`) debounced at 400 ms with `If-Match: ir_hash`. Moving a node updates `ui_layout` only—never mutating `ir_hash`.
- **Port Type Checking (`REQ-001`)**: `isValidConnection` checks source `output_schema` vs target `input_schema` synchronously using `@wasp/ir-types` compatibility helpers and renders inline mismatch tooltips on rejected drops.
- **Auto-Layout & Accessibility**: `elkjs` layered DAG layout shortcut (`Ctrl+Shift+L`); full keyboard navigation (Tab/Arrow node focus, Shift+Arrow nudge, `Delete`, `Cmd+K` node insert & edge connect).
- **Schema-Driven Auto-UI (`components/autoui/ShadcnRjsfForm.tsx`)**: Wraps `@rjsf/core` + `@rjsf/validator-ajv8` with custom `shadcn/ui` widgets (Input, Select, Switch, DateTime, `PresignedFileWidget` uploading directly to `ObjectStorage` and returning `$wasp_ref`, and `FallbackJsonWidget` using Monaco for unsupported custom JSON Schema keywords per `REQ-006`).

### 11.5 Design System & `impeccable` `Operate` Mode (`ADR-019`)

- Dual theme: **dark-default** high-density operator Studio (`#0B0E14` canvas surface, subtle dot grid, crisp tabular monospace numerics for latencies/costs/hashes) + first-class **light mode** via semantic Tailwind 4 CSS variables in `app/globals.css`.
- `P1-WEB-001` captures `apps/web/PRODUCT.md` and `apps/web/DESIGN.md` using `.agent/skills/impeccable/SKILL.md` in **`Operate` mode** (prioritizing scanability, restraint, keyboard efficiency, and zero marketing bloat).
- Every major UI milestone runs `impeccable` `audit` (WCAG 2.2 AA, responsive, perf), `harden` (error/empty/loading states), and `polish`, backed by Playwright `@axe-core/playwright` zero-critical/serious checks.

### 11.6 Dev-Only `/dev-login` Route, Predefined Persona Set & Isolated Mock Dataset (`ADR-020`)

For rapid local UX, RBAC, and E2E testing without external SaaS/LLM credentials or repetitive Keycloak OIDC flows, `apps/web` exposes a strictly double-gated dev testing route (`/dev-login`) backed by a separate user set and isolated mock dataset:

- **Fail-Closed Gate**: Active **only** when `WASP_ENV === "dev"` AND `WASP_ENABLE_DEV_LOGIN === "true"`. Otherwise `app/(public)/dev-login/page.tsx` invokes `notFound()` (`404`), `app/api/dev-auth/*/route.ts` returns `404`, and `api-gateway` refuses to mount `/api/v1/dev/*`. Setting `WASP_ENABLE_DEV_LOGIN=true` under `WASP_ENV != "dev"` or `WASP_AIRGAP_MODE=true` aborts container startup with `DEV_AUTH_FORBIDDEN_IN_NON_DEV`.
- **BFF Session Flow**:
  1. Developer or Playwright opens `/dev-login` (also linked by a subtle `Dev Sandbox Login` button on `/sign-in` when enabled).
  2. Clicking a persona card posts `{ personaId }` to `POST /api/dev-auth/login`.
  3. Next.js calls `api-gateway` `POST /api/v1/dev/session` with internal header `X-Wasp-Dev-Secret` (never exposed to browser JS), receives a short-lived Ed25519 JWT (`iss="wasp-dev-login"`), stores it in an encrypted httpOnly cookie `wasp_dev_session` alongside `X-Wasp-Tenant`, and redirects to `/`.
  4. `lib/server/gateway.ts` prefers `wasp_dev_session` (when double-gate is active) before falling back to Better Auth Keycloak sessions; `proxy.ts` recognizes `wasp_dev_session` optimistically only when enabled; `components/shell/DevPersonaBanner.tsx` renders an unmistakable amber **DEV SANDBOX SESSION** banner in the topbar with a 1-click `[Switch Persona]` switcher and `[Reset Mock Data]` trigger (`POST /api/dev-auth/seed`).

**Isolated Mock Tenants** (100% separate from Keycloak dev tenants `acme-dev` / `beta-dev`):

- `00000000-0000-7000-8000-00000000d001` — `sandbox-finops-mock` (**Northstar FinOps Sandbox**)
- `00000000-0000-7000-8000-00000000d002` — `sandbox-health-mock` (**Helios Regulated Sandbox** — cross-tenant RLS denial test tenant)

**Predefined 6-Persona Dev User Set** (`libs/wasp-testing/dev_personas.py` & `tools/dev-seed/personas.json`):

| Persona ID              | Display Name & Email                              | Role (SDD §12.2)      | Isolated Mock Tenant    | SCIM Groups                                        | Primary Test Scenarios                                                        |
| ----------------------- | ------------------------------------------------- | ---------------------- | ----------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------- |
| `dev_org_admin`       | Maya Lin (`maya.admin@mock.wasp.local`)         | `Org Admin`          | `sandbox-finops-mock` | `scim:org-admins`, `scim:finance-controllers`  | SSO/SCIM admin, budgets, licenses, break-glass unmasked prod payloads         |
| `dev_platform_eng`    | Arjun Rao (`arjun.eng@mock.wasp.local`)         | `Platform Eng`       | `sandbox-finops-mock` | `scim:platform-eng`, `scim:eng-india`          | Locked `code.*` edit, Staging→Prod promotion & <5 s rollback, HR RAG       |
| `dev_revops_builder`  | Elena Rostova (`elena.revops@mock.wasp.local`)  | `Automation Builder` | `sandbox-finops-mock` | `scim:revops-builders`                           | Visual canvas + Co-Builder edits, blocked on locked code & Prod deploy        |
| `dev_hitl_controller` | Marcus Vance (`marcus.finance@mock.wasp.local`) | `HITL Reviewer`      | `sandbox-finops-mock` | `scim:finance-controllers`                       | HITL approval inbox, `editable_fields` edits, read-only evidence            |
| `dev_sec_auditor`     | Priya Nair (`priya.audit@mock.wasp.local`)      | `Security Auditor`   | `sandbox-finops-mock` | `scim:security-auditors`, `scim:legal-counsel` | Read-only Studio, hash-chain audit verify/export, Legal RAG ACLs              |
| `dev_tenant_b_admin`  | Jonas Weber (`jonas.helios@mock.wasp.local`)    | `Org Admin`          | `sandbox-health-mock` | `scim:org-admins`                                | Cross-tenant RLS zero-visibility verification against `sandbox-finops-mock` |

**Pre-Seeded Mock Dataset (`tools/dev-seed/`, reset via `just seed-dev`)**:

- **Workflows & Drafts**: `wf_mock_refund_saga` (Journey 1 with `v1.0.0`, `v1.1.0`, and active draft containing a `locked: true` Python risk-scoring node), `wf_mock_hubspot_onboarding` (Journey 2 with a pre-built Co-Builder session & 4-way safety diff proposal), `wf_mock_policy_rag` (Journey 3 with HR `scim:eng-india` vs Legal `scim:legal-counsel` mock vector chunks), and `wf_mock_clickstream_etl` (Journey 4 with 7-day partition statuses, failed Shard-19, and OpenLineage edges).
- **Runs, HITL, Sagas & DLQ**: Completed run, live `SUSPENDED_WAIT` HITL task (`$7,500` dispute waiting in Marcus's queue with editable `approved_amount_cents`), `COMPENSATED` LIFO Saga run with full waterfall, `COMPENSATION_FAILED` incident run, and sample DLQ entries.
- **Mock Upstreams & Governance Data**: Symbolic `secret://mock/*` bindings pointing to a lightweight `mock-upstreams` responder (`compose.override.yaml`) simulating Stripe, NetSuite, HubSpot, Clearbit, Jira, Slack, and deterministic mock LLM responses (zero external API keys required), plus 30 days of synthetic metering rows and a valid 50-entry SHA-256 hash-chained `iam.audit_log`.

---

## 12. Docker, Compose, Helm & Release Engineering

### 12.1 Reusable Multi-Stage Base Images

All 18 Python services inherit `wasp/python-base:3.15` (non-root UID `10001`, `uv` installed in builder only, zero compilers in runtime stage):

```dockerfile
# deploy/docker/python-base/Dockerfile
FROM python:3.15.3-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_DISABLE_PIP_VERSION_CHECK=1
RUN groupadd -g 10001 wasp && useradd -u 10001 -g 10001 -m -s /usr/sbin/nologin wasp

FROM base AS builder
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
WORKDIR /app

# Per-service Dockerfile pattern (services/<name>/Dockerfile):
# FROM wasp/python-base:3.15-builder AS build
# COPY pyproject.toml uv.lock ./
# COPY libs/ libs/
# COPY services/<name>/ services/<name>/
# RUN uv sync --frozen --no-dev --package wasp-<name>
#
# FROM wasp/python-base:3.15 AS runtime
# COPY --from=build --chown=10001:10001 /app/.venv /app/.venv
# ENV PATH="/app/.venv/bin:$PATH"
# USER 10001:10001
# EXPOSE 8080 50051
# HEALTHCHECK --interval=15s --timeout=3s --retries=3 CMD ["python","-c","import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz')"]
# ENTRYPOINT ["wasp-<name>"]
```

Next.js standalone Dockerfile (`apps/web/Dockerfile` inheriting `deploy/docker/node-base/Dockerfile`):

- Stage 1 (`deps`): `corepack enable`, `pnpm install --frozen-lockfile`.
- Stage 2 (`build`): `pnpm --filter @wasp/web build` → generates `.next/standalone`. Immediately run `rm -f apps/web/.next/standalone/.env*` so zero env files are baked in.
- Stage 3 (`runtime`): `node:22-alpine`, UID `10001`, copy `.next/standalone`, `.next/static`, and `public/`, `CMD ["node", "apps/web/server.js"]`, `HOSTNAME=0.0.0.0`, `PORT=3000`.

### 12.2 Docker Compose Profiles & Windows Memory Budget (`compose.yaml`)

| Profile           | Included Services / Containers                                                                                                                                                                                                                                                                                                            | Target RAM          | Primary Use Case                                                                |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------- |
| `infra`         | `postgres` (18 + pgvector), `temporal`, `temporal-ui`, `keycloak` (`-Xmx512m`), `minio`, `redis` (8), `openbao`, `opa`, `envoy`, `mailpit`                                                                                                                                                                          | ~3.2 GB             | Native host development (`uv run` / `pnpm dev`) against containerized infra |
| `core`          | `infra` + Phase 1 services (`web`, `api-gateway`, `iam`, `workflow-service`, `co-builder`, `connector-registry`, `metering`, `event-ingress`, `run-service`, `orchestrator-worker`, `connector-worker`, `secrets-broker`, `sandbox-service`, `model-router`, `notifier`) with per-container `mem_limit` | **≤ 7.8 GB** | Full Phase 1 Studio + durable execution on a 16 GB Windows laptop               |
| `ai`            | `presidio-analyzer`, `presidio-anonymizer`                                                                                                                                                                                                                                                                                            | +1.4 GB             | Phase 2 fail-closed PII Guard testing                                           |
| `rag`           | `retrieval-service`, `qdrant`                                                                                                                                                                                                                                                                                                         | +0.8 GB             | Phase 2 ACL pre-filtered hybrid RAG                                             |
| `rag-ocr`       | `docling-worker`                                                                                                                                                                                                                                                                                                                        | +2.5 GB             | Optional heavy PDF table/OCR layout extraction                                  |
| `local-llm`     | `ollama`                                                                                                                                                                                                                                                                                                                                | +4.0 GB+            | Air-gapped / zero-API-key local Co-Builder & LLM nodes                          |
| `observability` | `otel-collector`, `grafana`, `loki`, `tempo`, `prometheus`                                                                                                                                                                                                                                                                      | +1.6 GB             | Full OTLP 1.12.0 traces, metrics, logs, provisioned dashboards                  |
| `sandbox`       | `egress-proxy` + pre-pulled `python-runner` & `deno-runner`                                                                                                                                                                                                                                                                         | +0.5 GB             | Isolated inline code node egress enforcement                                    |
| `scale`         | `kafka` (KRaft), `gitops-sync`, `data-plane-agent`, `task-runner`                                                                                                                                                                                                                                                                 | +1.8 GB             | Phase 2/3 Kafka EventBus, GitOps, BYOC & OCI task testing                       |
| `full`          | Union of `core`, `ai`, `rag`, `observability`, `sandbox`, `scale`                                                                                                                                                                                                                                                             | ~14 GB              | CI full-stack E2E & release verification                                        |

`compose.override.yaml` activates only in local dev (bind-mounting service sources, starting the lightweight `mock-upstreams` responder for `/dev-login` offline testing, setting `WASP_ENABLE_DEV_LOGIN=true`, and exposing debug/UI ports `3000`, `8088` Temporal UI, `8082` Keycloak, `9001` MinIO Console, `8025` Mailpit, `3001` Grafana). Production/CI run `docker compose -f compose.yaml --profile full up -d`.

### 12.3 Kubernetes Helm Umbrella Chart & Deployment Topologies (`deploy/helm/wasp/`)

- **Structure**: Umbrella `Chart.yaml` composing 18 thin subcharts (`charts/<service>/`, sharing a common library chart `charts/wasp-lib/` for Deployment, Service, HPA/KEDA ScaledObject, PodDisruptionBudget, NetworkPolicy, ServiceMonitor, and Pod Security `restricted`).
- **Topology Presets**:
  1. `values-ha.yaml`: Multi-AZ EKS/GKE/AKS/OpenShift, external HA PostgreSQL (Patroni/RDS Multi-AZ), Redis Cluster or Kafka, KEDA worker autoscaling, `RuntimeClass: gvisor`, cert-manager mTLS.
  2. `values-byoc-control.yaml` + `values-byoc-dataplane.yaml`: Splits Control Plane (7 services + `web`) from Customer VPC Data Plane (11 services + `data-plane-agent` outbound SPIFFE/SPIRE mTLS tunnel; zero inbound VPC ports).
  3. `values-airgap.yaml`: All image refs strictly `<internal-registry>/<repo>@sha256:<digest>`, `WASP_AIRGAP_MODE=true`, internal CA ConfigMap, local vLLM/Ollama routing policies, offline Ed25519 license Secret.

### 12.4 Image Provenance, SBOM & Air-Gapped Bundle Format

- Multi-arch builds (`linux/amd64`, `linux/arm64`) via Docker `buildx`.
- Every release image gets: `trivy` CVE gate (0 CRITICAL), `syft` SPDX SBOM attached as OCI referrer, and `cosign` signature verified against pinned key/OIDC identity.
- Air-gapped bundle (`wasp airgap bundle`, `P3-AIR-001`): produces `wasp-airgap-v<semver>.tar.zst` containing OCI layout dir of all digest-pinned images, offline Helm `.tgz`, OPA Rego bundle, Cosign offline verification bundle, SBOMs, and signed `manifest.sha256`.

---

## 13. CI/CD Pipelines & Developer Automation (`justfile`)

### 13.1 Cross-Platform `justfile` Contract (PowerShell 5.1 & Bash Compatible)

Every task in this guide assumes these standard recipes exist at repo root:

| Command                 | Action                                                                                                                                    |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `just setup`          | Verify Python 3.15, `uv`, Node 22, Corepack/`pnpm`, `buf`, Docker; run `uv sync` & `pnpm install`                               |
| `just gen-proto`      | `buf lint && buf generate` → `libs/wasp-proto`                                                                                       |
| `just gen-ir`         | Export `schemas/wasp.ir.v1.json` + generate `packages/ir-types`                                                                       |
| `just gen-api`        | Export `api-gateway` OpenAPI 3.1 → generate `packages/api-client`                                                                    |
| `just gen-events`     | Export CloudEvents Pydantic data schemas → `schemas/events/`                                                                           |
| `just gen-all`        | Run all 4 generators + verify `git diff --exit-code`                                                                                    |
| `just lint`           | `ruff check`, `ruff format --check`, `mypy --strict`, `import-linter`, `eslint`, `tsc --noEmit`, `buf lint`, `hadolint`   |
| `just test <scope>`   | Run unit + contract + integration tests for `<scope>` (or `all`)                                                                      |
| `just verify <scope>` | `just lint` + `just gen-all` drift check + `just test <scope>`                                                                      |
| `just up <profile>`   | `docker compose --profile <profile> up -d --wait`                                                                                       |
| `just down`           | `docker compose --profile full down`                                                                                                    |
| `just migrate`        | Run Alembic migrations across all 14 stateful Python service schemas                                                                      |
| `just seed-dev`       | Idempotently reset & seed the 2 isolated mock tenants, 6 dev-login personas, and mock workflows/runs/HITL/audit data (`tools/dev-seed`) |
| `just e2e`            | Run `tests/e2e` + Playwright `apps/web/e2e` against `compose.yaml`                                                                  |

### 13.2 GitHub Actions Workflows (`.github/workflows/`)

| Workflow              | Trigger                           | Jobs & Blocking Gates                                                                                                                                                                                                                                                                                                                        |
| --------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ci.yml`            | Every push & PR                   | 1) Codegen drift check (`just gen-all`); 2) `buf lint` + `buf breaking`; 3) Python lint/mypy/import-linter + matrix unit/contract/integration (testcontainers + Temporal `Replayer`); 4) `pnpm` web lint/tsc/Vitest; 5) `hadolint`, `gitleaks`, `pip-audit`, `pnpm audit`; 6) `helm lint` + `helm template` validation |
| `images.yml`        | PR (build-only) & `main` (push) | Build `python-base`, `node-base`, 18 services, `web`, sandbox runners (`amd64`/`arm64`), `trivy` scan (fail on CRITICAL), `syft` SBOM, `cosign` sign                                                                                                                                                                         |
| `e2e.yml`           | PR to `main` & nightly          | Boot `docker compose -f compose.yaml --profile full up -d --wait`, run Journeys 1–4 API E2E + Playwright + axe-core WCAG 2.2 AA + capture traces/screenshots on failure                                                                                                                                                                   |
| `chaos-nightly.yml` | Nightly schedule                  | Run `tests/chaos` (mid-step worker `SIGKILL`, LIFO saga verification, Redis/Kafka partition, DB failover) + `tests/security` (ZAP, RLS matrix, RAG zero-leak, sandbox breakout)                                                                                                                                                        |
| `release.yml`       | Git tag `v*.*.*`                | Multi-arch signed images, digest-pinned Helm OCI chart publish, `wasp airgap bundle` build & enclave verification test, upgrade-migration test from prior minor release                                                                                                                                                                    |
| `codeql.yml`        | PR + weekly                       | GitHub CodeQL static security analysis for Python & TypeScript                                                                                                                                                                                                                                                                               |

---

## 14. Delivery Backlog — Phase 1 (Core Durable Studio MVP)

**Goal**: Deliver the end-to-end Core Durable Studio MVP (SDD §14.1 Phase 1, **46 tasks** across 8 waves): Canonical IR (`wasp.ir/v1`), 60 FPS Visual Canvas, AI Co-Builder (full + scoped edit + checksum lock + dry-run auto-fix), Temporal-backed Durable Orchestrator with LIFO Sagas and zero-compute HITL, 30 curated connectors, OpenAPI 3.1.1 / Webhook / MCP (`2026-07-28`) importers, inline Python/Deno/SQL sandboxes, LiteLLM-backed governed `model-router`, Visual Execution Inspector with deterministic checkpoint replay, dev-only `/dev-login` persona switcher & isolated mock dataset, Docker Compose (`infra`/`core`/`observability`), and base Helm chart.

### Phase 1 Wave Overview & Parallelization Map

| Wave | Focus                                                                                        | Task Range                     | Count | Can Run in Parallel With                                                              |
| ---- | -------------------------------------------------------------------------------------------- | ------------------------------ | ----- | ------------------------------------------------------------------------------------- |
| 1.1  | Monorepo Foundation, Tooling, Shared Libs, Base Docker/CI                                    | `P1-FND-001`..`P1-FND-008` | 8     | Sequential backbone (`P1-FND-007` parallel with `002`–`006`)                   |
| 1.2  | Canonical IR `wasp.ir/v1`, Codegen, Validator, Expressions, Patch Guard                    | `P1-IR-001`..`P1-IR-005`   | 5     | Parallel with `P1-FND-004`..`008` after `P1-FND-003`                            |
| 1.3  | Keycloak/IAM, Secrets Broker, Workflow Service, Metering, Gateway, CLI                       | `P1-CTL-001`..`P1-CTL-006` | 6     | `CTL-002`, `CTL-003`, `CTL-004` parallel after `CTL-001`                      |
| 1.4  | Temporal Runtime, `WaspRunWorkflow`, LIFO Sagas, HITL, Run Service, Ingress, Notifier      | `P1-ORC-001`..`P1-ORC-007` | 7     | Parallel with Wave 1.5 after `P1-ORC-001`                                           |
| 1.5  | Connector SDK, Registry/Worker, OpenAPI/Webhook/MCP Importers, 30 Connectors                 | `P1-CON-001`..`P1-CON-005` | 5     | `CON-003`, `CON-004`, `CON-005` parallel after `CON-002`                      |
| 1.6  | Sandbox Service, LiteLLM Model Router, AI Co-Builder & 100-Prompt Benchmark                  | `P1-AI-001`..`P1-AI-005`   | 5     | `AI-001` & `AI-002` parallel after `ORC-001`                                    |
| 1.7  | Next.js 16 BFF, 60 FPS Canvas, Config/Code Editors, Co-Builder UI, Inspector, `/dev-login` | `P1-WEB-001`..`P1-WEB-007` | 7     | `WEB-001` starts after `CTL-005`; `WEB-005`, `WEB-006` & `WEB-007` parallel |
| 1.8  | Base Helm Chart, OTel LGTM, Journeys 1 & 2 E2E, Chaos & 1k Steps/Sec Gate                    | `P1-OPS-001`..`P1-OPS-003` | 3     | Phase 1 exit gate                                                                     |

### Wave 1.1 — Monorepo Foundation, Tooling & Shared Core

#### `P1-FND-001` — Monorepo Bootstrap, `uv` & `pnpm` Workspaces, ADRs & Versions Registry

- **Wave**: 1.1 · **Depends on**: none
- **Maps to SDD**: §1.3, `ADR-006`..`ADR-020`
- **Files / Scope**: `pyproject.toml`, `uv.lock`, `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `apps/web/package.json` (remove `apps/web/yarn.lock`), `justfile`, `.editorconfig`, `.gitattributes`, `.gitignore`, `.dockerignore`, `.pre-commit-config.yaml`, `.env.example`, `LICENSE`, `README.md`, `docs/versions.md`, `docs/adr/ADR-006..020-*.md`
- **Implementation Spec**:
  - Configure root `pyproject.toml` as a `uv` workspace (`members = ["libs/*", "services/*", "tools/*"]`, `requires-python = ">=3.15,<3.16"`) with shared `ruff`, `mypy --strict`, `pytest`, and `import-linter` sections.
  - Migrate `apps/web` from `yarn 1.22.22` to `pnpm` via Corepack (`pnpm-workspace.yaml` covering `apps/*`, `packages/*`), removing `apps/web/yarn.lock` while preserving `apps/web/AGENTS.md` and the **no-`src/`** layout.
  - Write cross-platform `justfile` (§13.1) using PowerShell-safe & bash-safe invocations.
  - Query latest stable versions per §5.1 and populate `docs/versions.md`; export `ADR-006` through `ADR-020` into `docs/adr/`.
- **Verification & Acceptance Criteria**:
  - `just setup` succeeds cleanly on Windows PowerShell and Linux; `uv sync --frozen` and `pnpm install --frozen-lockfile` succeed.
  - `apps/web/src` does not exist; `pnpm --filter @wasp/web build` succeeds.
  - `pre-commit run --all-files` passes on clean checkout.

#### `P1-FND-002` — Protobuf Root & `buf` Codegen Pipeline (`libs/wasp-proto`)

- **Wave**: 1.1 · **Depends on**: `P1-FND-001`
- **Maps to SDD**: §6.2
- **Files / Scope**: `buf.yaml`, `buf.gen.yaml`, `proto/wasp/common/v1/{principal,errors,pagination,money,artifact}.proto`, `libs/wasp-proto/pyproject.toml`, `tools/codegen/gen_proto.py`
- **Implementation Spec**:
  - Author `wasp.common.v1` messages (`TenantRef`, `Principal`, `SecurityContext`, `PageRequest`, `PageResponse`, `ArtifactRef`, `Money`, `ErrorDetail`).
  - Configure `buf.yaml` (`DEFAULT` lint + `FILE` breaking) and `buf.gen.yaml` generating `grpcio` Python stubs + `mypy-protobuf` `.pyi` into `libs/wasp-proto/src/wasp_proto/`.
- **Verification & Acceptance Criteria**:
  - `just gen-proto` generates typed stubs with zero warnings; `mypy --strict libs/wasp-proto` passes; re-running `just gen-proto` produces `git diff --exit-code`.

#### `P1-FND-003` — `libs/wasp-common` Part 1: Config, Logging Scrubber, Errors, OTel & Health

- **Wave**: 1.1 · **Depends on**: `P1-FND-002`
- **Maps to SDD**: §12.3, §13.1, `REQ-027`, `REQ-028`
- **Files / Scope**: `libs/wasp-common/src/wasp_common/{config,logging,errors,otel,health,protocols,retry,entitlements}.py`, `libs/wasp-common/tests/unit/`
- **Implementation Spec**:
  - Implement closed `ErrorCode` `StrEnum` (Appendix A), `WaspError`, gRPC `ErrorInterceptor`, and RFC 9457 Problem serializer.
  - Implement `structlog` JSON logger + `scrub_secrets` processor & OTel `ScrubbingSpanProcessor` redacting registered active secrets, JWTs, bearer tokens, and credential keys.
  - Wire OTLP 1.12.0 SDK bootstrap + mandatory metric instruments (§6.11) + async `/healthz` and `/readyz` FastAPI/ASGI health server + `grpc.health.v1`.
  - Implement offline Ed25519 license verifier & `entitlements.require_feature(feature)` helper (`ADR-016`) + `wasp_common.retry` full-jitter exponential backoff.
- **Verification & Acceptance Criteria**:
  - Unit tests prove secret values registered in context never appear in captured JSON logs or OTel span attributes; error mapping covers all Appendix A codes; Ed25519 license verification passes valid tokens and rejects tampered/expired tokens.

#### `P1-FND-004` — `libs/wasp-common` Part 2: Async DB/RLS, Outbox/Inbox Relay & Principal Auth

- **Wave**: 1.1 · **Depends on**: `P1-FND-003`
- **Maps to SDD**: §6.2, §12.1, `ADR-011`
- **Files / Scope**: `libs/wasp-common/src/wasp_common/{db,outbox,inbox,auth,context,app}.py`, `libs/wasp-common/tests/integration/`
- **Implementation Spec**:
  - Implement `tenant_tx(session_factory, tenant_id)` executing transaction-local `SELECT set_config('wasp.tenant_id', :tid, true)` and Alembic helper `enable_tenant_rls(schema, table)`.
  - Implement transactional `OutboxRepository`, leader-elected `OutboxRelay` (`pg_try_advisory_lock`), and `InboxGuard` idempotent consumer helper.
  - Implement `PrincipalInterceptor` (verifying gateway EdDSA JWT via cached JWKS and setting `contextvars`) and `ServiceApp` lifecycle runner (SIGTERM drain ≤25 s).
- **Verification & Acceptance Criteria**:
  - Testcontainers Postgres 18 test proves RLS blocks cross-tenant reads/writes and missing-tenant queries return 0 rows; outbox relay publishes atomically and inbox rejects duplicate `event_id`.

#### `P1-FND-005` — `libs/wasp-adapters` Baseline: Storage, Vault, EventBus & Redis Primitives

- **Wave**: 1.1 · **Depends on**: `P1-FND-004`
- **Maps to SDD**: §11.1, `REQ-025`, `REQ-027`, `ADR-011`
- **Files / Scope**: `libs/wasp-adapters/src/wasp_adapters/{ports,storage_s3,vault_openbao,vault_env_dev,bus_redis,redis_primitives,factory}.py`, `libs/wasp-adapters/tests/integration/`
- **Implementation Spec**:
  - Implement `ObjectStorage` (`S3ObjectStorage` compatible with MinIO & AWS S3 via `aioboto3`, streaming SHA-256 verification raising `ARTIFACT_INTEGRITY_ERROR`, presigned URLs, `<tenant_id>/` prefix enforcement).
  - Implement `SecretVault` (`OpenBaoSecretVault` using KV v2 + Transit DEK wrap/unwrap + `destroy_tenant_kek`; `DevEnvSecretVault` gated strictly to `WASP_ENV=dev`).
  - Implement `EventBus` (`RedisStreamsEventBus` with `XGROUP`, `XREADGROUP`, `XACK`, 10-attempt poison DLQ routing) plus `RedisDistributedLock`, `RedisLuaRateLimiter`, and `RedisConcurrencySemaphore`.
- **Verification & Acceptance Criteria**:
  - Integration tests against MinIO, OpenBao, and Redis 8 testcontainers verify corrupted object checksum raises `ARTIFACT_INTEGRITY_ERROR`, Transit DEK wrap/unwrap round-trips, Redis Streams consumer groups recover unacked messages, and Lua rate limiter enforces burst caps accurately.

#### `P1-FND-006` — `libs/wasp-testing` & Service Generator Scaffold

- **Wave**: 1.1 · **Depends on**: `P1-FND-005`
- **Maps to SDD**: §13.4
- **Files / Scope**: `libs/wasp-testing/src/wasp_testing/{containers,temporal,principals,http_mocks}.py`, `tools/codegen/service-template/`, `tools/codegen/new_service.py`
- **Implementation Spec**:
  - Provide reusable pytest session fixtures (`pg18_container`, `redis_container`, `minio_container`, `openbao_container`, `temporal_env`, `make_principal_headers`, `assert_rls_isolated`).
  - Create `tools/codegen/service-template/` generating a compliant hexagonal service (`pyproject.toml`, `Dockerfile`, `alembic.ini`, `config.py`, `main.py`, `README.md`, `tests/{unit,contract,integration}`).
- **Verification & Acceptance Criteria**:
  - Running `new_service.py` into a temp directory produces a service passing `ruff`, `mypy --strict`, `import-linter`, and `pytest`.

#### `P1-FND-007` — Reusable Docker Base Images, Root `compose.yaml` (`infra` + `core`) & Init Scripts

- **Wave**: 1.1 · **Depends on**: `P1-FND-001`
- **Maps to SDD**: §11.2, `REQ-026`, `ADR-019`
- **Files / Scope**: `deploy/docker/python-base/Dockerfile`, `deploy/docker/node-base/Dockerfile`, `compose.yaml`, `compose.override.yaml`, `deploy/compose/postgres/init/01_init_databases_and_roles.sql`, `deploy/compose/envoy/envoy.yaml`, `deploy/compose/temporal/dynamicconfig.yaml`, `deploy/compose/openbao/bootstrap.sh`, `deploy/compose/opa/config.yaml`
- **Implementation Spec**:
  - Author multi-stage non-root `wasp/python-base:3.15` and `wasp/node-base:22-alpine` images (§12.1).
  - Author `compose.yaml` with `infra` and `core` profiles, explicit per-container memory limits keeping `core` ≤ 7.8 GB RAM on Windows, Keycloak `-Xmx512m`, healthchecks on every container, and `deploy/compose/postgres/init/01_init_databases_and_roles.sql` creating databases (`wasp`, `temporal`, `temporal_visibility`, `keycloak`), all 15 schemas, and `NOBYPASSRLS` roles.
  - Enable `matching.enableFairness: true` and `matching.useNewMatcher: true` in Temporal dynamic config.
- **Verification & Acceptance Criteria**:
  - `hadolint` passes on base Dockerfiles; `just up infra` reaches all-healthy in <45 s on Windows Docker Desktop; psql check confirms `pgvector` extension installed and every `<svc>_svc` role has `rolbypassrls = false`.

#### `P1-FND-008` — GitHub Actions CI Pipeline Baseline

- **Wave**: 1.1 · **Depends on**: `P1-FND-002`, `P1-FND-006`, `P1-FND-007`
- **Maps to SDD**: §12.4
- **Files / Scope**: `.github/workflows/{ci.yml,images.yml,codeql.yml}`
- **Implementation Spec**:
  - Implement `ci.yml` (codegen drift check, `buf lint`/`breaking`, `ruff`, `mypy --strict`, `import-linter`, `eslint`, `tsc`, `pytest`, `vitest`, `hadolint`, `gitleaks`, `pip-audit`, `pnpm audit`), `images.yml` (`buildx` + `trivy` + `syft` + `cosign`), and `codeql.yml`.
- **Verification & Acceptance Criteria**:
  - `actionlint` passes on all workflow YAML files; local `just verify all` matches CI job commands 1:1.

---

### Wave 1.2 — Canonical IR `wasp.ir/v1` & Expression / Patch Engine

#### `P1-IR-001` — `libs/wasp-ir` Pydantic v2 Models & Canonical Serializer

- **Wave**: 1.2 · **Depends on**: `P1-FND-003`
- **Maps to SDD**: §5.1, `REQ-001`, `REQ-008`, `ADR-003`, `ADR-013`
- **Files / Scope**: `libs/wasp-ir/src/wasp_ir/{models,nodes,canonical}.py`, `libs/wasp-ir/tests/unit/test_models.py`
- **Implementation Spec**:
  - Implement strict frozen Pydantic v2 models for `WorkflowIR` (`apiVersion: wasp.ir/v1`), `WorkflowPolicies`, `CompensationSpec`, `EdgeSpec`, and all Phase 1–3 node schemas listed in §7.2 (separating `UiLayout` into a distinct non-executable model).
  - Implement RFC 8785 canonical JSON hashing (`compute_ir_hash`) and deterministic YAML serialization (`dump_canonical_yaml`).
- **Verification & Acceptance Criteria**:
  - Unit + `hypothesis` property tests prove key-order invariance, `ui_layout` independence of `ir_hash`, round-trip YAML↔Model equality, and ≥95% branch coverage.

#### `P1-IR-002` — IR JSON Schema Export & `@wasp/ir-types` TypeScript/Zod Package

- **Wave**: 1.2 · **Depends on**: `P1-IR-001`
- **Maps to SDD**: §5.1, `ADR-013`
- **Files / Scope**: `tools/codegen/gen_ir.py`, `schemas/wasp.ir.v1.json`, `packages/ir-types/{package.json,tsconfig.json,src/types.ts,src/zod.ts,src/portCompat.ts}`
- **Implementation Spec**:
  - Export Draft 2020-12 schema to `schemas/wasp.ir.v1.json`, generate TS types + Zod schemas into `packages/ir-types`, and implement lightweight client-side JSON Schema port-compatibility checker for instant canvas drop feedback.
- **Verification & Acceptance Criteria**:
  - `just gen-ir` succeeds; `pnpm --filter @wasp/ir-types test` validates sample SDD §5.1 YAML converted to JSON and rejects malformed nodes; CI drift check passes.

#### `P1-IR-003` — Topological, Bounded-Cycle, Port-Schema & Lock Validator

- **Wave**: 1.2 · **Depends on**: `P1-IR-001`
- **Maps to SDD**: §5.1, §5.2, `REQ-001`, `REQ-008`, `REQ-015`
- **Files / Scope**: `libs/wasp-ir/src/wasp_ir/validator.py`, `libs/wasp-ir/tests/unit/test_validator.py`
- **Implementation Spec**:
  - Implement Tarjan SCC cycle analyzer permitting cycles **only** through `control.loop.while` or `agent.supervisor` headers with valid `max_iterations`.
  - Validate upstream→downstream JSON Schema port compatibility (Draft 2020-12 + strict `FormatChecker`), verify `code_sha256` on `locked: true` nodes, and produce `SecretBindingInventory` separating draft warnings from publish blockers (`PUBLISH_BLOCKED`).
- **Verification & Acceptance Criteria**:
  - Unit tests cover unbounded cycles (rejected), bounded `loop.while` & `agent.supervisor` cycles (accepted), incompatible port types (inline diagnostics), tampered locked code hash (`CODE_LOCK_VIOLATION`), and unresolved required secrets.

#### `P1-IR-004` — Server-Side Expression Evaluator (`${…}` + `cel-python`)

- **Wave**: 1.2 · **Depends on**: `P1-IR-001`
- **Maps to SDD**: §5.1, `REQ-005`, `ADR-015`
- **Files / Scope**: `libs/wasp-ir/src/wasp_ir/expressions.py`, `libs/wasp-ir/tests/unit/test_expressions.py`
- **Implementation Spec**:
  - Implement `${path}` template interpolation (with `??` default fallback and strict required-field error mode) and `cel-python` evaluator supporting `inputs`, `nodes.<id>.output`, `run`, `env`, `item`, `blackboard`.
  - Enforce AST depth limit (32) and 50 ms evaluation ceiling.
- **Verification & Acceptance Criteria**:
  - Property + benchmark tests verify deterministic evaluation, missing optional → `None`, missing required → structured diagnostic, and p95 latency <20 ms (well under `REQ-005` 100 ms budget).

#### `P1-IR-005` — RFC 6902 IR Patch Guard & 4-Way Safety Diff Engine

- **Wave**: 1.2 · **Depends on**: `P1-IR-003`, `P1-IR-004`
- **Maps to SDD**: §5.2, `REQ-008`, `REQ-009`, `REQ-012`
- **Files / Scope**: `libs/wasp-ir/src/wasp_ir/{patch_guard,diff}.py`, `libs/wasp-ir/tests/unit/test_patch_guard.py`
- **Implementation Spec**:
  - Implement `apply_guarded_patch(base_ir, patch_ops, *, base_ir_hash, scope_node_ids, allow_unlock)` rejecting stale hashes (`IR_CONFLICT` + 3-way merge diff), locked code edits (`CODE_NODE_LOCKED`), and out-of-scope mutations (`PATCH_SCOPE_VIOLATION`, permitting immediate boundary port edge rewiring only).
  - Implement 4-way differ returning `topology_diff`, canonical `yaml_diff`, `permission_delta` (new secrets, OAuth scopes, egress domains, mutating nodes), and `cost_delta` (min/max USD estimate from rate card).
- **Verification & Acceptance Criteria**:
  - Adversarial patch tests (`move`/`copy`/`replace` aliasing tricks targeting locked code nodes or out-of-scope nodes) are 100% blocked; ≥95% branch coverage.

---

### Wave 1.3 — Identity, Gateway, Secrets & Workflow Control Plane

#### `P1-CTL-001` — Keycloak Realm Bootstrap & `services/iam` Core (OPA RBAC + Audit Hash Chain)

- **Wave**: 1.3 · **Depends on**: `P1-FND-004`, `P1-FND-005`, `P1-FND-007`
- **Maps to SDD**: §6.1, §12.2, §12.5, `REQ-029`, `ADR-009`
- **Files / Scope**: `deploy/compose/keycloak/realm-wasp.json`, `proto/wasp/iam/v1/iam.proto`, `services/iam/` (including `policies/rbac.rego`), `services/iam/migrations/`
- **Implementation Spec**:
  - Configure Keycloak realm `wasp` with Organizations enabled, `organization` scope + `oidc-organization-membership-mapper` (*Add organization ID* ON), confidential client `wasp-web`, and seeded dev tenants (`acme-dev`, `beta-dev`) & 5 persona users.
  - Build `services/iam` with Postgres schema `iam`, OPA sidecar client evaluating baseline Rego v1 RBAC rules, `ResolvePrincipal`, `Authorize`, `IssueServiceToken`, and EventBus consumer appending `iam.audit_log` rows computing `entry_hash = SHA-256(prev_entry_hash || canonical_event_json)` + `VerifyAuditChain` RPC.
- **Verification & Acceptance Criteria**:
  - Integration tests verify RLS on `iam` tables, OPA allow/deny decisions, Keycloak OIDC token contains immutable `organization.<slug>.id`, and altering any `audit_log` row causes `VerifyAuditChain` to raise `AUDIT_CHAIN_TAMPER_DETECTED`.

#### `P1-CTL-002` — `services/secrets-broker`: Vault Resolution, Envelope DEKs & OAuth 2.1 PKCE

- **Wave**: 1.3 · **Depends on**: `P1-FND-005`, `P1-CTL-001`
- **Maps to SDD**: §10.3, §12.3, `REQ-004`
- **Files / Scope**: `proto/wasp/secrets/v1/secrets.proto`, `services/secrets-broker/`, `services/secrets-broker/migrations/`
- **Implementation Spec**:
  - Implement `PutSecret`, `ResolveSecret` (strict caller service allowlist; returns short-lived JIT value never persisted to `secrets` schema), `GetTenantDek` (per-tenant AES-256 DEK wrapped via OpenBao Transit).
  - Implement OAuth 2.1 Authorization Code + mandatory PKCE (`S256`) flow (`StartOAuthFlow`, `CompleteOAuthCallback`, `GetValidOAuthToken`) with Redis `DistributedLock` single-flight refresh so concurrent workers never trigger refresh-token race revocation; revoked refresh token transitions connection to `AUTH_EXPIRED` and publishes `dev.wasp.secrets.connection.auth_expired.v1`.
- **Verification & Acceptance Criteria**:
  - Concurrency test firing 20 parallel `GetValidOAuthToken` calls on an expired token triggers exactly **1** refresh request to mock OAuth server; revoked token emits `AUTH_EXPIRED`; RLS test passes.

#### `P1-CTL-003` — `services/workflow-service`: Drafts, Patches, Expressions & Immutable Versions

- **Wave**: 1.3 · **Depends on**: `P1-IR-005`, `P1-CTL-001`
- **Maps to SDD**: §5.2, §6.1, `REQ-005`, `REQ-008`, `REQ-009`, `REQ-010`
- **Files / Scope**: `proto/wasp/workflow/v1/workflow.proto`, `services/workflow-service/`, `services/workflow-service/migrations/`
- **Implementation Spec**:
  - Implement `CreateWorkflow`, `GetDraft`, `ApplyDraftPatch` (wrapping `libs/wasp-ir` Patch Guard + transactional outbox audit), `ValidateIr`, `ValidatePatch`, `DiffIr`, `PreviewExpression`, and `PublishVersion` (checking tenant secret bindings via `secrets-broker` metadata and rejecting unbound required `secret://` refs with `PUBLISH_BLOCKED`).
  - Maintain `dev` environment `release_pointer` updated on publish and emit `dev.wasp.workflow.version.published.v1`.
- **Verification & Acceptance Criteria**:
  - Integration tests prove concurrent stale `base_ir_hash` returns `IR_CONFLICT` with 3-way diff, locked code node patch returns `CODE_NODE_LOCKED`, unbound secret blocks publish (`PUBLISH_BLOCKED`), and RLS isolates tenants.

#### `P1-CTL-004` — `services/metering`: Usage Metering & Offline Ed25519 License Entitlements

- **Wave**: 1.3 · **Depends on**: `P1-FND-005`, `P1-CTL-001`
- **Maps to SDD**: §2.2, §2.3, `ADR-016`
- **Files / Scope**: `proto/wasp/metering/v1/metering.proto`, `services/metering/`, `services/metering/migrations/`
- **Implementation Spec**:
  - Implement monthly-partitioned `metering.usage_event` table and EventBus consumers aggregating Billable Node Transitions (BNT, excluding transient 5xx retries), sandbox compute-seconds, active builder seats, and LLM tokens/cost micros.
  - Implement `GetUsageSummary`, `InstallLicense`, and `GetEntitlements` validating offline Ed25519-signed license payloads (defaulting to `core` edition when unlicensed).
- **Verification & Acceptance Criteria**:
  - Integration tests confirm transient step retry events are excluded from BNT counts, valid Ed25519 license unlocks `enterprise_byoc` flags offline, expired/forged licenses fail closed back to `core`, and RLS passes.

#### `P1-CTL-005` — `services/api-gateway`: FastAPI REST/SSE Edge & `@wasp/api-client` Codegen

- **Wave**: 1.3 · **Depends on**: `P1-CTL-001`, `P1-CTL-002`, `P1-CTL-003`, `P1-CTL-004`
- **Maps to SDD**: §6.1, §6.2, `ADR-008`
- **Files / Scope**: `services/api-gateway/`, `tools/codegen/gen_api.py`, `packages/api-client/{package.json,openapi.json,src/schema.d.ts,src/client.ts}`
- **Implementation Spec**:
  - Implement FastAPI `/api/v1/*` Phase 1 routes (§10.1), Keycloak JWKS JWT middleware, tenant resolution, rotating Ed25519 internal principal JWT issuer (`/.well-known/internal-jwks.json`), Redis per-tenant rate limiter, `Idempotency-Key` middleware, RFC 9457 error handler, and SSE proxy endpoint.
  - Implement `just gen-api` exporting OpenAPI 3.1 JSON and generating `@wasp/api-client` (`openapi-typescript` + `openapi-fetch`).
- **Verification & Acceptance Criteria**:
  - Contract tests verify invalid/expired Keycloak JWT → `401`, wrong tenant org → `403`, duplicate `Idempotency-Key` returns cached response (mismatched payload → `422`), rate limit → `429` with `Retry-After`, and `just gen-api` passes drift check.

#### `P1-CTL-006` — `tools/wasp-cli` Baseline

- **Wave**: 1.3 · **Depends on**: `P1-IR-005`, `P1-CTL-004`
- **Maps to SDD**: §12.4
- **Files / Scope**: `tools/wasp-cli/pyproject.toml`, `tools/wasp-cli/src/wasp_cli/{main,ir_cmd,expr_cmd,license_cmd}.py`
- **Implementation Spec**:
  - Build Typer CLI providing `wasp ir validate <file>`, `wasp ir diff <a.yaml> <b.yaml>`, `wasp expr eval <expr> --context <json>`, and `wasp license inspect <file>` / `wasp license dev-keygen` (dev test key generation only).
- **Verification & Acceptance Criteria**:
  - CLI tests assert non-zero exit codes on invalid IR / locked-hash mismatch and clean JSON output with `--format json`.

---

### Wave 1.4 — Temporal Durable Execution Runtime, Sagas, HITL & Ingress

#### `P1-ORC-001` — `libs/wasp-temporal`: Client/Worker Factory, Encryption + Claim-Check Codec & OTel

- **Wave**: 1.4 · **Depends on**: `P1-FND-005`, `P1-CTL-002`
- **Maps to SDD**: §7.1, §9.3, §13.1, `REQ-019`, `REQ-025`, `ADR-006`
- **Files / Scope**: `libs/wasp-temporal/src/wasp_temporal/{client,codec,interceptors,contracts}.py`, `libs/wasp-temporal/tests/integration/`
- **Implementation Spec**:
  - Implement `WaspPayloadCodec` encrypting all Temporal payloads with tenant DEK (AES-256-GCM) and automatically offloading any payload `> 256 KiB` to `ObjectStorage` as `$wasp_ref` with SHA-256 verification.
  - Implement `ContextPropagationInterceptor` chaining `temporalio.contrib.opentelemetry.TracingInterceptor` + `SecurityContext` headers.
  - Define typed Pydantic activity request/response contracts shared across workers.
- **Verification & Acceptance Criteria**:
  - Integration test against MinIO + OpenBao verifies a 1 MB activity output is stored as <1 KB encrypted `$wasp_ref` inside Temporal payload bytes, decodes back identically, and corrupted S3 blob raises `ARTIFACT_INTEGRITY_ERROR`.

#### `P1-ORC-002` — `services/orchestrator-worker` Part 1: Deterministic `WaspRunWorkflow` IR Interpreter

- **Wave**: 1.4 · **Depends on**: `P1-IR-004`, `P1-ORC-001`
- **Maps to SDD**: §7.1, §7.2, §7.4, `REQ-019`, `REQ-021`, `ADR-006`
- **Files / Scope**: `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/{run_workflow,frontier,idempotency}.py`, `services/orchestrator-worker/tests/{unit,replay}/`
- **Implementation Spec**:
  - Implement `WaspRunWorkflow` executing pinned `WorkflowIR`: DAG frontier dispatch, `control.if`/`switch`, `control.loop.for`/`while` (hard `max_iterations`), `timer.sleep` (`workflow.sleep`), deterministic step `idempotency_key`, and step projection emission (`RUN_STARTED`, `STEP_SCHEDULED`, `STEP_COMPLETED`, `STEP_FAILED`, `SLEEP_SET`).
  - Pass `Priority(fairness_key=str(tenant_id), fairness_weight=...)` onto every activity invocation.
- **Verification & Acceptance Criteria**:
  - Time-skipping `WorkflowEnvironment` tests execute a 30-day `timer.sleep` workflow in <2 s wall time, branch/loop topologies deterministically, and pass Temporal `Replayer` golden history tests.

#### `P1-ORC-003` — `services/orchestrator-worker` Part 2: First-Class LIFO Saga Compensation Engine

- **Wave**: 1.4 · **Depends on**: `P1-ORC-002`
- **Maps to SDD**: §7.3, §7.6, §7.7, `REQ-020`
- **Files / Scope**: `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/saga.py`, `services/orchestrator-worker/tests/unit/test_saga.py`
- **Implementation Spec**:
  - Implement `COMP_REGISTERED` LIFO stack push on mutating step completion with frozen compensation inputs.
  - On terminal downstream failure or HITL rejection, transition to `COMPENSATING`, pop and invoke compensations sequentially in strict `N-1..1` order using compensation retry policy (`max_attempts=10`, up to 5 min backoff) and compensation idempotency keys.
  - On compensation exhaustion, halt rollback, enter `COMPENSATION_FAILED`, emit `wasp_saga_compensations_total{status="failed"}` + incident alert, and expose `@workflow.update override_compensation(retry|mark_resolved)`.
- **Verification & Acceptance Criteria**:
  - Deterministic workflow tests prove exact LIFO order across 4 mutating steps, prove compensation failure halts prior compensations in `COMPENSATION_FAILED`, and prove manual `override_compensation("retry")` completes rollback cleanly.

#### `P1-ORC-004` — `services/orchestrator-worker` Part 3: Zero-Compute HITL, `map.parallel` & `continue_as_new`

- **Wave**: 1.4 · **Depends on**: `P1-ORC-003`
- **Maps to SDD**: §7.4, §9.3, `REQ-016`, `REQ-025`, `ADR-006`
- **Files / Scope**: `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/{hitl,parallel_child,run_workflow}.py`
- **Implementation Spec**:
  - Implement `hitl.approval` via Temporal `@workflow.update("hitl_decision")` (with validator rejecting duplicate/stale decisions) + `workflow.wait_condition(..., timeout=node.timeout_sec)` handling `reassign`, `auto_reject`, and `compensate` escalations.
  - Implement `map.parallel` via bounded-concurrency Child Workflows (`ParallelShardWorkflow`).
  - Implement automatic `workflow.continue_as_new` when history length exceeds configurable threshold (default 10,000, testable at 50), offloading `completed_outputs` to `$wasp_ref` checkpoint.
- **Verification & Acceptance Criteria**:
  - Time-skipping tests prove 72-hour HITL wait + approval with `editable_fields` override, timeout auto-escalation, `map.parallel` concurrency cap enforcement, and seamless `continue_as_new` preserving the LIFO saga stack.

#### `P1-ORC-005` — `services/run-service`: Run Lifecycle, Partitioned Projections, Replay & SSE Stream

- **Wave**: 1.4 · **Depends on**: `P1-CTL-003`, `P1-ORC-004`
- **Maps to SDD**: §7.1, §13.2, `REQ-016`, `REQ-028`
- **Files / Scope**: `proto/wasp/runs/v1/runs.proto`, `services/run-service/`, `services/run-service/migrations/`
- **Implementation Spec**:
  - Implement monthly-partitioned `runs.run_step_event` (§9.2), `runs.run`, and `runs.hitl_task` tables with RLS.
  - Implement `StartRun` (validates inputs vs `inputs_schema`, starts Temporal workflow with Fairness `Priority`), `DryRunIr` (30 s ceiling with mock-connector flag), `CancelRun`, `SubmitHitlDecision` (OPA group check + `editable_fields` JSON Schema validation + Temporal `execute_update`), and `ReplayFromStep` (forks child run pre-seeding `completed_outputs` for `1..K-1`, validating schema compatibility).
  - Implement EventBus projection consumer writing `run_step_event` + Redis PubSub fan-out powering `StreamRunEvents` gRPC server-streaming (supporting `Last-Event-ID` resume).
- **Verification & Acceptance Criteria**:
  - Integration tests prove `ReplayFromStep(step=4)` re-executes only Steps 4..N while Steps 1..3 return memoized outputs with zero activity re-invocations; unauthorized HITL reviewer receives `403`; RLS isolates tenants.

#### `P1-ORC-006` — `services/event-ingress`: Public Webhooks, CloudEvents & Temporal Schedules

- **Wave**: 1.4 · **Depends on**: `P1-CTL-002`, `P1-ORC-005`
- **Maps to SDD**: §6.1, §10.2, `REQ-001`, `REQ-003`
- **Files / Scope**: `proto/wasp/ingress/v1/ingress.proto`, `services/event-ingress/`, `services/event-ingress/migrations/`
- **Implementation Spec**:
  - Expose `POST /hooks/{tenant_slug}/{trigger_slug}` behind Envoy: verify HMAC-SHA256 / RSA-PSS signatures via `secrets-broker`, deduplicate by `Idempotency-Key` / `ce-id` in Redis + `ingress.webhook_dedupe`, wrap into CloudEvents 1.0.2 envelope, and invoke `run-service.StartRun`.
  - Subscribe to `dev.wasp.workflow.version.published.v1` to create/update/delete **Temporal Schedules** for `trigger.schedule` nodes.
- **Verification & Acceptance Criteria**:
  - Integration tests verify invalid HMAC → `401`, duplicate webhook delivery triggers exactly 1 run, valid cron workflow creates an active Temporal Schedule, and Envoy routes `/hooks/*` cleanly.

#### `P1-ORC-007` — `services/notifier`: HITL & Incident Notification Delivery

- **Wave**: 1.4 · **Depends on**: `P1-FND-005`, `P1-CTL-002`, `P1-ORC-001`
- **Maps to SDD**: §7.3, §7.4, `REQ-004`, `REQ-016`
- **Files / Scope**: `services/notifier/`, `services/notifier/migrations/`
- **Implementation Spec**:
  - Consume `hitl.requested`, `connection.auth_expired`, and `run.terminal` (`COMPENSATION_FAILED`) events plus host `wasp-notify` Temporal activities.
  - Implement SMTP (`aiosmtplib`, targeting Mailpit in dev), Slack/Teams webhook, PagerDuty Events v2, and signed generic webhook adapters with Jinja2 templates and `delivery_log` tracking.
- **Verification & Acceptance Criteria**:
  - Integration test against Mailpit verifies HITL suspension delivers a formatted approval email with direct link; Slack mock webhook receives `COMPENSATION_FAILED` incident payload.

---

### Wave 1.5 — Connector SDK, Importers & 30 Curated Connectors

#### `P1-CON-001` — `libs/wasp-connector-sdk`: Declarative Runtime, Pagination, SSRF & SQL Proxy

- **Wave**: 1.5 · **Depends on**: `P1-FND-005`, `P1-IR-001`
- **Maps to SDD**: §9.1, §10.1, §10.3, `REQ-002`, `REQ-004`, `RSK-004`
- **Files / Scope**: `libs/wasp-connector-sdk/src/wasp_connector_sdk/{manifest,runtime,pagination,ssrf,sql_proxy,errors}.py`, `schemas/connector-manifest.v1.json`
- **Implementation Spec**:
  - Define `connector-manifest.v1` Pydantic schema (§10.4) and generic `httpx` runtime enforcing: SSRF IP/DNS + redirect guard (§6.12), Redis token-bucket rate limiting & concurrency semaphore, `Idempotency-Key` injection, `Retry-After` backoff, `RETRYABLE` vs `TERMINAL` error classification, and declarative pagination (`cursor`, `link_rfc8288`, `offset`, `page` with `max_pages` cap and >256 KB streaming `$wasp_ref` offload).
  - Implement `sql_proxy` using `sqlglot` AST inspection enforcing parameterized queries, `read_only` mode (rejecting DML/DDL), single-statement restriction, row cap, and statement timeout.
  - Enforce `RSK-004`: operations flagged `mutating: true, idempotent: false` require either a declared `pre_flight_lookup` operation or explicit HITL confirmation.
- **Verification & Acceptance Criteria**:
  - Unit + `respx` contract tests verify all 4 pagination modes, SSRF blocks `169.254.169.254` and `127.0.0.1` (including via 302 redirect), `sql_proxy` blocks `DROP TABLE` and multi-statement injection in `read_only` mode.

#### `P1-CON-002` — `services/connector-registry` & `services/connector-worker`

- **Wave**: 1.5 · **Depends on**: `P1-CON-001`, `P1-CTL-002`, `P1-ORC-001`
- **Maps to SDD**: §6.1, §10.1, `REQ-002`
- **Files / Scope**: `proto/wasp/connectors/v1/registry.proto`, `services/connector-registry/`, `services/connector-worker/`
- **Implementation Spec**:
  - `connector-registry`: loads bundled versioned manifests from `connectors/*`, stores tenant-imported manifests, enforces immutable semver pinning + deprecation warnings (`REQ-002`), and serves typed node-palette schemas.
  - `connector-worker`: Temporal worker polling `wasp-connectors`, resolving JIT secrets/OAuth tokens from `secrets-broker`, executing declarative or custom Python connector handlers, `http.request`, and `sql.query`, and scrubbing secret values from activity logs.
- **Verification & Acceptance Criteria**:
  - Integration tests execute pinned connector v1.0 alongside v1.1 (deprecated v1.0 still executes; new drafts show warning) and prove zero secret leakage in logs/errors.

#### `P1-CON-003` — OpenAPI 3.1.1, REST/GraphQL Webhook & MCP (`2026-07-28`) Importers

- **Wave**: 1.5 · **Depends on**: `P1-CON-002`
- **Maps to SDD**: §10.2, `REQ-003`
- **Files / Scope**: `services/connector-registry/src/wasp_connector_registry/importers/{openapi,webhook,mcp}.py`, `services/connector-registry/tests/contract/`
- **Implementation Spec**:
  - **OpenAPI 3.1.1**: Parse JSON/YAML into `connector-manifest.v1` in <5 s; detect unsupported `$ref` cycles returning line-numbered diagnostics without partial registration; inject explicit JSON Schema Draft 2020-12 runtime `format` validators (`date-time`, `email`, `uuid`, `uri`).
  - **REST / GraphQL Webhook**: Infer trigger schemas from sample JSON payloads, GraphQL SDL introspection, or CloudEvents profiles and auto-wire HMAC/RSA middleware config.
  - **MCP (`2026-07-28`)**: Stateless Streamable HTTP `server/discover` client (zero sticky `Mcp-Session-Id`), forwarding `Mcp-Method` & `Mcp-Name` headers, propagating W3C `traceparent`/`tracestate`/`baggage` inside `_meta`, mapping `InputRequiredResult` to durable HITL pauses, and preserving read-only vs `destructive`/`mutating` annotations.
- **Verification & Acceptance Criteria**:
  - Contract tests import a 100-endpoint OpenAPI 3.1.1 spec in <5 s, reject a cyclic `$ref` spec cleanly with line number, and import + invoke a mock MCP `2026-07-28` Streamable HTTP server verifying `_meta` trace headers and `InputRequiredResult` HITL mapping.

#### `P1-CON-004` — Curated Connectors Batch A (15 Connectors: DB, Payments/ERP, Messaging)

- **Wave**: 1.5 · **Depends on**: `P1-CON-002`
- **Maps to SDD**: §10.1, `REQ-002`
- **Files / Scope**: `connectors/{postgres,mysql,snowflake,bigquery,clickhouse,stripe,netsuite,quickbooks,adyen,chargebee,slack,microsoft-teams,smtp,sendgrid,pagerduty}/`
- **Implementation Spec**:
  - Author versioned `manifest.yaml` (and `handler.py` for SQL DBs & SMTP), including full compensation operations needed for Journey 1 (`netsuite.credit_hold` / `release_credit_hold`, `stripe.create_refund` / `payout`), recorded fixtures, and contract tests.
- **Verification & Acceptance Criteria**:
  - All 15 connectors pass `wasp-connector-sdk` schema validation and recorded-fixture contract suites (`pagination`, `Retry-After`, `RETRYABLE` vs `TERMINAL`, idempotency headers).

#### `P1-CON-005` — Curated Connectors Batch B (15 Connectors: CRM, Dev/ITSM, Storage/Knowledge)

- **Wave**: 1.5 · **Depends on**: `P1-CON-002`
- **Maps to SDD**: §10.1, `REQ-002`
- **Files / Scope**: `connectors/{salesforce,hubspot,pipedrive,clearbit,twilio,jira,github,gitlab,servicenow,aws-s3,google-sheets,google-drive,gmail,sharepoint,confluence}/`
- **Implementation Spec**:
  - Author versioned `manifest.yaml`, recorded fixtures, and contract tests covering Journey 2 (`hubspot`, `clearbit`, `jira`), Journey 3 (`sharepoint`, `confluence`, `aws-s3`), and standard CRM/ITSM workflows, bringing total curated catalog to **30 connectors**.
- **Verification & Acceptance Criteria**:
  - All 15 connectors pass contract tests; `connector-registry` reports `>= 30` active versioned connectors.

---

### Wave 1.6 — Sandboxed Code Runtime, Model Router & AI Co-Builder

#### `P1-AI-001` — `services/sandbox-service`, Runner Images, Egress Proxy & Dependency Layer Cache

- **Wave**: 1.6 · **Depends on**: `P1-FND-005`, `P1-CON-001`, `P1-ORC-001`
- **Maps to SDD**: §9.1, `REQ-023`, `ADR-012`
- **Files / Scope**: `proto/wasp/sandbox/v1/sandbox.proto`, `services/sandbox-service/`, `sandbox-images/{python-runner,deno-runner,egress-proxy}/`
- **Implementation Spec**:
  - Implement `SandboxRuntime` port with (1) `GVisorRuntime` (`runsc` systrap, default whenever `WASP_ENV != dev`) and (2) `HardenedDockerDevRuntime` (isolated network/egress-proxy, `--read-only`, `--cap-drop ALL`, `no-new-privileges`, seccomp, `--pids-limit 64`, UID `10001`, hard-refusing startup if `WASP_ENV != dev`).
  - Build `python-runner` (Python 3.15 + content-addressed `uv.lock` layer cache keyed by `sha256(runtime + lockfile)`) and `deno-runner` (`--deny-read --deny-write --deny-env --deny-run` + allowlisted `--allow-net`).
  - Configure transparent Envoy `egress-proxy` enforcing per-tenant DNS/CIDR allowlists and blocking RFC1918 + `169.254.169.254`. Emit `wasp_sandbox_cold_start_ms` and `SANDBOX_RESOURCE_EXCEEDED` on OOM/timeout.
- **Verification & Acceptance Criteria**:
  - Integration tests run Python & Deno scripts with typed I/O contracts, verify dependency cache hit skips re-install, verify OOM/infinite-loop/fork-bomb kills cleanly with `SANDBOX_RESOURCE_EXCEEDED`, verify unauthorized egress & `169.254.169.254` are blocked, and verify `docker-dev` refuses boot under `WASP_ENV=prod`.

#### `P1-AI-002` — `services/model-router` Phase 1: LiteLLM SDK, Capability Shims, Circuit Breakers & Structured Outputs

- **Wave**: 1.6 · **Depends on**: `P1-FND-005`, `P1-CTL-004`, `P1-ORC-001`
- **Maps to SDD**: §8.1, `REQ-013`, `REQ-014`, `ADR-010`
- **Files / Scope**: `proto/wasp/models/v1/models.proto`, `services/model-router/`, `services/model-router/migrations/`
- **Implementation Spec**:
  - Embed exact-pinned `litellm` SDK (`litellm.telemetry = False`, zero third-party callbacks) with capability shims (`providers/{openai,anthropic,gemini,vllm,ollama}.py`): Anthropic `output_config.format` + `stop_reason == "refusal"` trap, Gemini `response_format` + stateless `store=false`, vLLM OpenAI-compatible structured outputs, and Ollama local `/api/chat` (blocking Ollama Cloud on structured-output nodes).
  - Implement named routing policies with sliding-window circuit breakers (trip after 5 consecutive 5xx/429 or >10% error rate / 60 s) and <500 ms ordered fallback chains (`MODEL_PROVIDER_EXHAUSTED` if all fail).
  - Enforce post-call JSON Schema Draft 2020-12 validation with max-2 bounded repair retries before routing to deterministic failure edge; emit `wasp_llm_tokens_total` and `wasp_llm_cost_micros_total` from WASP's versioned `models.rate_card`.
- **Verification & Acceptance Criteria**:
  - Contract tests with recorded provider fixtures verify automatic failover on 429/500 in <500 ms, Anthropic refusal edge routing, schema violation 2-pass repair, Ollama Cloud rejection, and accurate micro-USD rate-card attribution.

#### `P1-AI-003` — `services/co-builder` Part 1: NL-to-IR Compiler, Scoped Editing & Auto-Wire

- **Wave**: 1.6 · **Depends on**: `P1-CTL-003`, `P1-CON-002`, `P1-AI-002`
- **Maps to SDD**: §5.2, §5.3, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`
- **Files / Scope**: `proto/wasp/cobuilder/v1/cobuilder.proto`, `services/co-builder/`, `services/co-builder/migrations/`
- **Implementation Spec**:
  - Implement NL-to-IR full-workflow generation and `scope_node_ids` targeted subgraph editing by calling `model-router.InvokeStructured` (never providers directly).
  - Ground prompts strictly in `connector-registry` schemas and symbolic `secret://` refs (zero secret values).
  - Run bidirectional JSON Schema field auto-wiring, emit structured `MissingInputsChecklist` for ambiguous parameters or unbound secrets, and validate every emitted RFC 6902 patch via `workflow-service.ValidatePatch` (rejecting out-of-scope or locked-code edits before presenting to UI).
- **Verification & Acceptance Criteria**:
  - Tests prove Co-Builder rejects patches modifying unselected nodes or `locked: true` code blocks, prompts to import OpenAPI/MCP when encountering unknown external APIs, and never includes plaintext secrets in model requests.

#### `P1-AI-004` — `services/co-builder` Part 2: Sandbox Dry-Run Simulator, Auto-Fix & 4-Way Diff

- **Wave**: 1.6 · **Depends on**: `P1-AI-003`, `P1-ORC-005`, `P1-AI-001`
- **Maps to SDD**: §5.2, §5.3, `REQ-011`, `REQ-012`
- **Files / Scope**: `services/co-builder/src/wasp_co_builder/application/{simulator,autofix,proposal_service}.py`
- **Implementation Spec**:
  - Execute proposed patched IR via `run-service.DryRunIr` (30 s hard ceiling) with mutating connectors stubbed to deterministic schema-compliant mock payloads.
  - On expression/schema failures, execute bounded max-2 Auto-Fix passes emitting reviewable JSON Patches.
  - Attach `workflow-service.DiffIr` 4-way safety diff (topology diff, canonical YAML diff, permission/egress delta, min/max USD cost estimate) to every proposal before `AcceptProposal`.
- **Verification & Acceptance Criteria**:
  - Integration tests simulate Journey 2 (detecting missing Jira `priority` enum, auto-fixing in 1 pass), verify 30 s infinite-loop cutoff reports offending `node_id`, and verify 4-way diff fields populate accurately.

#### `P1-AI-005` — 100-Prompt Co-Builder Benchmark Suite (`tools/cobuilder-bench`)

- **Wave**: 1.6 · **Depends on**: `P1-AI-004`, `P1-CON-004`, `P1-CON-005`
- **Maps to SDD**: §14.1 (Phase 1 Exit Criterion), `REQ-007`
- **Files / Scope**: `tools/cobuilder-bench/{scenarios.yaml,runner.py,scorer.py,README.md}`
- **Implementation Spec**:
  - Author 100 representative enterprise automation prompts (webhooks, CRM-ERP syncs, HITL approvals, LIFO sagas, scoped edits, code nodes, LLM structured outputs, schedules) with deterministic IR validity, lock-preservation, and scope-isolation scorers.
- **Verification & Acceptance Criteria**:
  - Benchmark runner produces structured JSON/Markdown report proving **≥95%** valid Canonical IR compilation within ≤2 repair passes (Phase 1 exit criterion).

---

### Wave 1.7 — Next.js 16 Studio BFF, Visual Canvas & Execution Inspector

#### `P1-WEB-001` — `apps/web` Foundation, Design System (`impeccable` `Operate` Mode), Better Auth & BFF Proxy

- **Wave**: 1.7 · **Depends on**: `P1-FND-001`, `P1-CTL-001`, `P1-CTL-005`
- **Maps to SDD**: §6.1, `ADR-008`, `ADR-009`, `ADR-019`
- **Files / Scope**: `apps/web/{PRODUCT.md,DESIGN.md,next.config.ts,proxy.ts,components.json}`, `apps/web/app/{layout.tsx,globals.css,(public)/sign-in/page.tsx,(studio)/layout.tsx,(studio)/page.tsx,api/**}`, `apps/web/lib/{auth.ts,auth-client.ts,env.ts,server/*,client/*}`, `apps/web/components/{ui/*,shell/*}`, `apps/web/Dockerfile`
- **Implementation Spec**:
  - Strictly maintain **no `src/` directory**. Read `apps/web/node_modules/next/dist/docs/` (`proxy.md`, `self-hosting.md`, `authentication.md`).
  - Capture `PRODUCT.md` and `DESIGN.md` via `.agent/skills/impeccable/SKILL.md` in `Operate` mode; set up dual-theme (dark-default + light) Tailwind 4 semantic tokens + `shadcn/ui`.
  - Configure Better Auth (`genericOAuth` Keycloak with `offline_access` & `organization`, Postgres `web` schema, `encryptTokens: true`), Next 16 `proxy.ts` optimistic cookie check, `'server-only'` `gateway.ts` client using `@wasp/api-client`, allowlisted `/api/bff/[...path]`, SSE `/api/runs/[runId]/events`, `/api/uploads/presign`, and `/api/health`.
  - Build Studio shell (sidebar, tenant switcher, theme toggle, `Cmd+K` command palette) wrapped properly in `<Suspense>` for `cacheComponents: true`.
- **Verification & Acceptance Criteria**:
  - Vitest + Playwright verify Keycloak sign-in, token auto-refresh, tenant org switch, rejected non-allowlisted `/api/bff/unknown` (`404`), standalone Docker image builds with zero `.env*` inside `.next/standalone`, and `apps/web/src` does not exist.

#### `P1-WEB-002` — 60 FPS Typed Visual Workflow Canvas (`@xyflow/react` + `elkjs` + Zustand)

- **Wave**: 1.7 · **Depends on**: `P1-WEB-001`, `P1-IR-002`
- **Maps to SDD**: §4 Pillar 1, `REQ-001`, `REQ-008`
- **Files / Scope**: `apps/web/app/(studio)/workflows/{page.tsx,new/page.tsx,[workflowId]/page.tsx}`, `apps/web/components/canvas/*`, `apps/web/lib/ir/*`, `apps/web/stores/canvasStore.ts`, `apps/web/hooks/{useAutosaveDraft.ts,useKeyboardCanvas.ts}`
- **Implementation Spec**:
  - Build node palette populated from `connector-registry`, custom typed node renderers (triggers, control flow, connectors, code, LLM, HITL, compensation badge), real-time port JSON Schema validation with inline mismatch diagnostics (`REQ-001`), `elkjs` auto-layout, undo/redo, full keyboard operability, debounced RFC 6902 patch autosave with `ETag`/`If-Match`, and `409 IR_CONFLICT` three-way merge dialog.
- **Verification & Acceptance Criteria**:
  - Unit tests cover IR↔React Flow round-trip & patch generation; Playwright test assembles a 50-node graph at ≥60 FPS, rejects mismatched edge drops with inline diagnostic, and verifies moving a node leaves `ir_hash` unchanged.

#### `P1-WEB-003` — Node Config Drawer, Visual Payload Mapper & Locked Code Editor

- **Wave**: 1.7 · **Depends on**: `P1-WEB-002`
- **Maps to SDD**: §4 Pillar 1, §5.2, `REQ-005`, `REQ-008`, `REQ-023`
- **Files / Scope**: `apps/web/components/node-config/*`, `apps/web/components/code/*`
- **Implementation Spec**:
  - Build slide-over Node Config Drawer with drag-to-map upstream→downstream JSON schema tree, CEL/`${…}` expression editor calling `/api/bff/expressions:preview` (<100 ms live preview), compensation block editor, and Monaco editor for `code.python`/`typescript`/`sql` displaying `locked: true` badge, `code_sha256`, and RBAC-gated unlock confirmation modal.
- **Verification & Acceptance Criteria**:
  - Component + Playwright tests verify live expression preview against sample JSON, type coercion error banners, and lock-protection toggle round-tripping to `workflow-service`.

#### `P1-WEB-004` — AI Co-Builder Panel, Scoped Selection & 4-Way Safety Diff Viewer

- **Wave**: 1.7 · **Depends on**: `P1-WEB-003`, `P1-AI-004`
- **Maps to SDD**: §5.2, §5.3, `REQ-007`..`REQ-012`
- **Files / Scope**: `apps/web/components/cobuilder/*`, `apps/web/stores/coBuilderStore.ts`
- **Implementation Spec**:
  - Build collapsible Co-Builder panel supporting full-workflow prompts and selected-node scoped prompts (`scope_node_ids` chips synced with canvas selection).
  - Render missing credentials/inputs checklist, dry-run step trace viewer with one-click guided auto-fix, and 4 synchronized pre-acceptance tabs: (a) Canvas Topology Diff (green/amber/red overlay), (b) Monaco side-by-side YAML Diff, (c) Permission & Egress Delta, (d) Min/Max USD Cost Estimate with `[Accept & Commit]` / `[Reject]`.
- **Verification & Acceptance Criteria**:
  - Playwright test runs a scoped edit on 1 selected node, inspects all 4 diff tabs, accepts the patch, and verifies canvas & `ir_hash` update cleanly.

#### `P1-WEB-005` — Connectors Catalog, OAuth 2.1 Connections, Importer Wizard & Phase 1 HITL Inbox

- **Wave**: 1.7 · **Depends on**: `P1-WEB-001`, `P1-CON-003`, `P1-ORC-005`
- **Maps to SDD**: §10.2, §10.3, §10.4, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-016`
- **Files / Scope**: `apps/web/app/(studio)/{connectors/page.tsx,connectors/import/page.tsx,connections/page.tsx,approvals/page.tsx,approvals/[taskId]/page.tsx,usage/page.tsx}`
- **Implementation Spec**:
  - Build browsable 30+ connector catalog, 3-tab OpenAPI 3.1.1 / Webhook / MCP (`2026-07-28`) Importer wizard with line-numbered validation diagnostics, Connections management with OAuth 2.1 PKCE popup/callback flow and `AUTH_EXPIRED` reconnect banners, Phase 1 HITL approval inbox (evidence + `editable_fields` editor + Approve/Reject), and initial Usage/Metering summary view.
- **Verification & Acceptance Criteria**:
  - Playwright tests upload an OpenAPI 3.1.1 YAML spec into the catalog, create a secret binding, and approve an active HITL task with an edited amount.

#### `P1-WEB-006` — Visual Execution Inspector, Saga Stack & Deterministic Checkpoint Replay UI

- **Wave**: 1.7 · **Depends on**: `P1-WEB-002`, `P1-ORC-005`
- **Maps to SDD**: §13.2, `REQ-028`
- **Files / Scope**: `apps/web/app/(studio)/{workflows/[workflowId]/runs/page.tsx,runs/[runId]/page.tsx}`, `apps/web/components/inspector/*`, `apps/web/hooks/useRunEventsSSE.ts`
- **Implementation Spec**:
  - Overlay live SSE run status onto the read-only workflow canvas (`useRunEventsSSE` with automatic reconnect & `Last-Event-ID`).
  - Render step timing waterfall, sanitized input/output inspector with `$wasp_ref` presigned preview, LLM token/cost breakdown, LIFO Saga compensation stack visualizer (including manual `Retry / Mark Resolved` on `COMPENSATION_FAILED`), and **Replay From Here** modal at any step `K` with optional input override.
- **Verification & Acceptance Criteria**:
  - Playwright test watches a live run transition via SSE, inspects step payloads and saga rollbacks, triggers **Replay From Here** at Step 3, and confirms child run links to `parent_run_id` with Steps 1–2 marked memoized.

#### `P1-WEB-007` — Dev-Only `/dev-login` Persona Switcher, Isolated Mock Dataset Seeder & Prod Kill-Switch Tests

- **Wave**: 1.7 · **Depends on**: `P1-WEB-001`, `P1-ORC-005`, `P1-CON-002`
- **Maps to SDD**: §3.1, §12.2, `ADR-020`
- **Files / Scope**: `apps/web/app/(public)/dev-login/page.tsx`, `apps/web/app/api/dev-auth/{login,logout,seed}/route.ts`, `apps/web/components/shell/DevPersonaBanner.tsx`, `services/api-gateway/src/wasp_api_gateway/routers/dev_auth.py`, `tools/dev-seed/{seeder.py,personas.json,mock_upstreams.py,Dockerfile}`, `tests/security/test_dev_login_disabled_in_prod.py`
- **Implementation Spec**:
  - Implement double-gated (`WASP_ENV=dev` AND `WASP_ENABLE_DEV_LOGIN=true`) dev authentication in `api-gateway` (`GET /api/v1/dev/personas`, `POST /api/v1/dev/session` protected by `X-Wasp-Dev-Secret`, `POST /api/v1/dev/seed`) using a dedicated dev-only Ed25519 keypair (`iss="wasp-dev-login"`) strictly allowlisted to the 6 predefined `dev_*` personas and 2 isolated mock tenants (`sandbox-finops-mock`, `sandbox-health-mock`) defined in §11.6.
  - Abort startup with `DEV_AUTH_FORBIDDEN_IN_NON_DEV` if `WASP_ENABLE_DEV_LOGIN=true` while `WASP_ENV != "dev"` or `WASP_AIRGAP_MODE=true`.
  - Build `apps/web/app/(public)/dev-login/page.tsx` persona/scenario selector (`notFound()` when disabled), `app/api/dev-auth/{login,logout,seed}/route.ts` setting encrypted httpOnly `wasp_dev_session` cookie, and `DevPersonaBanner.tsx` in the Studio header.
  - Build idempotent `tools/dev-seed` (`just seed-dev`) populating mock workflows, locked code nodes, runs, active HITL approval task, LIFO saga trace, metering, and hash-chained audit records strictly within `DEV_MOCK_TENANT_IDS`, plus lightweight `mock-upstreams` container in `compose.override.yaml`.
- **Verification & Acceptance Criteria**:
  - Playwright test signs in via `/dev-login` as all 6 personas (`dev_org_admin` through `dev_tenant_b_admin`), verifies `dev_tenant_b_admin` sees 0 rows from `sandbox-finops-mock` (RLS isolation), approves Marcus's seeded HITL task, and verifies `[Reset Mock Data]` restores clean state without affecting non-mock tenants.
  - `tests/security/test_dev_login_disabled_in_prod.py` proves `WASP_ENV=prod` and `WASP_ENV=staging` return `404` on `/dev-login`, `/api/dev-auth/login`, and `/api/v1/dev/session`, reject dev-signed JWTs with `401`, and abort boot with `DEV_AUTH_FORBIDDEN_IN_NON_DEV` if `WASP_ENABLE_DEV_LOGIN=true`.

---

### Wave 1.8 — Observability, Base Helm Chart & Phase 1 Exit Verification

#### `P1-OPS-001` — Base Helm Umbrella Chart & OTel/Grafana LGTM Observability Profile

- **Wave**: 1.8 · **Depends on**: `P1-WEB-001`, `P1-ORC-005`, `P1-AI-001`, `P1-AI-002`
- **Maps to SDD**: §11.2, §13.1, `REQ-026`, `REQ-028`
- **Files / Scope**: `deploy/helm/wasp/`, `deploy/compose/otel/collector.yaml`, `deploy/compose/grafana/{provisioning,dashboards}/*`, `compose.yaml` (`observability` & `sandbox` profiles)
- **Implementation Spec**:
  - Author base umbrella Helm chart (`charts/wasp-lib/` + subcharts for all Phase 1 services) passing `helm lint` and Pod Security `restricted`.
  - Wire `observability` Compose profile (OTel Collector, Prometheus/Mimir, Loki, Tempo, Grafana) with 6 provisioned dashboards covering every mandatory SDD §13.1 metric.
- **Verification & Acceptance Criteria**:
  - `helm lint deploy/helm/wasp` & `helm template` pass; `just up observability` + running a sample workflow produces linked traces in Tempo (across HITL pause) and non-zero metrics in Prometheus with zero secret strings in Loki.

#### `P1-OPS-002` — Phase 1 End-to-End Test Suites (Journeys 1 & 2, API + Playwright + Axe)

- **Wave**: 1.8 · **Depends on**: `P1-WEB-004`, `P1-WEB-005`, `P1-WEB-006`, `P1-WEB-007`, `P1-OPS-001`
- **Maps to SDD**: §3.2 Journeys 1 & 2, `REQ-001`..`REQ-014`, `REQ-016`, `REQ-019`..`REQ-021`, `REQ-023`, `REQ-028`
- **Files / Scope**: `tests/e2e/{test_journey1_refund_saga.py,test_journey2_cobuilder.py}`, `apps/web/e2e/{journey1.spec.ts,journey2.spec.ts,a11y.spec.ts}`, `.github/workflows/e2e.yml`
- **Implementation Spec**:
  - Automate **Journey 1** end-to-end (Stripe HMAC webhook → parallel Postgres + NetSuite read → NetSuite credit hold → 0-compute HITL suspension → Finance edit & approve → downstream 422 → LIFO `release_credit_hold` → Slack notification → Visual Inspector inspection).
  - Automate **Journey 2** end-to-end (Co-Builder prompt → scoped Clearbit rate-limit edit → sandbox dry-run detecting Jira enum error + 1-click auto-fix → 4-way diff acceptance → publish).
  - Run `@axe-core/playwright` WCAG 2.2 AA scan across every Phase 1 page.
- **Verification & Acceptance Criteria**:
  - Both journeys and all axe-core checks pass deterministically against `docker compose --profile core up`.

#### `P1-OPS-003` — Phase 1 Chaos Kill-Recovery & 1,000 Steps/Sec Load Exit Gate

- **Wave**: 1.8 · **Depends on**: `P1-OPS-002`, `P1-AI-005`
- **Maps to SDD**: §13.3, §13.4, §14.1 (Phase 1 Exit Criteria)
- **Files / Scope**: `tests/chaos/{test_worker_sigkill.py,test_saga_chaos.py}`, `tests/load/{k6_gateway.js,temporal_1k_bench.py}`, `.github/workflows/chaos-nightly.yml`
- **Implementation Spec**:
  - Inject random `docker kill -s SIGKILL` against `orchestrator-worker` and `connector-worker` mid-step during 100 concurrent saga workflows; verify zero duplicate external side effects (via mock server idempotency ledger) and 100% LIFO saga consistency.
  - Run sustained 1,000 steps/sec load harness measuring p95 step transition overhead.
- **Verification & Acceptance Criteria**:
  - **Phase 1 Exit Gate**: 100% pass rate on chaos kill-recovery and LIFO saga suites; ≥95% valid IR compilation on `tools/cobuilder-bench`; p95 step transition overhead **<50 ms** at **1,000 steps/sec**; `compose.yaml --profile core` stays ≤7.8 GB RAM.

---

## 15. Delivery Backlog — Phase 2 (Enterprise Governance, GitOps & Governed RAG)

**Goal**: Deliver full enterprise readiness (SDD §14.1 Phase 2) at equal engineering rigor: SAML 2.0/OIDC brokering, SCIM 2.0 (RFC 9865 cursor pagination), 5-role RBAC/ABAC OPA matrix, WORM hash-chained audit logs, fail-closed Presidio+regex PII redaction & reversible tokenization, real-time FinOps budget circuit breakers, workflow-native bounded multi-agent nodes (`agent.supervisor` / `agent.parallel_specialists`), permission-aware hybrid RAG across all 4 vector adapters (`pgvector`, `Qdrant`, `Pinecone`, `Weaviate`), bidirectional GitOps with signed immutable Dev→Staging→Prod promotion & <5 s rollback, Schema-Driven Auto-UI intake/approval views, pluggable cloud/Kafka adapters, tenant DLQ batch replay, and Hybrid BYOC outbound-only mTLS tunnel (`data-plane-agent`).

### Wave 2.1 — Enterprise SSO, SCIM 2.0, Fine-Grained ABAC & WORM Audit

#### `P2-IAM-001` — Enterprise SAML 2.0 & OIDC IdP Brokering Automation (`iam` + Keycloak)

- **Wave**: 2.1 · **Depends on**: `P1-CTL-001`, `P1-CTL-004`
- **Maps to SDD**: §12.2, `REQ-029`, `ADR-009`
- **Files / Scope**: `services/iam/src/wasp_iam/adapters/keycloak_admin.py`, `services/iam/src/wasp_iam/application/idp_service.py`, `services/iam/migrations/`
- **Implementation Spec**:
  - Gate enterprise IdP brokering behind `entitlements.require_feature("enterprise_sso")`.
  - Implement `ConfigureIdp` RPC configuring per-tenant SAML 2.0 / OIDC Identity Providers in Keycloak (Okta, Microsoft Entra ID, Ping Identity) linked to the tenant's Keycloak Organization via domain routing.
  - Support `enforce_sso_only = true` per tenant, hard-disabling local password login for members of that organization.
- **Verification & Acceptance Criteria**:
  - Integration test against Keycloak container creates an org-scoped OIDC broker, verifies local password login is blocked when `enforce_sso_only=true`, and logs an immutable audit event.

#### `P2-IAM-002` — SCIM 2.0 Server with RFC 9865 Cursor Pagination

- **Wave**: 2.1 · **Depends on**: `P2-IAM-001`, `P1-CTL-005`
- **Maps to SDD**: §6.1, §12.2, `REQ-029`
- **Files / Scope**: `services/iam/src/wasp_iam/api/scim.py`, `services/iam/src/wasp_iam/application/scim_service.py`, `services/api-gateway/src/wasp_api_gateway/routers/scim.py`
- **Implementation Spec**:
  - Implement SCIM 2.0 (`RFC 7643`/`7644`) endpoints (`/api/v1/scim/v2/{Users,Groups,ServiceProviderConfig,Schemas,ResourceTypes}`) plus **RFC 9865 cursor-based pagination** (`cursor`, `count`, `nextCursor`, `previousCursor`) authenticated via per-tenant hashed SCIM bearer tokens.
  - Provision/update/deprovision users & group memberships into Keycloak Admin API; on `active: false` or `DELETE`, immediately revoke Keycloak refresh sessions and emit `dev.wasp.iam.principal.changed.v1` to bust `api-gateway` caches within <2 s.
- **Verification & Acceptance Criteria**:
  - SCIM compliance suite verifies CRUD on Users/Groups, RFC 9865 cursor pagination across >200 users with zero skips/duplicates, and immediate session invalidation upon deprovisioning.

#### `P2-IAM-003` — Full 5-Role RBAC/ABAC OPA Rego v1 Policy Suite

- **Wave**: 2.1 · **Depends on**: `P1-CTL-001`
- **Maps to SDD**: §12.2, `REQ-029`
- **Files / Scope**: `services/iam/policies/{rbac_matrix,abac_env,locked_code,egress,hitl}.rego`, `services/iam/tests/unit/test_opa_policies.py`
- **Implementation Spec**:
  - Encode the complete SDD §12.2 5-role permission matrix (`Org Admin`, `Platform Eng`, `Automation Builder`, `HITL Reviewer`, `Security Auditor`) in Rego v1.
  - Enforce ABAC constraints: `Automation Builder` read-only on `locked: true` `code.*` & `task.oci` nodes and PR-request-only for Staging→Prod; `Platform Eng` & `Org Admin` only may approve/deploy Prod promotions; `HITL Reviewer` restricted strictly to tasks matching their SCIM `groups[]`; `Security Auditor` read-only + full audit log export.
- **Verification & Acceptance Criteria**:
  - `opa test services/iam/policies/` passes 100% coverage over an exhaustive 5 roles × 25 capability decision matrix.

#### `P2-IAM-004` — Policy-Gated Production Payload Masking & Break-Glass Audit

- **Wave**: 2.1 · **Depends on**: `P2-IAM-003`, `P1-ORC-005`
- **Maps to SDD**: §12.2 (RBAC Matrix), `REQ-029`
- **Files / Scope**: `services/run-service/src/wasp_run_service/application/masking.py`, `services/api-gateway/src/wasp_api_gateway/routers/runs.py`
- **Implementation Spec**:
  - For runs in `environment == "prod"`, mask step `payload_inline` and suppress `$wasp_ref` download links by default for `Platform Eng` and `Automation Builder` (preserving schema keys, sizes, and status metadata); restrict `HITL Reviewer` to `evidence_expr` projection only.
  - Support OPA-gated break-glass header `X-Wasp-Break-Glass-Reason` for authorized `Org Admin`/`Security Auditor`, recording a mandatory high-severity entry in `iam.audit_log` before returning unmasked payloads.
- **Verification & Acceptance Criteria**:
  - Integration tests prove prod payloads return masked for Builders/Platform Eng, unmasked only with policy-approved break-glass + reason, and every break-glass read writes a verified audit chain record.

#### `P2-IAM-005` — Tamper-Evident WORM Audit Anchoring, Cryptographic Erasure & SIEM Export

- **Wave**: 2.1 · **Depends on**: `P1-CTL-001`, `P1-CTL-002`
- **Maps to SDD**: §12.1, §12.5, `REQ-029`
- **Files / Scope**: `services/iam/src/wasp_iam/application/{audit_verifier,worm_anchor,siem_streamer,erasure}.py`
- **Implementation Spec**:
  - Run periodic hash-chain verifier scanning `iam.audit_log` partitions; any discontinuity raises `AUDIT_CHAIN_TAMPER_DETECTED` and dispatches critical SIEM/PagerDuty alert.
  - Anchor signed periodic Merkle/chain checkpoints to ObjectStorage Object Lock (Compliance Mode WORM) with configurable 1-year / 7-year retention tiers (`SDD §2.3`).
  - Implement `TriggerTenantErasure` destroying tenant CMEK/DEK via `secrets-broker.RotateTenantKek`/`destroy_tenant_kek` for GDPR cryptographic erasure, plus OTLP/webhook SIEM forwarders (Splunk HEC, Datadog Logs, Sentinel).
- **Verification & Acceptance Criteria**:
  - Integration test with MinIO Object Lock verifies WORM anchor immutability, verifies tampered row triggers `AUDIT_CHAIN_TAMPER_DETECTED`, and verifies destroyed tenant DEK renders existing encrypted Temporal blobs permanently undecryptable.

#### `P2-IAM-006` — Enterprise Governance Admin UI (`apps/web/app/(studio)/admin/*`)

- **Wave**: 2.1 · **Depends on**: `P1-WEB-001`, `P2-IAM-002`, `P2-IAM-005`
- **Maps to SDD**: §12.2, §12.5, `REQ-029`
- **Files / Scope**: `apps/web/app/(studio)/admin/{members,groups,roles,policies,audit,license}/page.tsx`, `apps/web/components/admin/*`
- **Implementation Spec**:
  - Build Admin views for SSO/IdP configuration, SCIM token rotation, member/group RBAC bindings, OPA policy simulator, tamper-evident audit log viewer with one-click chain verification & signed JSONL/CSV export, and offline Ed25519 license upload/entitlements status.
- **Verification & Acceptance Criteria**:
  - Playwright tests verify non-admin users receive 403/hidden nav, `Security Auditor` can verify & export audit chain, and uploading a signed license updates visible edition badges.

---

### Wave 2.2 — Pre-Call PII Guard, FinOps Budget Circuit Breakers & Bounded Multi-Agent Nodes

#### `P2-GOV-001` — Fail-Closed Pre-Call PII Guard (`model-router` + Presidio Compose `ai` Profile)

- **Wave**: 2.2 · **Depends on**: `P1-AI-002`
- **Maps to SDD**: §8.3, `REQ-018`, `RSK-002`
- **Files / Scope**: `compose.yaml` (`ai` profile: `presidio-analyzer`, `presidio-anonymizer`), `services/model-router/src/wasp_model_router/pii/{guard,regex_detectors}.py`
- **Implementation Spec**:
  - Combine Presidio Analyzer/Anonymizer REST calls with compiled deterministic regex/checksum detectors (credit card PAN + Luhn check, SSN, IBAN, phone, email, high-entropy API keys).
  - Run PII Guard before every external LLM provider call (bypassable only for explicitly marked internal VPC vLLM/Ollama policies when tenant policy permits).
  - Enforce **fail-closed** behavior (`pii_fail_closed=true` default for regulated profiles): if Presidio times out or is unreachable, abort locally with `EGRESS_BLOCKED_PII_GUARD_DOWN` without opening any outbound provider socket.
- **Verification & Acceptance Criteria**:
  - Integration tests against Presidio containers prove SSN, Luhn-valid PAN, email, and API keys are masked to `[REDACTED_<TYPE>]` prior to mock provider receipt; stopping Presidio container immediately returns `EGRESS_BLOCKED_PII_GUARD_DOWN` with 0 outbound provider calls.

#### `P2-GOV-002` — Scoped Reversible PII Tokenization & Trusted VPC Re-Hydration

- **Wave**: 2.2 · **Depends on**: `P2-GOV-001`, `P1-CTL-002`
- **Maps to SDD**: §8.3, `REQ-018`
- **Files / Scope**: `services/model-router/src/wasp_model_router/pii/token_vault.py`, `services/model-router/migrations/`
- **Implementation Spec**:
  - When `pii_mode == "reversible_scoped"`, replace detected entities with deterministic run-scoped tokens (`<PII_EMAIL_1>`, `<PII_NAME_2>`), encrypting `(token -> plaintext)` with the tenant DEK in `models.pii_token_vault` (plus Redis fast cache).
  - Expose `RehydrateTokens` RPC strictly allowlisted to trusted internal VPC nodes (`connector-worker`, `sandbox-service`) and consume `dev.wasp.runs.run.terminal.v1` to purge all per-run vault rows immediately on run exit (+ TTL safety sweep).
- **Verification & Acceptance Criteria**:
  - Integration test verifies external mock LLM sees only `<PII_EMAIL_1>`, internal VPC connector re-hydrates original email, and vault rows are purged within 5 s of run completion.

#### `P2-GOV-003` — Real-Time FinOps Budget Ledger & Hard Circuit Breakers

- **Wave**: 2.2 · **Depends on**: `P1-CTL-004`, `P1-AI-002`
- **Maps to SDD**: §8.5, `REQ-018`
- **Files / Scope**: `services/metering/src/wasp_metering/application/budget_ledger.py`, `services/model-router/src/wasp_model_router/application/budget_gate.py`
- **Implementation Spec**:
  - Estimate worst-case call cost (`prompt_tokens_counted + max_output_tokens`) against `models.rate_card` before dispatching LiteLLM calls.
  - Atomically reserve budget in Redis Lua + `metering.budget_policy` across 3 scopes (`run_id`, `workflow_id`, `tenant_id` daily/monthly rolling windows); reconcile reserved vs actual micro-USD cost on response.
  - If any hard-capped budget would be exceeded, reject locally with `BUDGET_EXCEEDED` **before** opening any outbound TCP connection.
- **Verification & Acceptance Criteria**:
  - Concurrency test firing 50 parallel calls against a \$0.10 cap allows only calls fitting the cap and rejects the remainder with `BUDGET_EXCEEDED` and 0 leaked provider requests.

#### `P2-GOV-004` — Workflow-Native Bounded Multi-Agent Nodes (`agent.supervisor` & `agent.parallel_specialists`)

- **Wave**: 2.2 · **Depends on**: `P1-ORC-004`, `P2-GOV-003`
- **Maps to SDD**: §8.2, `REQ-015`, `ADR-018`
- **Files / Scope**: `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/{agent_supervisor,agent_specialists}.py`, `services/orchestrator-worker/tests/unit/test_agents.py`
- **Implementation Spec**:
  - Implement `agent.supervisor` natively inside `WaspRunWorkflow` (§8.5): maintains JSON-Schema validated Shared Blackboard in Temporal workflow state, enforces compile-time `max_iterations` (`<= 25`), `max_tool_calls`, `max_step_cost_usd`, and `timeout_sec`, and routes cleanly to `bound_exceeded` edge with partial blackboard state on any limit hit.
  - Implement `agent.parallel_specialists` executing concurrent read-only specialist `model-router` activities and reducing via `schema_merge`, `majority_vote`, or `adjudicator_llm` validated against `output_schema`.
- **Verification & Acceptance Criteria**:
  - Deterministic workflow + `Replayer` tests prove mid-loop worker crash resumes from exact turn `i` without re-calling prior LLM/tool turns, and hitting `max_iterations` emits partial blackboard to `bound_exceeded`.

#### `P2-GOV-005` — Mutating/Destructive Tool Interception & EU AI Act Provenance Tagging

- **Wave**: 2.2 · **Depends on**: `P2-GOV-004`, `P1-CON-003`
- **Maps to SDD**: §8.2, §12.5 (EU AI Act Art. 50), `REQ-015`, `REQ-016`
- **Files / Scope**: `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/tool_interceptor.py`, `services/model-router/src/wasp_model_router/application/provenance.py`
- **Implementation Spec**:
  - Intercept every tool selected by `agent.supervisor` whose connector or MCP annotation declares `mutating: true` or `destructive: true`: require either a registered `compensation` wrapper or pause via an inline Temporal `hitl.approval` Update before invoking the tool Activity.
  - Tag every AI-synthesized output payload and audit provenance record with EU AI Act Art. 50 synthetic-content metadata (`model_id`, `provider`, `prompt_sha256`, `ir_version_hash`, `synthetic_generated: true`).
- **Verification & Acceptance Criteria**:
  - Workflow test proves an agent attempting an uncompensated `destructive: true` MCP tool automatically suspends in `HITL_SUSPENDED` and cannot execute until approved.

#### `P2-GOV-006` — Studio UI for Multi-Agent Nodes, PII Profiles & FinOps Budgets

- **Wave**: 2.2 · **Depends on**: `P1-WEB-003`, `P2-GOV-003`, `P2-GOV-004`
- **Maps to SDD**: §8.2, §8.3, §8.5, `REQ-015`, `REQ-018`
- **Files / Scope**: `apps/web/components/node-config/{AgentSupervisorConfig,ParallelSpecialistsConfig}.tsx`, `apps/web/app/(studio)/admin/budgets/page.tsx`, `apps/web/app/(studio)/usage/page.tsx`
- **Implementation Spec**:
  - Add visual config forms for `agent.supervisor` (blackboard JSON Schema editor, allowed tool allowlist, hard bounds sliders) and `agent.parallel_specialists`.
  - Build FinOps Budget management UI (per-tenant/workflow/run hard caps, live burn-rate chart) and interactive PII Redaction Profile tester calling `TestPiiRedaction`.
- **Verification & Acceptance Criteria**:
  - Vitest + Playwright tests configure a supervisor node with `max_iterations=5`, verify PII tester masks sample SSN/PAN live, and verify setting a tenant hard budget persists and displays burn status.

---

### Wave 2.3 — Permission-Aware RAG Pipeline & 4 ACL-Enforced Vector Adapters

#### `P2-RAG-001` — `services/retrieval-service` Scaffold & Mandatory `SecurityContext` Contract

- **Wave**: 2.3 · **Depends on**: `P1-FND-006`, `P1-CTL-001`, `P1-ORC-001`
- **Maps to SDD**: §8.4, `REQ-017`, `ADR-005`, `ADR-017`
- **Files / Scope**: `proto/wasp/retrieval/v1/retrieval.proto`, `services/retrieval-service/`, `services/retrieval-service/migrations/`, `libs/wasp-adapters/src/wasp_adapters/ports.py`
- **Implementation Spec**:
  - Scaffold `retrieval-service` (gRPC `:50066` + Temporal task queue `wasp-rag`).
  - Enforce architectural zero-post-filtering invariant: `HybridSearch` rejects any request lacking verified non-empty `tenant_id` and `principal_id` + `group_ids` (`ACL_CONTEXT_MISSING`), and startup/query calls verify ACL index readiness (`ACL_INDEX_MISSING`).
- **Verification & Acceptance Criteria**:
  - Unit & gRPC contract tests prove requests missing `SecurityContext` or `tenant_id` fail closed immediately before touching any `VectorStore` adapter.

#### `P2-RAG-002` — Two-Tier `DocumentParser` (`lean` + `docling-worker`), Chunker & Embedding Pipeline

- **Wave**: 2.3 · **Depends on**: `P2-RAG-001`, `P1-AI-002`
- **Maps to SDD**: §8.4, Journey 3, `REQ-017`, `ADR-017`
- **Files / Scope**: `services/retrieval-service/src/wasp_retrieval_service/ingestion/{parsers,chunker,embedder,pipeline}.py`, `services/docling-worker/` (optional `rag-ocr` image), `compose.yaml` (`rag` & `rag-ocr` profiles)
- **Implementation Spec**:
  - Implement `DocumentParser` port: (1) lean pure-Python default (`pypdf`, `python-docx`, `markdown-it-py`, `trafilatura` HTML, CSV/JSON) keeping `retrieval-service` image `< 300 MB`; (2) `DoclingRemoteParser` delegating complex PDF tables/scanned OCR to `docling-worker` (`rag-ocr` profile).
  - Read raw documents via `$wasp_ref` from `ObjectStorage`, compute `content_sha256` dedupe, perform structure-aware recursive chunking with overlap, generate dense embeddings via `model-router.CreateEmbeddings` + BM25/sparse lexical terms, and upsert chunks tagged with mandatory `(tenant_id, allowed_groups, classification_tier)`.
- **Verification & Acceptance Criteria**:
  - Image size check confirms `retrieval-service` <300 MB; integration test ingests PDF, DOCX, and Markdown blobs from MinIO and produces deterministic chunk counts + metadata.

#### `P2-RAG-003` — `pgvector` (`0.8.0+`) ACL Pre-Filtered Hybrid RRF Adapter

- **Wave**: 2.3 · **Depends on**: `P2-RAG-002`
- **Maps to SDD**: §8.4, `REQ-017`, `ADR-005`, `ADR-017`
- **Files / Scope**: `libs/wasp-adapters/src/wasp_adapters/vector_pgvector.py`, `services/retrieval-service/migrations/002_pgvector_chunks.py`
- **Implementation Spec**:
  - Create `retrieval.chunk_pgvector` with PostgreSQL RLS on `tenant_id`, HNSW cosine index on `embedding`, GIN index on `allowed_groups`, and GIN index on generated `tsvector` (`tsv`).
  - Inside `hybrid_search`, execute `SET LOCAL hnsw.iterative_scan = strict_order; SET LOCAL hnsw.max_scan_tuples = 20000;` so restrictive ACL filters (`allowed_groups && $groups`) never suffer recall collapse, fused with `tsvector` BM25/rank via SQL Reciprocal Rank Fusion (RRF).
- **Verification & Acceptance Criteria**:
  - Integration test against PostgreSQL 18 + `pgvector 0.8+` verifies `EXPLAIN` uses HNSW iterative scan + GIN ACL pre-filter, returns full `top_k` even at 1% ACL selectivity, and returns 0 unauthorized rows.

#### `P2-RAG-004` — `Qdrant` Strict-Mode ACL Pre-Filtered Hybrid RRF Adapter

- **Wave**: 2.3 · **Depends on**: `P2-RAG-002`
- **Maps to SDD**: §8.4, `REQ-017`, `ADR-005`, `ADR-017`
- **Files / Scope**: `libs/wasp-adapters/src/wasp_adapters/vector_qdrant.py`, `compose.yaml` (`rag` profile: `qdrant`)
- **Implementation Spec**:
  - Create collections with `strict_mode_config.enabled = true` and mandatory payload indexes on `tenant_id` (`is_tenant=true`) and `allowed_groups` (`keyword`) prior to HNSW build.
  - `verify_acl_indexes` checks payload index schema at startup and raises `ACL_INDEX_MISSING` if absent (never falls back to unindexed scan).
  - Execute Qdrant Query API prefetching dense + sparse BM25 vectors with mandatory `Filter(must=[tenant_id == X, allowed_groups in user_groups])` fused server-side via Qdrant `Fusion.RRF`.
- **Verification & Acceptance Criteria**:
  - Integration test against Qdrant testcontainer verifies strict-mode rejects unindexed collection with `ACL_INDEX_MISSING`, and indexed collection returns RRF hybrid results strictly scoped to caller groups.

#### `P2-RAG-005` — `Pinecone` (Serverless) & `Weaviate` ACL Pre-Filtered Hybrid Adapters

- **Wave**: 2.3 · **Depends on**: `P2-RAG-002`
- **Maps to SDD**: §8.4, `REQ-017`, `ADR-005`, `ADR-017`
- **Files / Scope**: `libs/wasp-adapters/src/wasp_adapters/{vector_pinecone,vector_weaviate}.py`, `libs/wasp-adapters/tests/contract/test_pinecone_weaviate.py`
- **Implementation Spec**:
  - **Pinecone**: Enforce physical tenant isolation (`namespace = str(tenant_id)`), sparse-dense hybrid query, and RBAC group-ID `$in` metadata filter with hard guard rejecting `len(group_ids) > 10_000` (SDD §8.4).
  - **Weaviate**: Enforce native multi-tenancy shards (`tenant = str(tenant_id)`), inverted-index roaring-bitmap allow-list pre-filtering configured with `acorn`/`pathseer` filter strategy, and native `hybrid` (BM25 + dense) query.
- **Verification & Acceptance Criteria**:
  - Contract tests (Pinecone mock + Weaviate container/contract) verify physical tenant isolation, `>10,000` group guard on Pinecone, and ACORN pre-filter configuration on Weaviate.

#### `P2-RAG-006` — RAG Workflow Nodes (`rag.ingest`, `rag.retrieve`) & Knowledge Sources UI

- **Wave**: 2.3 · **Depends on**: `P2-RAG-003`, `P2-RAG-004`, `P2-RAG-005`, `P1-WEB-003`
- **Maps to SDD**: §8.4, Journey 3, `REQ-017`
- **Files / Scope**: `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/run_workflow.py` (dispatch `rag.*` onto `wasp-rag`), `apps/web/app/(studio)/knowledge/page.tsx`, `apps/web/components/node-config/RagNodeConfig.tsx`
- **Implementation Spec**:
  - Wire `rag.ingest` and `rag.retrieve` activities into `WaspRunWorkflow`, automatically forwarding caller's verified `SecurityContext` into `rag.retrieve`.
  - Build Knowledge Sources UI to create collections (selecting backend `pgvector`/`qdrant`/`pinecone`/`weaviate`), inspect ACL index verification status, upload documents via presigned `$wasp_ref`, and test ACL-scoped retrieval as any group.
- **Verification & Acceptance Criteria**:
  - Playwright test creates a `pgvector` collection, ingests HR vs Legal documents, and verifies an `eng-india` query retrieves HR chunks only.

#### `P2-RAG-007` — Zero-Leakage Adversarial RAG Security Test Suite (Phase 2 Exit Gate)

- **Wave**: 2.3 · **Depends on**: `P2-RAG-006`
- **Maps to SDD**: §14.1 (Phase 2 Exit Criterion), `REQ-017`, `ADR-005`
- **Files / Scope**: `tests/security/test_rag_zero_leakage.py`
- **Implementation Spec**:
  - Run automated cross-tenant, cross-group, filter-injection, missing-index, and 0.5%-selectivity recall-collapse test matrices across all 4 adapters (`pgvector`, `Qdrant`, `Weaviate`, and `Pinecone` contract/sandbox).
- **Verification & Acceptance Criteria**:
  - **Zero** unauthorized document chunks leaked across 1,000 adversarial queries; 100% pass rate on `ACL_INDEX_MISSING` fail-closed checks and ≥90% recall at 0.5% ACL selectivity.

---

### Wave 2.4 — Bidirectional GitOps, CI Contract Testing & Immutable Promotion

#### `P2-GIT-001` — Deterministic Git Directory Serializer & `wasp-cli` Mock Test Runner

- **Wave**: 2.4 · **Depends on**: `P1-CTL-006`, `P1-IR-005`
- **Maps to SDD**: §12.4, `REQ-029`
- **Files / Scope**: `libs/wasp-ir/src/wasp_ir/git_layout.py`, `tools/wasp-cli/src/wasp_cli/{gitops_cmd,test_cmd}.py`
- **Implementation Spec**:
  - Implement bidirectional deterministic export/import for `workflows/<slug>/{workflow.ir.yaml, ui.layout.json, scripts/*.{py,ts,sql}, tests/*.mock.json}`.
  - Add `wasp test mock <workflow-dir>` executing recorded mock payload tests deterministically in CI without external network access, plus `wasp ir security-scan` checking egress allowlists, lockfiles, and zero hardcoded secrets.
- **Verification & Acceptance Criteria**:
  - Export → re-import → re-export produces byte-for-byte identical files and identical `ir_hash`; `wasp test mock` passes on Journey 1 & 2 fixtures.

#### `P2-GIT-002` — `services/gitops-sync` + `GitProvider` Port + GitHub Implementation

- **Wave**: 2.4 · **Depends on**: `P2-GIT-001`, `P1-CTL-002`, `P1-CTL-003`
- **Maps to SDD**: §6.1, §12.4, `REQ-029`
- **Files / Scope**: `proto/wasp/gitops/v1/gitops.proto`, `libs/wasp-adapters/src/wasp_adapters/git_github.py`, `services/gitops-sync/`, `services/gitops-sync/migrations/`
- **Implementation Spec**:
  - Implement `GitHubProvider` (GitHub App installation token / PAT via `secrets-broker`): `ExportToPr` creates a feature branch, commits deterministic layout, and opens a PR with 4-way safety diff in the PR description.
  - Handle inbound GitHub push/PR webhooks (verified HMAC-SHA256 via `event-ingress`), syncing commits back into `workflow-service` drafts or triggering CI artifact builds with `base_ir_hash` conflict detection.
- **Verification & Acceptance Criteria**:
  - Contract tests with recorded GitHub API fixtures verify branch/PR creation, webhook signature rejection on tampering, and clean round-trip sync.

#### `P2-GIT-003` — GitLab & Bitbucket `GitProvider` Adapters + Customer Workflow-Repo CI Templates

- **Wave**: 2.4 · **Depends on**: `P2-GIT-002`
- **Maps to SDD**: §6.1, §12.4, `REQ-029`
- **Files / Scope**: `libs/wasp-adapters/src/wasp_adapters/{git_gitlab,git_bitbucket}.py`, `tools/ci-templates/{github-actions.yml,gitlab-ci.yml}`
- **Implementation Spec**:
  - Implement `GitLabProvider` (MR creation + `X-Gitlab-Token` webhook verification) and `BitbucketProvider` (PR creation + HMAC webhook verification) behind the identical `GitProvider` port.
  - Ship ready-to-use customer CI templates running `wasp ir validate`, `wasp ir security-scan`, `wasp test mock`, and signed attestation upload.
- **Verification & Acceptance Criteria**:
  - Contract tests pass for GitLab & Bitbucket adapters; `actionlint` / GitLab CI schema check pass on both customer CI templates.

#### `P2-GIT-004` — Signed Immutable Workflow Release Bundles & CI Attestation Verification

- **Wave**: 2.4 · **Depends on**: `P2-GIT-002`, `P1-CTL-003`
- **Maps to SDD**: §12.4, `REQ-029`
- **Files / Scope**: `services/workflow-service/src/wasp_workflow_service/application/releases.py`, `services/workflow-service/migrations/`
- **Implementation Spec**:
  - Package published versions (canonical IR + locked script bytes + lockfiles) into immutable tarball artifacts in `ObjectStorage`, computing `sha256` content digest and signing with Cosign/Ed25519 attestation (`signature`, `attestation_json`).
  - Refuse promotion to `staging`/`prod` if bundle signature or CI mock-test attestation fails verification.
- **Verification & Acceptance Criteria**:
  - Integration test verifies tampered bundle artifact is rejected before promotion; valid signed bundle stores verifiable attestation metadata.

#### `P2-GIT-005` — Multi-Environment Promotion (`Dev → Staging → Prod`) & `<5 s` Instant Rollback

- **Wave**: 2.4 · **Depends on**: `P2-GIT-004`, `P2-IAM-003`
- **Maps to SDD**: §12.4, §12.6, `REQ-029`
- **Files / Scope**: `services/workflow-service/src/wasp_workflow_service/application/promotion.py`, `services/run-service/src/wasp_run_service/application/release_resolver.py`
- **Implementation Spec**:
  - Manage per-tenant environments (`dev`, `staging`, `prod`) storing environment-scoped `secret://` and connector target bindings applied to the **exact same immutable `ir_hash`**.
  - Implement `PromoteRelease` (OPA gated: `Platform Eng`/`Org Admin` required for Prod; validates all required secrets bound in target env) and `RollbackRelease` (atomic DB swap of `release_pointer` to `previous_version_id` + cache bust event in **<5 s**, leaving in-flight Temporal runs pinned to their start `ir_version_hash`).
- **Verification & Acceptance Criteria**:
  - Integration test promotes a signed bundle `Dev → Staging → Prod`, runs an in-flight workflow on v1, triggers rollback to v0 in <1 s, confirms new runs start on v0 while the in-flight v1 run completes undisturbed.

#### `P2-GIT-006` — Studio GitOps, Environments & Releases UI

- **Wave**: 2.4 · **Depends on**: `P2-GIT-005`, `P1-WEB-004`
- **Maps to SDD**: §12.4, §12.6, `REQ-029`
- **Files / Scope**: `apps/web/app/(studio)/{environments/page.tsx,releases/page.tsx,admin/git/page.tsx}`, `apps/web/components/gitops/*`
- **Implementation Spec**:
  - Build `[Create Pull Request]` modal from Studio/Co-Builder, Git repository binding admin page, Environment secret/connector binding matrix, and Releases dashboard showing signed hashes, CI check badges, `[Promote]`, and one-click `[Instant Rollback]` with confirmation modal.
- **Verification & Acceptance Criteria**:
  - Playwright test binds a mock GitHub repo, opens a PR from Studio, promotes a signed release Dev→Staging→Prod, and executes instant rollback.

---

### Wave 2.5 — Schema-Driven Auto-UI Intake Forms & Enterprise HITL Queues

#### `P2-AUI-001` — Custom `shadcn/ui` RJSF Schema-Driven Form Engine

- **Wave**: 2.5 · **Depends on**: `P1-WEB-001`
- **Maps to SDD**: §10.4, `REQ-006`
- **Files / Scope**: `apps/web/components/autoui/{ShadcnRjsfForm,PresignedFileWidget,FallbackJsonWidget,widgets/*}.tsx`
- **Implementation Spec**:
  - Build reusable RJSF (`@rjsf/core` + `@rjsf/validator-ajv8`) theme using `shadcn/ui` controls for Draft 2020-12 JSON Schema (strings, numbers/ranges, booleans, enums, nested objects/arrays, date-time, `format: "wasp-artifact"` → `PresignedFileWidget` uploading directly to `ObjectStorage` and emitting `$wasp_ref`).
  - Detect unsupported custom JSON Schema keywords (e.g., complex `patternProperties`, arbitrary `allOf`/`not` combinators) and degrade gracefully to `FallbackJsonWidget` (Monaco editor + live AJV schema error banner per `REQ-006`).
- **Verification & Acceptance Criteria**:
  - Vitest + Testing Library verify standard fields, presigned file upload `$wasp_ref` output, and graceful degradation to Monaco JSON textarea on unsupported schema keywords.

#### `P2-AUI-002` — Published Auto-UI Intake Forms (`(public)/forms/[formSlug]` & RBAC Internal)

- **Wave**: 2.5 · **Depends on**: `P2-AUI-001`, `P1-ORC-005`
- **Maps to SDD**: §10.4, Journey 3, `REQ-006`
- **Files / Scope**: `apps/web/app/(public)/forms/[formSlug]/page.tsx`, `apps/web/app/(studio)/forms/[formSlug]/page.tsx`, `services/api-gateway/src/wasp_api_gateway/routers/forms.py`
- **Implementation Spec**:
  - Auto-publish intake forms from any published workflow's `inputs_schema` with zero frontend code; enforce RBAC group access when `require_auth: true` (resolving caller's Keycloak OIDC/SCIM groups into the workflow's `SecurityContext` for Journey 3 RAG queries!).
  - Display live SSE run progress and structured `outputs_schema` response (e.g., cited RAG answer) upon completion.
- **Verification & Acceptance Criteria**:
  - Playwright test publishes a workflow with JSON Schema inputs, opens `/forms/<slug>`, submits validated form data, and views live completion output; unauthorized user receives `403`.

#### `P2-AUI-003` — Enterprise HITL Review Queue & Side-by-Side Evidence/Edit Workspace

- **Wave**: 2.5 · **Depends on**: `P2-AUI-001`, `P2-IAM-004`
- **Maps to SDD**: §10.4, `REQ-006`, `REQ-016`
- **Files / Scope**: `apps/web/app/(studio)/approvals/{page.tsx,[taskId]/page.tsx}`, `apps/web/components/autoui/EvidencePanel.tsx`
- **Implementation Spec**:
  - Upgrade Phase 1 HITL inbox to enterprise queue with SCIM group filtering, SLA countdown badges, side-by-side read-only evidence viewer (with `$wasp_ref` previews), `ShadcnRjsfForm` strictly constrained to `hitl.approval.editable_fields`, mandatory reviewer rationale, and signed cryptographic attribution display.
- **Verification & Acceptance Criteria**:
  - Playwright test confirms fields outside `editable_fields` are non-editable in UI and rejected by backend if tampered, and rationale + actor JWT `sub` appear in `iam.audit_log`.

#### `P2-AUI-004` — Parameterized Operator Run Launcher & Dry-Run Modal

- **Wave**: 2.5 · **Depends on**: `P2-AUI-001`, `P1-WEB-002`
- **Maps to SDD**: §10.4, `REQ-006`
- **Files / Scope**: `apps/web/components/autoui/RunLauncherDialog.tsx`
- **Implementation Spec**:
  - Render dynamic launch modal from `Workflow.inputs_schema` supporting environment selection (`dev`/`staging`/`prod`), dry-run toggle, static cost estimate badge, and saved input presets.
- **Verification & Acceptance Criteria**:
  - Component tests verify schema validation prevents launch on missing required fields and displays estimated min/max USD cost.

---

### Wave 2.6 — Pluggable Enterprise Adapters, Kafka Bus, Traffic Shaping, DLQ & BYOC Tunnel

#### `P2-INF-001` — Pluggable Cloud Storage & Secret Vault Adapters (`libs/wasp-adapters`)

- **Wave**: 2.6 · **Depends on**: `P1-FND-005`
- **Maps to SDD**: §11.1, `REQ-027`
- **Files / Scope**: `libs/wasp-adapters/src/wasp_adapters/{storage_gcs,storage_azure,vault_hashicorp,vault_aws_kms,vault_gcp_kms,vault_azure_kv,vault_k8s}.py`
- **Implementation Spec**:
  - Implement `GCSObjectStorage`, `AzureBlobObjectStorage`, `HashiCorpVaultSecretVault`, `AwsKmsSecretsAdapter`, `GcpKmsSecretsAdapter`, `AzureKeyVaultAdapter`, and `KubernetesSecretsAdapter` conforming 1:1 to `ObjectStorage` / `SecretVault` protocols (§6.9) with `/readyz` fail-fast health checks.
  - Ensure switching `WASP_STORAGE_BACKEND` or `WASP_VAULT_BACKEND` requires zero workflow IR edits.
- **Verification & Acceptance Criteria**:
  - Contract tests (Azurite, fake-gcs-server, moto, Vault container) pass identical adapter conformance suite; simulated adapter outage fails `/readyz` (`503`).

#### `P2-INF-002` — Apache Kafka (`aiokafka`) `EventBus` Adapter & Compose `scale` Profile

- **Wave**: 2.6 · **Depends on**: `P1-FND-005`, `P1-FND-007`
- **Maps to SDD**: §7.5, §11.1, `REQ-022`, `REQ-027`, `ADR-011`
- **Files / Scope**: `libs/wasp-adapters/src/wasp_adapters/bus_kafka.py`, `compose.yaml` (`scale` profile: Kafka KRaft)
- **Implementation Spec**:
  - Implement `KafkaEventBus` partitioning messages by `tenant_id` key, supporting mTLS/SASL auth, manual offset commit after inbox transaction commit, and poison-message DLQ topic forwarding.
- **Verification & Acceptance Criteria**:
  - Integration test against Kafka KRaft testcontainer passes identical `EventBus` conformance suite as Redis Streams; flipping `WASP_EVENTBUS_BACKEND=kafka` works with zero service code changes.

#### `P2-INF-003` — Tenant-Isolated Dead-Letter Queue (DLQ) & Rate-Limited Batch Replay

- **Wave**: 2.6 · **Depends on**: `P1-ORC-005`, `P1-WEB-006`
- **Maps to SDD**: §7.5, `REQ-022`, `REQ-028`
- **Files / Scope**: `services/run-service/src/wasp_run_service/application/dlq_service.py`, `services/run-service/migrations/`, `apps/web/app/(studio)/dlq/page.tsx`
- **Implementation Spec**:
  - Route terminal step/compensation failures and poison events into tenant-isolated `runs.dlq_item` capturing error classification, scrubbed stack trace, and `$wasp_ref` input snapshot.
  - Implement `ListDlq` (filter by `error_code`, `node_id`, `workflow_id`, time window) and `ReplayDlqBatch` (rate-limited replay with configurable RPS ceiling so recovering from downstream outages doesn't cause a thundering herd) + Studio DLQ management UI.
- **Verification & Acceptance Criteria**:
  - Integration test injects 50 failed runs into DLQ, fixes downstream mock, replays batch capped at 10 req/sec, and confirms all 50 recover cleanly with RLS isolating tenants.

#### `P2-INF-004` — Multi-Tenant Traffic Shaping & Noisy-Neighbor Fairness Proof

- **Wave**: 2.6 · **Depends on**: `P1-ORC-005`, `P1-ORC-006`
- **Maps to SDD**: §7.5, `REQ-022`
- **Files / Scope**: `services/event-ingress/src/wasp_event_ingress/application/burst_buffer.py`, `services/run-service/src/wasp_run_service/application/admission.py`, `tests/load/test_noisy_neighbor.py`
- **Implementation Spec**:
  - Enforce per-tenant active-run concurrency caps and inbound burst buffering in `event-ingress` / `run-service`, mapped to Temporal `Priority(fairness_key=str(tenant_id), fairness_weight=tier_weight)`.
  - Build automated noisy-neighbor test: Tenant A submits 10,000 burst runs while Tenant B submits steady runs.
- **Verification & Acceptance Criteria**:
  - Tenant B's p95 step dispatch latency remains within SLO (<100 ms) despite Tenant A's 10,000-run burst (`REQ-022`).

#### `P2-INF-005` — Hybrid BYOC Outbound-Only mTLS Tunnel (`services/data-plane-agent`) & Helm Split

- **Wave**: 2.6 · **Depends on**: `P2-GIT-005`, `P1-OPS-001`
- **Maps to SDD**: §6.1, §6.4, §11.2, `REQ-026`
- **Files / Scope**: `proto/wasp/dataplane/v1/tunnel.proto`, `services/data-plane-agent/`, `deploy/helm/wasp/{values-byoc-control.yaml,values-byoc-dataplane.yaml}`, `apps/web/app/(studio)/admin/data-planes/page.tsx`
- **Implementation Spec**:
  - Build `data-plane-agent` deployed inside Customer VPC initiating an **outbound-only** mTLS (SPIFFE/SPIRE short-lived X.509) gRPC bidirectional stream to Managed Control Plane (`DataPlaneTunnelService.ConnectTunnel`).
  - Tunnel carries **only** signed immutable IR bundles, release pointers, heartbeats, and aggregate status counters—zero raw payloads, database rows, or secrets ever traverse it; Inspector fetches raw payloads directly from VPC proxy URL.
  - Ship split Helm values (`values-byoc-control.yaml` / `values-byoc-dataplane.yaml`) and Admin Data Planes health UI.
- **Verification & Acceptance Criteria**:
  - Integration test boots Control Plane and VPC Data Plane on isolated Docker networks with zero inbound ports into VPC; verifies IR bundle syncs outbound-only and executes locally inside VPC.

---

### Wave 2.7 — Phase 2 Security Audit, E2E Journeys & Compliance Readiness Gate

#### `P2-VER-001` — Journey 3 (ACL RAG + PII + FinOps) & GitOps Promotion E2E Suites

- **Wave**: 2.7 · **Depends on**: `P2-RAG-007`, `P2-GOV-006`, `P2-GIT-006`, `P2-AUI-003`
- **Maps to SDD**: §3.2 Journey 3, §12.4
- **Files / Scope**: `tests/e2e/{test_journey3_rag_pii.py,test_gitops_promotion.py}`, `apps/web/e2e/{journey3.spec.ts,gitops.spec.ts}`
- **Implementation Spec**:
  - Automate **Journey 3** end-to-end: SharePoint/S3 mock ingest → ACL vector index (`pgvector` + `Qdrant`) → Auto-UI OIDC employee query → mandatory pre-filtered hybrid search (unauthorized Legal docs excluded) → Presidio PII redaction → cited JSON response within FinOps budget.
  - Automate **GitOps Promotion** E2E: Studio → PR → CI mock test attestation → Dev→Staging→Prod → <5 s rollback.
- **Verification & Acceptance Criteria**:
  - Both E2E suites pass deterministically in GitHub Actions against `compose.yaml --profile full`.

#### `P2-VER-002` — BYOC Zero-Payload-Leakage Verification Suite

- **Wave**: 2.7 · **Depends on**: `P2-INF-005`
- **Maps to SDD**: §6.4
- **Files / Scope**: `tests/security/test_byoc_zero_payload_leak.py`
- **Implementation Spec**:
  - Run sentinel-canary payloads and secrets through a BYOC workflow while capturing every protobuf frame crossing `ConnectTunnel`; assert zero canary strings appear in any Control Plane message, log, or database table.
- **Verification & Acceptance Criteria**:
  - 0 canary leaks across 100% of captured tunnel frames and Control Plane storage tables.

#### `P2-VER-003` — Automated Penetration & Exhaustive Security Verification Suite

- **Wave**: 2.7 · **Depends on**: `P2-IAM-006`, `P2-GOV-005`, `P2-INF-003`
- **Maps to SDD**: §14.1 (Phase 2 Exit Criterion), §12.1–§12.5
- **Files / Scope**: `tests/security/{test_rbac_matrix_e2e.py,test_ssrf_bypass.py,test_scim_fuzz.py,test_dev_login_disabled_in_prod.py,zap_baseline.yaml}`
- **Implementation Spec**:
  - Execute OWASP ZAP baseline/API scan against `apps/web` + `api-gateway`, exhaustive 5-role × endpoint RBAC/ABAC checks, SSRF bypass probes (IPv6-mapped IPv4, DNS rebinding, redirect chains), SCIM input fuzzing, non-dev `/dev-login` kill-switch verification (`ADR-020`), and audit hash-chain tamper injection.
- **Verification & Acceptance Criteria**:
  - Zero Critical or High security findings; 100% pass rate across all security suites.

#### `P2-VER-004` — Compliance Control Evidence Generator & Phase 2 Exit Sign-Off

- **Wave**: 2.7 · **Depends on**: `P2-VER-001`, `P2-VER-002`, `P2-VER-003`
- **Maps to SDD**: §12.5, §14.1 (Phase 2 Exit Criteria)
- **Files / Scope**: `tools/wasp-cli/src/wasp_cli/compliance_cmd.py`, `docs/runbooks/compliance-evidence.md`
- **Implementation Spec**:
  - Implement `wasp compliance export-evidence` collecting signed audit-chain status, RLS verification report, OPA policy bundle digest, WORM anchor receipts, and EU AI Act Art. 50 provenance report for SOC 2 Type II / GDPR / HIPAA readiness.
- **Verification & Acceptance Criteria**:
  - **Phase 2 Exit Gate**: Zero critical/high pen-test findings; verified zero unauthorized document leakage across all 4 vector adapters; SOC 2 Type II technical control evidence pack generated and passing.

---

## 16. Delivery Backlog — Phase 3 (Scale, Air-Gapped & Polyglot Data DAGs)

**Goal**: Deliver hyperscale durability, hardware microVM isolation, polyglot compute, pass-by-reference batch DAGs, and zero-egress air-gapped regulated deployments (SDD §14.1 Phase 3) at identical task-level engineering detail: Firecracker microVM <150 ms snapshot pools, Polyglot OCI Task Runners & external GPU/on-prem `wasp-worker` pools, high-cardinality pass-by-reference batch DAGs with partition backfills, shard-selective replay & OpenLineage, signed offline air-gapped bundles, HSM/KMIP & FIPS build profiles, local GPU vLLM/Ollama reference stacks, KEDA autoscaling, 50,000 steps/sec scaling architecture, and multi-region PITR/DR automation.

### Wave 3.1 — Firecracker MicroVM Sandbox Runtime & Pre-Warmed Snapshot Pool

#### `P3-SBX-001` — Firecracker MicroVM `SandboxRuntime` Backend & KVM Capability Fallback

- **Wave**: 3.1 · **Depends on**: `P1-AI-001`
- **Maps to SDD**: §9.1, `REQ-023`, `ADR-002`, `ADR-012`
- **Files / Scope**: `services/sandbox-service/src/wasp_sandbox_service/runtimes/firecracker.py`, `sandbox-images/firecracker/{kernel.config,build_rootfs.sh,guest_agent.py}`
- **Implementation Spec**:
  - Implement `FirecrackerRuntime` adhering to `SandboxRuntime` port: probe `/dev/kvm` at startup, activating Firecracker when KVM is available and falling back seamlessly to `GVisorRuntime` (`runsc`) on managed K8s nodes lacking KVM.
  - Build minimal hardened Linux guest kernel + read-only ext4/squashfs rootfs images for Python 3.15 and Deno carrying a lightweight vsock `guest_agent.py` runner.
- **Verification & Acceptance Criteria**:
  - Linux KVM CI runner executes Python 3.15 & Deno nodes inside dedicated Firecracker guest kernels; non-KVM node logs automatic fallback to `gvisor` and passes identical conformance tests.

#### `P3-SBX-002` — Pre-Warmed MicroVM Memory Snapshot Pool (`<150 ms` Restore, Zero Cross-Tenant Reuse)

- **Wave**: 3.1 · **Depends on**: `P3-SBX-001`
- **Maps to SDD**: §9.1, §12.1, §13.3, `REQ-023`
- **Files / Scope**: `services/sandbox-service/src/wasp_sandbox_service/runtimes/snapshot_pool.py`
- **Implementation Spec**:
  - Pre-boot clean template microVMs for Python 3.15 and Deno, snapshot memory + CPU state (`vmstate` + `mem` file), and restore fresh ephemeral clones on demand in **<150 ms p95**.
  - On restore, re-seed guest `/dev/urandom` entropy & clock via vsock handshake, mount ephemeral copy-on-write scratchfs, and **hard-destroy** the microVM process immediately upon step exit—guaranteeing zero cross-tenant VM reuse (`SDD §12.1`).
- **Verification & Acceptance Criteria**:
  - Telemetry benchmark records `wasp_sandbox_cold_start_ms{runtime="firecracker"}` p95 **<150 ms** across 500 executions; entropy uniqueness test confirms distinct PRNG outputs across clones; post-exit process table confirms 0 lingering VMs.

#### `P3-SBX-003` — Content-Addressed SquashFS Dependency Layer Builder

- **Wave**: 3.1 · **Depends on**: `P3-SBX-002`
- **Maps to SDD**: §9.1, `REQ-023`
- **Files / Scope**: `services/sandbox-service/src/wasp_sandbox_service/layers/squashfs_builder.py`
- **Implementation Spec**:
  - Compile `uv.lock` (Python) and `deno.lock` (TypeScript) into immutable read-only `.sqsh` block devices keyed by `sha256(runtime_version + lockfile)`, cached on local NVMe and backed by `ObjectStorage`.
  - Attach `.sqsh` as a read-only secondary `virtio-blk` drive during microVM restore in <5 ms; evict LRU layers on worker NVMe pressure.
- **Verification & Acceptance Criteria**:
  - Cold lockfile builds once and caches to MinIO/NVMe; 10 subsequent runs mount the `.sqsh` layer in <10 ms with zero package downloads.

#### `P3-SBX-004` — Per-MicroVM Tap/Vsock Isolation & Transparent Egress Proxy

- **Wave**: 3.1 · **Depends on**: `P3-SBX-002`
- **Maps to SDD**: §9.1, `REQ-023`
- **Files / Scope**: `services/sandbox-service/src/wasp_sandbox_service/network/tap_manager.py`, `sandbox-images/egress-proxy/envoy.yaml`
- **Implementation Spec**:
  - Allocate ephemeral per-microVM `tap` + `nftables` namespace rules permitting **only** traffic routed through the per-tenant transparent Envoy egress proxy; drop all direct LAN/RFC1918/link-local/`169.254.169.254` packets at the host bridge level.
  - Stream typed JSON inputs/outputs and `$wasp_ref` tokens exclusively over `virtio-vsock`.
- **Verification & Acceptance Criteria**:
  - MicroVM test attempting direct TCP/UDP to host IP, `169.254.169.254`, and non-allowlisted domain is dropped 100%; allowlisted HTTPS domain succeeds through Envoy proxy.

#### `P3-SBX-005` — Adversarial Sandbox Escape & Resource Bomb Suite

- **Wave**: 3.1 · **Depends on**: `P3-SBX-004`
- **Maps to SDD**: §9.1, `REQ-023`
- **Files / Scope**: `tests/security/test_sandbox_escape.py`
- **Implementation Spec**:
  - Run adversarial payloads across both Firecracker and gVisor runtimes: fork bomb (`os.fork` loop), memory allocation bomb, wall-clock spin loop, `/proc`/`/sys`/host-mount escape attempts, high-resolution Spectre timer jitter check, and cloud metadata SSRF.
- **Verification & Acceptance Criteria**:
  - 100% of attacks are contained, terminated cleanly with `SANDBOX_RESOURCE_EXCEEDED`, and cause zero latency or availability degradation to co-located tenant executions.

---

### Wave 3.2 — Polyglot OCI Task Runners & External GPU / On-Prem Worker Pools

#### `P3-TSK-001` — `services/task-runner` Scaffold & `proto/wasp/tasks/v1/tasks.proto`

- **Wave**: 3.2 · **Depends on**: `P1-FND-006`, `P1-IR-001`, `P1-ORC-001`
- **Maps to SDD**: §9.2, `REQ-024`
- **Files / Scope**: `proto/wasp/tasks/v1/tasks.proto`, `services/task-runner/`, `services/task-runner/migrations/`, `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/run_workflow.py`
- **Implementation Spec**:
  - Scaffold `task-runner` (gRPC `:50067` + dynamic Temporal task queues `wasp-tasks:<tag>`).
  - Enforce immutable `@sha256:` image digest policy (reject floating `:latest` tags in non-dev), tenant image-registry allowlists, and standardized `WASP_INPUT_MANIFEST_URI` / `WASP_OUTPUT_MANIFEST_URI` `$wasp_ref` IO contract.
  - Wire `task.oci` IR node dispatch inside `WaspRunWorkflow`.
- **Verification & Acceptance Criteria**:
  - Unit + contract tests reject unpinned `:latest` image tags in prod mode and validate input/output `$wasp_ref` manifests.

#### `P3-TSK-002` — Ephemeral Kubernetes Job Dispatcher (Workload Identity + 64 KB Stderr Capture)

- **Wave**: 3.2 · **Depends on**: `P3-TSK-001`, `P1-CTL-002`
- **Maps to SDD**: §9.2, `REQ-024`
- **Files / Scope**: `services/task-runner/src/wasp_task_runner/adapters/{k8s_jobs,docker_jobs}.py`
- **Implementation Spec**:
  - Dispatch `task.oci` nodes as ephemeral Kubernetes `batch/v1 Job`s (`RuntimeClass: gvisor` or `kata`), injecting short-lived OIDC Workload Identity ServiceAccount tokens, cgroup CPU/RAM/GPU requests, and presigned `$wasp_ref` input manifest mount.
  - Provide a Docker-API fallback dispatcher for Compose dev/CI testing.
  - On image pull failure or non-zero exit code, capture up to **64 KiB** scrubbed stderr tail into `tasks.oci_job` & workflow journal and classify retryable (`ImagePullBackOff` / eviction) vs terminal (`exit_code != 0`) failures.
- **Verification & Acceptance Criteria**:
  - Integration test (kind/Docker) executes a custom container reading a `$wasp_ref` input and writing a SHA-256 verified output artifact; failing container captures exact 64 KiB scrubbed stderr tail and respects IR retry policy.

#### `P3-TSK-003` — External Polling Worker Agent (`wasp-worker`) for GPU & On-Prem Pools

- **Wave**: 3.2 · **Depends on**: `P3-TSK-001`, `P2-INF-005`
- **Maps to SDD**: §9.2, `REQ-024`
- **Files / Scope**: `tools/wasp-cli/src/wasp_cli/worker_cmd.py`, `services/task-runner/src/wasp_task_runner/application/pool_registry.py`
- **Implementation Spec**:
  - Implement stateless `wasp worker run --queue-tag gpu-a100-onprem --endpoint ... --mtls-cert ...` daemon polling `task-runner` over outbound-only mTLS gRPC, sending lease heartbeats, executing assigned OCI tasks via local Docker/Podman rootless runtime (with optional `--gpus all` passthrough), and uploading verified `$wasp_ref` results.
  - Track active worker pools, GPU/CPU labels, and heartbeats in `tasks.worker_pool`.
- **Verification & Acceptance Criteria**:
  - Integration test runs `wasp worker run --queue-tag onprem-test` behind an outbound-only network, executes a `task.oci` workflow node on it, and verifies lease reclamation if the external worker is killed mid-task.

#### `P3-TSK-004` — Reference Polyglot Task Images (Rust Parquet Extractor, Go Fan-Out, Python DuckDB/ML)

- **Wave**: 3.2 · **Depends on**: `P3-TSK-002`
- **Maps to SDD**: §3.2 Journey 4, §9.2, `REQ-024`
- **Files / Scope**: `examples/polyglot-tasks/{rust-parquet-extractor,go-http-fanout,python-duckdb-agg}/`
- **Implementation Spec**:
  - Build three minimal, digest-pinned reference OCI task images (Rust Parquet shard extractor, Go parallel fetcher, Python DuckDB regional aggregator) adhering to the `WASP_INPUT_MANIFEST_URI` / `WASP_OUTPUT_MANIFEST_URI` contract, used directly in Journey 4 E2E testing.
- **Verification & Acceptance Criteria**:
  - All 3 images build multi-arch, pass `trivy` (0 CRITICAL), and execute via `task-runner` reading/writing Parquet shards on MinIO.

#### `P3-TSK-005` — Studio UI for `task.oci` Nodes & Worker Pool Fleet Monitor

- **Wave**: 3.2 · **Depends on**: `P3-TSK-003`, `P1-WEB-003`
- **Maps to SDD**: §9.2, `REQ-024`
- **Files / Scope**: `apps/web/components/node-config/OciTaskConfig.tsx`, `apps/web/app/(studio)/workers/page.tsx`
- **Implementation Spec**:
  - Add `task.oci` canvas node config drawer (image `@sha256:` validator, queue-tag selector populated from `ListWorkerPools`, CPU/RAM/GPU quotas, stderr tail viewer in Inspector) and Fleet Monitor page showing live external worker pools, heartbeats, active jobs, and drain controls.
- **Verification & Acceptance Criteria**:
  - Playwright test configures a `task.oci` node on canvas (verifying unpinned `:latest` shows validation error) and displays a live `wasp-worker` pool on `/workers`.

---

### Wave 3.3 — Pass-by-Reference Batch DAGs, Partition Backfills & OpenLineage

#### `P3-DAG-001` — High-Cardinality Dynamic `map.parallel` Engine (`<64 KB` Journal Ceiling)

- **Wave**: 3.3 · **Depends on**: `P1-ORC-004`, `P3-TSK-002`
- **Maps to SDD**: §9.3, §9.4, `REQ-025`
- **Files / Scope**: `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/batch_fanout.py`
- **Implementation Spec**:
  - Extend `map.parallel` to consume compact `$wasp_ref` shard manifests (e.g., 2 KB JSON listing 32–10,000 Parquet URIs), dispatching chunked Temporal Child Workflows bounded strictly by `max_concurrency` (sliding semaphore window) and streaming child output URIs into a single reduced `$wasp_ref` manifest.
  - Guarantee no `runs.run_step_event` row or Temporal event ever exceeds **64 KiB** regardless of dataset gigabytes.
- **Verification & Acceptance Criteria**:
  - Integration test fans out 500 shards with `max_concurrency=8`, verifies concurrency never exceeds 8, verifies all journal rows stay `< 64 KiB`, and verifies `continue_as_new` handles high shard counts cleanly.

#### `P3-DAG-002` — Logical Partition Registry & Rate-Limited Historical Backfill Engine

- **Wave**: 3.3 · **Depends on**: `P3-DAG-001`, `P1-ORC-005`, `P1-ORC-006`
- **Maps to SDD**: §9.3, Journey 4, `REQ-025`
- **Files / Scope**: `services/run-service/src/wasp_run_service/application/partitions.py`, `services/run-service/migrations/`
- **Implementation Spec**:
  - Track logical `partition_key` values (`daily: dt=YYYY-MM-DD`, `hourly`, custom keys) in `runs.partition_state(tenant_id, workflow_id, partition_key, latest_run_id, status)`.
  - Implement `LaunchBackfill(workflow_id, start_key, end_key, max_concurrent_partitions, overwrite_succeeded)` running a dedicated Temporal `BackfillCoordinatorWorkflow` that dispatches partition runs with rate limits and supports pause/resume/cancel.
- **Verification & Acceptance Criteria**:
  - Integration test runs a 7-day range backfill capped at 2 concurrent partitions, pauses mid-backfill, resumes, and records all 7 partition statuses accurately with RLS enforced.

#### `P3-DAG-003` — Shard-Selective Deterministic Replay (Journey 4 Failed Shard Recovery)

- **Wave**: 3.3 · **Depends on**: `P3-DAG-001`, `P1-ORC-005`
- **Maps to SDD**: §3.2 Journey 4, §13.2, `REQ-028`
- **Files / Scope**: `services/run-service/src/wasp_run_service/application/replay.py`, `services/orchestrator-worker/src/wasp_orchestrator_worker/workflows/batch_fanout.py`
- **Implementation Spec**:
  - Extend `ReplayFromStep` with `shard_indices: list[int]` (or `failed_shards_only: true`) and optional `target_ir_version_hash`.
  - Fork a child run that copies memoized `$wasp_ref` outputs for all succeeded shards (e.g., Shards 1–18 and 20–32) directly into the reducer manifest and re-executes **only** the failed shards (e.g., Shard 19) using the patched parser IR version, then proceeds to downstream warehouse load.
- **Verification & Acceptance Criteria**:
  - Integration test fails Shard 19 of 32, patches parser IR, triggers `ReplayFromStep(failed_shards_only=True)`, and proves Shards 1–18 & 20–32 have 0 activity re-executions while Shard 19 succeeds and reducer produces complete 32-shard output.

#### `P3-DAG-004` — OpenLineage 1.0 Dataset & Job Lineage Tracking

- **Wave**: 3.3 · **Depends on**: `P3-DAG-001`, `P1-CTL-003`
- **Maps to SDD**: §9.3, `REQ-025`
- **Files / Scope**: `libs/wasp-temporal/src/wasp_temporal/lineage.py`, `services/workflow-service/src/wasp_workflow_service/application/lineage_service.py`, `services/workflow-service/migrations/`
- **Implementation Spec**:
  - Automatically emit OpenLineage 1.0 `START`/`COMPLETE`/`FAIL` events whenever any node reads or writes a `$wasp_ref` dataset artifact (capturing input URIs, SHA-256 digests, schema facets, `ir_version_hash`, `partition_key`, and output URIs).
  - Persist lineage edges in `workflow.lineage_edge` for Studio exploration and optionally forward events via HTTP to external OpenLineage consumers (Marquez / DataHub).
- **Verification & Acceptance Criteria**:
  - Integration test verifies multi-stage bronze→silver→gold DAG writes complete upstream/downstream lineage graph and emits schema-valid OpenLineage 1.0 JSON to a mock Marquez receiver.

#### `P3-DAG-005` — Journal Checkpoint Compaction & Cold Archive Lifecycle (1-Yr / 7-Yr WORM)

- **Wave**: 3.3 · **Depends on**: `P1-ORC-005`, `P2-IAM-005`
- **Maps to SDD**: §2.3, §7.1, `RSK-003`
- **Files / Scope**: `services/run-service/src/wasp_run_service/application/archiver.py`
- **Implementation Spec**:
  - Implement scheduled partition lifecycle worker: export closed monthly `runs.run_step_event` partitions older than tenant hot retention (default 30 days) to Zstd-compressed Parquet in `ObjectStorage` (with WORM Object Lock when 7-year compliance tier is active), verify SHA-256 manifest, then `DROP TABLE` the archived partition atomically with zero vacuum bloat.
- **Verification & Acceptance Criteria**:
  - Integration test archives a closed monthly partition to MinIO Parquet, drops the Postgres partition cleanly, and verifies historical summary & Parquet inspection queries still succeed.

#### `P3-DAG-006` — Studio Batch DAG, Partition Heatmap & Dataset Lineage Graph UI

- **Wave**: 3.3 · **Depends on**: `P3-DAG-002`, `P3-DAG-003`, `P3-DAG-004`, `P1-WEB-006`
- **Maps to SDD**: §9.3, `REQ-025`, `REQ-028`
- **Files / Scope**: `apps/web/app/(studio)/{workflows/[workflowId]/partitions/page.tsx,lineage/page.tsx}`, `apps/web/components/inspector/ShardReplayPanel.tsx`
- **Implementation Spec**:
  - Build calendar/grid partition status heatmap with range Backfill launcher, shard-level Inspector table with one-click `[Replay Failed Shards Only]`, and interactive React Flow OpenLineage upstream/downstream dataset graph.
- **Verification & Acceptance Criteria**:
  - Playwright test opens partition heatmap, launches a 7-day backfill, clicks `[Replay Failed Shards Only]` on a partially failed run, and navigates the lineage graph from bronze to silver datasets.

---

### Wave 3.4 — Air-Gapped Regulated Edition, HSM/KMIP & Local GPU vLLM / Ollama Stack

#### `P3-AIR-001` — Offline Air-Gapped Bundle Builder & Registry Mirror CLI (`tools/airgap`)

- **Wave**: 3.4 · **Depends on**: `P1-OPS-001`, `P3-TSK-004`
- **Maps to SDD**: §2.2, §11.2, `REQ-026`
- **Files / Scope**: `tools/airgap/{bundler.py,mirror.py,verifier.py}`, `tools/wasp-cli/src/wasp_cli/airgap_cmd.py`, `deploy/helm/wasp/values-airgap.yaml`
- **Implementation Spec**:
  - Implement `wasp airgap bundle --version vX.Y.Z --out wasp-airgap.tar.zst` exporting an OCI image layout of all 18 WASP services + infra + sandbox images pinned strictly by `@sha256:` digest, offline Helm chart `.tgz`, OPA Rego bundle, Cosign offline verification material, and SBOMs.
  - Implement `wasp airgap mirror --bundle ... --registry harbor.internal` pushing all digests into a customer-internal Harbor/Artifactory registry and emitting rewritten `values-airgap.yaml`.
- **Verification & Acceptance Criteria**:
  - End-to-end test bundles all images, mirrors them into a local isolated Docker Registry v2 container, verifies every Cosign signature offline, and passes `helm template -f values-airgap.yaml` with zero unpinned tags.

#### `P3-AIR-002` — Zero-Egress Air-Gapped Boot Guard & Internal PKI Integration

- **Wave**: 3.4 · **Depends on**: `P3-AIR-001`, `P1-FND-003`
- **Maps to SDD**: §11.2, `REQ-026`
- **Files / Scope**: `libs/wasp-common/src/wasp_common/airgap.py`, `deploy/helm/wasp/charts/wasp-lib/templates/_pki.tpl`
- **Implementation Spec**:
  - When `WASP_AIRGAP_MODE=true`: (1) verify offline Ed25519 license includes `air_gapped` entitlement; (2) fail fast at startup if any configured container/OCI image lacks an immutable `@sha256:` digest; (3) hard-disable public cloud LLM endpoints, public OIDC discovery outside internal domains, and any external telemetry/update checks; (4) mount custom internal Root CA bundle into Python `SSL_CERT_FILE`, Node `NODE_EXTRA_CA_CERTS`, and Envoy/Temporal TLS contexts.
- **Verification & Acceptance Criteria**:
  - Unit + container tests verify booting with `WASP_AIRGAP_MODE=true` and an unpinned image tag or public OpenAI routing policy fails fast on startup (`AIRGAP_POLICY_VIOLATION`); internal CA TLS succeeds.

#### `P3-AIR-003` — Hardware HSM (PKCS#11) / KMIP `SecretVault` Adapter & FIPS Cryptographic Build Profile

- **Wave**: 3.4 · **Depends on**: `P2-INF-001`, `P1-FND-007`
- **Maps to SDD**: §2.2 (FIPS 140-3 notice), §11.2, `REQ-027`
- **Files / Scope**: `libs/wasp-adapters/src/wasp_adapters/vault_kmip.py`, `deploy/docker/python-base/Dockerfile.fips`, `docs/runbooks/fips-validation.md`
- **Implementation Spec**:
  - Implement `KmipSecretVault` adapter (plus OpenBao PKCS#11 HSM auto-unseal Helm templates) supporting hardware HSM / KMIP DEK wrap/unwrap via mTLS.
  - Create `Dockerfile.fips` linking OpenSSL 3.x FIPS provider (`OPENSSL_CONF` enforcing FIPS-approved algorithms only, blocking MD5/SHA-1 for signing) and ship an engineering validation test suite explicitly verifying the SDD §2.2 FIPS 140-3 engineering validation requirement (tested against SoftHSM2 / PyKMIP in CI).
- **Verification & Acceptance Criteria**:
  - Integration test against PyKMIP container wraps/unwraps tenant DEKs over mTLS; FIPS container test verifies `EVP_default_properties_is_fips_enabled() == 1` and non-FIPS ciphers are rejected.

#### `P3-AIR-004` — Local GPU Reference Stack (vLLM `xgrammar` + Ollama) & Air-Gapped Policies

- **Wave**: 3.4 · **Depends on**: `P1-AI-002`, `P2-RAG-002`
- **Maps to SDD**: §8.1, §11.3, `REQ-013`, `REQ-014`
- **Files / Scope**: `compose.yaml` (`local-llm` profile), `deploy/helm/wasp/values-local-gpu.yaml`, `services/model-router/src/wasp_model_router/providers/{vllm,ollama}.py`
- **Implementation Spec**:
  - Ship reference Helm/Compose manifests for self-hosted **vLLM** (`xgrammar`/`guidance` constrained decoding, `--structured-outputs-config.enable_in_reasoning=True`, local embedding model) and **Ollama** (`local-llm` profile).
  - Pre-seed air-gapped default routing policies (`airgap-reasoning`, `airgap-cobuilder`, `airgap-embeddings`) in `model-router` so Co-Builder, `llm.completion`, `agent.supervisor`, and RAG embeddings work 100% offline.
- **Verification & Acceptance Criteria**:
  - Contract + local Ollama integration test executes Co-Builder IR generation, structured JSON Schema completion, and RAG embedding generation with zero external internet access.

#### `P3-AIR-005` — Air-Gapped Offline Sandbox Dependency Mirror (`uv` Wheelhouse & Deno Vendor)

- **Wave**: 3.4 · **Depends on**: `P3-SBX-003`, `P3-AIR-001`
- **Maps to SDD**: §9.1, §11.2, `REQ-023`, `REQ-026`
- **Files / Scope**: `services/sandbox-service/src/wasp_sandbox_service/layers/offline_mirror.py`, `tools/wasp-cli/src/wasp_cli/airgap_cmd.py`
- **Implementation Spec**:
  - Support `WASP_SANDBOX_OFFLINE_INDEX_URI` pointing to an internal ObjectStorage/HTTP wheelhouse (`uv --offline --find-links`) and pre-vendored Deno cache (`DENO_DIR`) so inline Python/TS code nodes resolve pinned lockfiles inside zero-egress enclaves.
- **Verification & Acceptance Criteria**:
  - Integration test builds a Python + Deno `.sqsh` dependency layer with outbound internet blocked using solely the internal MinIO mirror.

#### `P3-AIR-006` — Zero-Egress Air-Gapped Enclave E2E Verification (Phase 3 Exit Gate)

- **Wave**: 3.4 · **Depends on**: `P3-AIR-002`, `P3-AIR-004`, `P3-AIR-005`
- **Maps to SDD**: §14.1 (Phase 3 Exit Criterion), `REQ-026`
- **Files / Scope**: `tests/e2e/test_airgap_enclave.py`
- **Implementation Spec**:
  - Stand up the full WASP stack from the mirrored air-gapped bundle inside a `network_mode: internal` Docker/kind enclave with zero default route / iptables dropping all external egress.
  - Execute visual workflow authoring, Co-Builder prompt (via local Ollama), inline sandbox Python node (offline wheelhouse), ACL pre-filtered RAG (Qdrant + local embeddings), and HITL approval end-to-end.
- **Verification & Acceptance Criteria**:
  - 100% pass rate with 0 dropped-egress firewall hits recorded during boot and execution.

---

### Wave 3.5 — High-Scale 50,000 Steps/Sec Architecture, KEDA Autoscaling & Multi-Region DR

#### `P3-SCL-001` — Production Multi-AZ Helm Preset (`values-ha.yaml`) & KEDA Autoscaling

- **Wave**: 3.5 · **Depends on**: `P1-OPS-001`, `P2-INF-002`, `P3-TSK-002`
- **Maps to SDD**: §11.2, §11.3, `REQ-026`
- **Files / Scope**: `deploy/helm/wasp/values-ha.yaml`, `deploy/helm/wasp/charts/wasp-lib/templates/{keda-scaledobject,pdb,networkpolicy}.yaml`
- **Implementation Spec**:
  - Configure KEDA `ScaledObject`s scaling `orchestrator-worker`, `connector-worker`, `sandbox-service`, `model-router`, `retrieval-service`, and `task-runner` off Temporal task-queue backlog metrics (`wasp_queue_depth_by_tenant`) and Kafka consumer lag.
  - Add strict Kubernetes `NetworkPolicy` (default-deny ingress/egress with explicit service-to-service allows), `PodDisruptionBudget`, `topologySpreadConstraints` across AZs, and zero-downtime rolling update settings.
- **Verification & Acceptance Criteria**:
  - `helm template -f values-ha.yaml` passes `kubeconform` + `kyverno`/`polaris` Pod Security `restricted` checks; kind cluster rolling upgrade drops 0 requests.

#### `P3-SCL-002` — High-Throughput Temporal & Postgres Scaling Profile (`RSK-101` Resolution)

- **Wave**: 3.5 · **Depends on**: `P3-SCL-001`, `P2-INF-002`
- **Maps to SDD**: §13.3, `ADR-006`, `RSK-101`
- **Files / Scope**: `deploy/helm/wasp/values-high-scale.yaml`, `services/orchestrator-worker/src/wasp_orchestrator_worker/tuner.py`, `services/run-service/src/wasp_run_service/events/batch_projector.py`
- **Implementation Spec**:
  - Configure high-shard Temporal cluster (`numHistoryShards=4096`, multi-node History/Matching/Frontend split, PgBouncer transaction pooling or optional Cassandra/ScyllaDB persistence values).
  - Enable Temporal SDK `ResourceBasedTuner` (CPU/RAM slot supplier), tuned sticky workflow cache, and **batched Kafka projection writer** in `run-service` (`COPY` / multi-row `INSERT` of 500 step events/tx) eliminating per-step DB write bottlenecks.
- **Verification & Acceptance Criteria**:
  - Micro-benchmark proves `batch_projector` sustains ≥60,000 projected events/sec into partitioned `runs.run_step_event` with p95 insert latency <15 ms.

#### `P3-SCL-003` — Continuous PITR Backup & Multi-Region Active-Passive DR Automation

- **Wave**: 3.5 · **Depends on**: `P3-SCL-001`
- **Maps to SDD**: §13.3, §13.4
- **Files / Scope**: `deploy/helm/wasp/templates/backup-pitr.yaml`, `tools/wasp-cli/src/wasp_cli/dr_cmd.py`, `docs/runbooks/disaster-recovery.md`
- **Implementation Spec**:
  - Configure continuous PostgreSQL 18 WAL archiving (`pgBackRest` / WAL-G) to encrypted, versioned ObjectStorage supporting 1-second granular PITR, plus cross-region bucket replication for `$wasp_ref` artifacts.
  - Automate Temporal Multi-Cluster Replication / Namespace failover and regional DNS cutover via `wasp dr failover` targeting RPO ≤60 s / RTO ≤15 min (Standard HA) and RPO = 0 (Sync Standby) / RTO ≤5 min (Enterprise Tier).
- **Verification & Acceptance Criteria**:
  - Automated staging DR drill restores Postgres to exact `T - 5 s` PITR timestamp and fails over active workflows with verified RPO & RTO inside targets.

#### `P3-SCL-004` — 50,000 Steps/Sec & 250k+ Concurrently Sleeping Runs Benchmark Harness

- **Wave**: 3.5 · **Depends on**: `P3-SCL-002`
- **Maps to SDD**: §13.3, §14.1 (Phase 3 Exit Criterion), `REQ-021`
- **Files / Scope**: `tests/load/{k6_api_slo.js,temporal_50k_bench.py,soak_250k_sleepers.py}`
- **Implementation Spec**:
  - Implement distributed load harness driving multi-tenant workflows at **50,000 sustained step transitions/sec**, API gateway `k6` at 500+ RPS, and a soak test launching **250,000 concurrently sleeping / HITL-suspended workflows** verifying flat worker RAM and +/- 2 s wake accuracy (`REQ-021`).
- **Verification & Acceptance Criteria**:
  - Benchmark report confirms: API p50/p95/p99 `<25 / <100 / <250 ms`; step transition overhead p95 `<25 ms`; sustained `50,000 steps/sec`; 250,000 sleeping runs hold 0 worker RAM growth.

#### `P3-SCL-005` — Multi-AZ Failover & Full-Stack Chaos Drill

- **Wave**: 3.5 · **Depends on**: `P3-SCL-003`, `P3-DAG-001`
- **Maps to SDD**: §13.4
- **Files / Scope**: `tests/chaos/test_dr_and_partition_chaos.py`
- **Implementation Spec**:
  - Inject primary Postgres failover, Kafka broker restart, 500 ms LLM provider latency spikes, and random worker pod evictions mid-batch-DAG; verify zero duplicate side effects, automatic LLM fallback, and 100% saga consistency.
- **Verification & Acceptance Criteria**:
  - Chaos suite achieves 100% recovery with 0 lost runs and 0 inconsistent saga states.

---

### Wave 3.6 — Phase 3 End-to-End Verification & Production Release Readiness

#### `P3-VER-001` — Journey 4 (20 GB Pass-by-Reference Batch DAG + Shard Replay) E2E Gate

- **Wave**: 3.6 · **Depends on**: `P3-TSK-004`, `P3-DAG-006`
- **Maps to SDD**: §3.2 Journey 4, §14.1 (Phase 3 Exit Criterion), `REQ-024`, `REQ-025`, `REQ-028`
- **Files / Scope**: `tests/e2e/test_journey4_batch_dag.py`, `apps/web/e2e/journey4.spec.ts`
- **Implementation Spec**:
  - Automate **Journey 4** end-to-end: nightly cron partition `dt=2026-12-12` → Rust OCI extractor writes 20 GB synthetic Parquet shards to S3/MinIO emitting a 2 KB `$wasp_ref` manifest → `map.parallel` spawns 32 Python/DuckDB workers capped at `concurrency=8` → inject corrupt UTF-8 on Shard 19 → patch parser via GitOps → trigger shard-selective replay for Shard 19 (asserting Shards 1–18 & 20–32 memoized with 0 re-exec) → run 7-day partition backfill → verify OpenLineage graph and `<64 KB` max journal row size.
- **Verification & Acceptance Criteria**:
  - Passes end-to-end with max `runs.run_step_event` row size `< 64 KiB` across the 20 GB dataset.

#### `P3-VER-002` — Full Studio UI `impeccable` `Operate`-Mode Quality & 60 FPS Gate

- **Wave**: 3.6 · **Depends on**: `P2-VER-001`, `P3-TSK-005`, `P3-DAG-006`
- **Maps to SDD**: `REQ-001`, `ADR-019`
- **Files / Scope**: `apps/web/e2e/{a11y_full.spec.ts,canvas_perf.spec.ts}`, `apps/web/DESIGN.md`
- **Implementation Spec**:
  - Run `.agent/skills/impeccable/SKILL.md` `Operate`-mode `audit`, `harden`, `optimize`, and `polish` passes across every Phase 1–3 Studio route in both dark and light themes.
  - Benchmark 100-node canvas pan/zoom/drag frame rate and run full `@axe-core/playwright` WCAG 2.2 AA check across all routes.
- **Verification & Acceptance Criteria**:
  - Zero Critical/Serious axe violations across all routes; ≥60 FPS on 50–100 node graphs; both dark and light themes verified visually at desktop & laptop viewports.

#### `P3-VER-003` — Complete Per-Service & Incident Operational Runbooks

- **Wave**: 3.6 · **Depends on**: `P3-SCL-003`
- **Maps to SDD**: §13.4, §14.3
- **Files / Scope**: `docs/runbooks/{services/*.md,incidents/compensation-failed.md,incidents/audit-tamper.md,incidents/pii-guard-down.md,incidents/dlq-storm.md,incidents/temporal-backlog.md}`
- **Implementation Spec**:
  - Author actionable runbooks for all 18 services and every critical incident state (`COMPENSATION_FAILED`, `AUDIT_CHAIN_TAMPER_DETECTED`, `EGRESS_BLOCKED_PII_GUARD_DOWN`, DLQ storm, Temporal backlog spike, regional DR failover) with exact `kubectl`, `wasp`, and SQL diagnostics.
- **Verification & Acceptance Criteria**:
  - Every service `README.md` links to an existing runbook verified by markdown link checker in CI.

#### `P3-VER-004` — Production Release Pipeline & Zero-Downtime Upgrade Verification

- **Wave**: 3.6 · **Depends on**: `P3-AIR-001`, `P3-SCL-001`
- **Maps to SDD**: §11.2, §12.4
- **Files / Scope**: `.github/workflows/release.yml`, `tests/e2e/test_upgrade_migration.py`
- **Implementation Spec**:
  - Complete `release.yml` building multi-arch signed OCI images (`syft` SBOM + `cosign`), publishing digest-pinned Helm OCI charts, generating the signed `wasp-airgap-v*.tar.zst` bundle, and executing an automated upgrade test migrating an active `v1.0.0` DB + in-flight Temporal runs to `v1.x` with zero downtime.
- **Verification & Acceptance Criteria**:
  - Dry-run release tag passes all signing, SBOM, Helm OCI, air-gap bundle, and rolling-upgrade checks.

#### `P3-VER-005` — Final End-to-End SDD Acceptance Sign-Off Harness (`REQ-001`..`REQ-029`)

- **Wave**: 3.6 · **Depends on**: `P3-SBX-005`, `P3-AIR-006`, `P3-SCL-004`, `P3-SCL-005`, `P3-VER-001`, `P3-VER-002`, `P3-VER-003`, `P3-VER-004`
- **Maps to SDD**: §4 (`REQ-001`..`REQ-029`), §13.3, §14.1
- **Files / Scope**: `tests/e2e/test_full_sdd_signoff.py`
- **Implementation Spec**:
  - Aggregate automated verification report mapping all 29 SDD functional requirements, Journeys 1–4, all 18 services, all 30 curated connectors, all 4 vector adapters, all 3 sandbox runtimes, and all quantitative SLOs into a single signed release readiness artifact.
- **Verification & Acceptance Criteria**:
  - **Phase 3 Exit Gate**: 50,000 steps/sec sustained benchmark green; zero-egress air-gapped enclave E2E green; 20 GB pass-by-reference Journey 4 batch DAG green with `<64 KB` journal row ceiling; 29/29 SDD requirements verified green.

---

## 17. Requirements Traceability Matrix (`REQ-001` – `REQ-029`)

Every SDD requirement and end-to-end journey maps directly to implementing services, tasks, and automated verification gates:

| SDD ID      | Priority | Capability Summary                                                                 | Primary Services / Libs                                                                      | Implementing Tasks                                                                                             | Verification Gate                              |
| ----------- | -------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| `REQ-001` | P0       | 60 FPS typed visual node canvas (triggers, control flow, HTTP, SQL)                | `apps/web`, `wasp-ir`, `event-ingress`                                                 | `P1-IR-001`, `P1-IR-003`, `P1-ORC-006`, `P1-WEB-002`                                                   | `P1-OPS-002`, `P3-VER-002`                 |
| `REQ-002` | P0       | ≥30 versioned curated connectors + contract tests + deprecation                   | `wasp-connector-sdk`, `connector-registry`, `connector-worker`                         | `P1-CON-001`, `P1-CON-002`, `P1-CON-004`, `P1-CON-005`, `P1-WEB-005`                                 | Contract suites (`connectors/*/tests`)       |
| `REQ-003` | P0       | OpenAPI 3.1.1, REST/GraphQL Webhook & MCP (`2026-07-28`) importers               | `connector-registry`, `event-ingress`                                                    | `P1-CON-003`, `P1-ORC-006`, `P1-WEB-005`                                                                 | `connector-registry/tests/contract`          |
| `REQ-004` | P0       | OAuth 2.1 PKCE lifecycle, single-flight refresh, pagination, idempotency           | `secrets-broker`, `wasp-connector-sdk`, `notifier`                                     | `P1-CTL-002`, `P1-CON-001`, `P1-ORC-007`, `P1-WEB-005`                                                 | `P1-CTL-002` concurrency test                |
| `REQ-005` | P0       | Visual JSON payload mapper, `${…}`/CEL expressions `<100 ms` preview          | `wasp-ir`, `workflow-service`, `apps/web`                                              | `P1-IR-004`, `P1-CTL-003`, `P1-WEB-003`                                                                  | `P1-IR-004` benchmark (<20 ms p95)           |
| `REQ-006` | P1       | Schema-driven Auto-UI intake forms, run launchers, HITL review queues              | `apps/web`, `api-gateway`                                                                | `P2-AUI-001`, `P2-AUI-002`, `P2-AUI-003`, `P2-AUI-004`                                                 | `P2-VER-001`                                 |
| `REQ-007` | P0       | NL prompt compiler generating valid Canonical IR (≥95% benchmark)                 | `co-builder`, `model-router`                                                             | `P1-AI-003`, `P1-AI-005`, `P1-WEB-004`                                                                   | `tools/cobuilder-bench` (`P1-OPS-003`)     |
| `REQ-008` | P0       | Single Canonical IR sync + checksum-locked manual `code.*` protection            | `wasp-ir`, `workflow-service`, `co-builder`                                            | `P1-IR-001`, `P1-IR-003`, `P1-IR-005`, `P1-CTL-003`, `P1-AI-003`, `P1-WEB-002`, `P1-WEB-003`     | `P1-IR-005` adversarial lock tests           |
| `REQ-009` | P0       | Scoped node & subgraph editing (`scope_node_ids`) with IR Patch Guard            | `wasp-ir`, `workflow-service`, `co-builder`                                            | `P1-IR-005`, `P1-CTL-003`, `P1-AI-003`, `P1-WEB-004`                                                   | `P1-IR-005`, `P1-OPS-002` (Journey 2)      |
| `REQ-010` | P1       | Smart payload auto-wiring & symbolic `secret://` discovery (`PUBLISH_BLOCKED`) | `co-builder`, `workflow-service`                                                         | `P1-CTL-003`, `P1-AI-003`, `P1-WEB-004`                                                                  | `P1-CTL-003` & `P1-AI-003` tests           |
| `REQ-011` | P1       | Isolated sandbox dry-run simulation (30 s ceiling) & max-2 guided auto-fix         | `co-builder`, `run-service`, `sandbox-service`                                         | `P1-AI-004`, `P1-WEB-004`                                                                                  | `P1-OPS-002` (Journey 2)                     |
| `REQ-012` | P1       | 4-way pre-acceptance safety diff (visual, YAML, permissions, USD cost)             | `wasp-ir`, `co-builder`, `apps/web`                                                    | `P1-IR-005`, `P1-AI-004`, `P1-WEB-004`                                                                   | `P1-OPS-002` (Journey 2)                     |
| `REQ-013` | P0       | Multi-provider LLM router (OpenAI, Anthropic, Gemini, vLLM, Ollama) + fallbacks    | `model-router` (LiteLLM SDK)                                                               | `P1-AI-002`, `P3-AIR-004`                                                                                  | `P1-AI-002` failover <500 ms tests           |
| `REQ-014` | P0       | Constrained decoding + Draft 2020-12 post-validation + refusal trap + repair       | `model-router`                                                                             | `P1-AI-002`, `P3-AIR-004`                                                                                  | `P1-AI-002` provider contract tests          |
| `REQ-015` | P1       | Bounded multi-agent nodes (`agent.supervisor`, `agent.parallel_specialists`)   | `wasp-ir`, `orchestrator-worker`, `apps/web`                                           | `P1-IR-003`, `P2-GOV-004`, `P2-GOV-005`, `P2-GOV-006`                                                  | `P2-GOV-004` replay + crash tests            |
| `REQ-016` | P0       | Zero-compute durable HITL approval gates + `editable_fields` + escalation        | `orchestrator-worker`, `run-service`, `notifier`, `apps/web`                         | `P1-ORC-004`, `P1-ORC-005`, `P1-ORC-007`, `P1-WEB-005`, `P2-GOV-005`, `P2-AUI-003`                 | `P1-OPS-002` (Journey 1), `P3-SCL-004`     |
| `REQ-017` | P1       | Permission-aware hybrid RAG + mandatory index-level ACL pre-filters (4 stores)     | `retrieval-service`, `wasp-adapters`, `apps/web`                                       | `P2-RAG-001`..`P2-RAG-007`                                                                                 | `P2-RAG-007` zero-leakage suite              |
| `REQ-018` | P1       | Pre-call fail-closed PII redaction/tokenization + hard FinOps circuit breakers     | `model-router`, `metering`, `apps/web`                                                 | `P2-GOV-001`, `P2-GOV-002`, `P2-GOV-003`, `P2-GOV-006`                                                 | `P2-GOV-001`..`003`, `P2-VER-001`        |
| `REQ-019` | P0       | Crash-proof step journaling, leases, idempotency, multi-month durability           | `wasp-temporal`, `orchestrator-worker`, `run-service`                                  | `P1-ORC-001`, `P1-ORC-002`, `P1-ORC-005`                                                                 | `P1-OPS-003` SIGKILL chaos test              |
| `REQ-020` | P0       | First-class LIFO Saga Compensation engine + `COMPENSATION_FAILED` escalation     | `orchestrator-worker`, `notifier`, `apps/web`                                          | `P1-ORC-003`, `P1-WEB-006`                                                                                 | `P1-OPS-002` (Journey 1), `P1-OPS-003`     |
| `REQ-021` | P0       | Durable zero-compute sleep timers (`timer.sleep`, ±2 s wake, 250k+ concurrent)  | `orchestrator-worker`, Temporal                                                            | `P1-ORC-002`, `P3-SCL-004`                                                                                 | `P1-ORC-002` time-skip, `P3-SCL-004`       |
| `REQ-022` | P1       | Fair queuing (Temporal Fairness), concurrency caps, rate limits, backoff, DLQ      | `run-service`, `event-ingress`, `wasp-adapters`                                        | `P2-INF-002`, `P2-INF-003`, `P2-INF-004`                                                                 | `P2-INF-004` 10k-burst test                  |
| `REQ-023` | P0       | Inline Python/Deno/SQL sandboxes (gVisor/dev/Firecracker), lockfile cache, egress  | `sandbox-service`, `sandbox-images/*`                                                    | `P1-AI-001`, `P1-WEB-003`, `P3-SBX-001`..`005`, `P3-AIR-005`                                         | `P3-SBX-005` escape + <150 ms test           |
| `REQ-024` | P1       | Polyglot OCI Task Runners (ephemeral K8s Jobs) & external `wasp-worker` pools    | `task-runner`, `wasp-cli`, `apps/web`                                                  | `P3-TSK-001`..`P3-TSK-005`                                                                                 | `P3-TSK-002`, `P3-TSK-003`, `P3-VER-001` |
| `REQ-025` | P1       | Pass-by-reference batch DAGs (>256 KB `$wasp_ref`), backfills, OpenLineage       | `wasp-temporal`, `orchestrator-worker`, `run-service`, `workflow-service`            | `P1-FND-005`, `P1-ORC-001`, `P1-ORC-004`, `P3-DAG-001`..`006`                                        | `P3-VER-001` (Journey 4 20 GB DAG)           |
| `REQ-026` | P0       | Container-first Compose, Multi-AZ Helm HA, BYOC VPC, Air-Gapped bundles            | `deploy/docker`, `compose.yaml`, `deploy/helm`, `data-plane-agent`, `tools/airgap` | `P1-FND-007`, `P1-OPS-001`, `P2-INF-005`, `P3-AIR-001`, `P3-AIR-002`, `P3-AIR-006`, `P3-SCL-001` | `P3-AIR-006` zero-egress enclave             |
| `REQ-027` | P1       | Pluggable storage, vault, event bus, vector & model adapters (`/readyz` gated)   | `wasp-adapters`, `wasp-common`                                                           | `P1-FND-003`, `P1-FND-005`, `P2-INF-001`, `P2-INF-002`, `P3-AIR-003`                                 | Adapter conformance suites                     |
| `REQ-028` | P0       | Visual Execution Inspector, checkpoint/shard replay, DLQ replay, OTLP 1.12.0       | `run-service`, `apps/web`, `wasp-common`                                               | `P1-FND-003`, `P1-ORC-005`, `P1-WEB-006`, `P1-OPS-001`, `P2-INF-003`, `P3-DAG-003`, `P3-DAG-006` | `P1-OPS-002`, `P3-VER-001`                 |
| `REQ-029` | P1       | Bidirectional GitOps, CI promotion/rollback, SSO/SCIM, RBAC/ABAC, WORM audit       | `iam`, `gitops-sync`, `workflow-service`, `apps/web`                                 | `P1-CTL-001`, `P2-IAM-001`..`006`, `P2-GIT-001`..`006`                                               | `P2-VER-001`, `P2-VER-003`, `P2-VER-004` |

**End-to-End Enterprise Journeys (SDD §3.2)**:

- **Journey 1** (Financial Refund + HITL + LIFO Saga): verified by `P1-OPS-002` (`test_journey1_refund_saga.py` + `journey1.spec.ts`).
- **Journey 2** (Prompt Co-Builder + Scoped Edit + Dry-Run Auto-Fix + GitOps PR): verified by `P1-OPS-002` & `P2-VER-001`.
- **Journey 3** (ACL Pre-Filtered Hybrid RAG + PII Guard + FinOps): verified by `P2-VER-001` (`test_journey3_rag_pii.py` + `journey3.spec.ts`).
- **Journey 4** (20 GB Pass-by-Reference Batch DAG + Shard-Selective Replay + 7-Day Backfill): verified by `P3-VER-001` (`test_journey4_batch_dag.py` + `journey4.spec.ts`).

---

## 18. Implementation Risk Register (`RSK-101` – `RSK-111`)

Extends SDD §14.3 (`RSK-001`–`RSK-006`) with concrete implementation risks introduced by the architecture decisions in §1–§2:

| Risk ID     | Risk Description                                                                                                                                                                                 | Severity | Likelihood | Engineering Mitigation & Owner Task                                                                                                                                                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RSK-101` | **Temporal Persistence Throughput at 50k Steps/Sec**: Single PostgreSQL Temporal persistence database may saturate IOPS well below 50,000 steps/sec.                                       | High     | High       | Use 4,096 history shards, PgBouncer, batched Kafka projection writers, and provide optional ScyllaDB/Cassandra Helm values validated in `P3-SCL-002` & `P3-SCL-004`.                                                                                                                  |
| `RSK-102` | **Temporal History Ceiling on Long Loops / Fan-Out**: Multi-month workflows or large `map.parallel` runs could breach Temporal's 51,200-event / 50 MB cap.                               | High     | Medium     | Mandatory >256 KB Claim-Check codec (`P1-ORC-001`), chunked Child Workflows (`P3-DAG-001`), and automatic `continue_as_new` at 10,000 events (`P1-ORC-004`).                                                                                                                      |
| `RSK-103` | **Python 3.15 Native Wheel Lag (`spaCy` / Presidio / ML deps)**: C-extension packages may lag CPython 3.15 ABI wheels.                                                                   | Medium   | High       | `ADR-007` per-service `wasp/python-base:3.14` escape hatch logged in `docs/versions.md`; Presidio runs in isolated upstream containers (`compose.yaml` `ai` profile).                                                                                                           |
| `RSK-104` | **LiteLLM Supply-Chain or Breaking Provider Changes**: Frequent LiteLLM releases can introduce regressions or unwanted callbacks/telemetry.                                                | High     | Medium     | Exact version + hash pin in `uv.lock`, `litellm.telemetry = False`, zero third-party callbacks, provider capability shims + recorded-fixture contract suite (`ADR-010`, `P1-AI-002`).                                                                                             |
| `RSK-105` | **Windows Docker Desktop Sandbox Parity (`docker-dev` vs `gVisor`/Firecracker)**: Developers on Windows cannot run `runsc` or `/dev/kvm` natively.                                 | Medium   | High       | `SandboxRuntime` port with strict `WASP_ENV=dev`-gated `docker-dev` locally; mandatory Linux CI runs full `gvisor` and KVM `firecracker` escape suites (`P1-AI-001`, `P3-SBX-005`).                                                                                         |
| `RSK-106` | **Next.js 16 Breaking Conventions (`proxy.ts`, `cacheComponents`, `.env` baking)**: Agents using stale Next 14/15 patterns may break builds or leak env vars into standalone images. | Medium   | High       | Enforce reading `apps/web/node_modules/next/dist/docs/` (`apps/web/AGENTS.md`), prohibit `apps/web/src/`, strip `.next/standalone/.env*` in Dockerfile (`P1-WEB-001`).                                                                                                          |
| `RSK-107` | **Keycloak Token Refresh Race / Missing `offline_access`**: Better Auth fails to refresh tokens if `offline_access` scope or database sessions are misconfigured.                      | Medium   | Medium     | Require Postgres `web`-schema database sessions + `offline_access` + `organization` scopes + `encryptTokens: true`; test expired-token auto-refresh in `P1-WEB-001`.                                                                                                            |
| `RSK-108` | **18-Service Local RAM Exhaustion on Developer Laptops**: Running all containers unrestricted can consume >20 GB RAM on Windows Docker Desktop.                                            | Medium   | High       | Provide `--profile infra` (host-run services) and memory-capped `--profile core` (≤7.8 GB RAM, Keycloak `-Xmx512m`) verified in `P1-FND-007` & `P1-OPS-003`.                                                                                                                   |
| `RSK-109` | **Vector Store ACL Index Drift**: Manual vector DB changes dropping payload indexes could silently degrade Qdrant/pgvector pre-filtering.                                                  | Critical | Low        | `VectorStore.verify_acl_indexes()` runs at startup (`/readyz`) and query time; Qdrant Strict Mode enforces index presence and aborts fail-closed with `ACL_INDEX_MISSING` (`P2-RAG-004`, `P2-RAG-007`).                                                                         |
| `RSK-110` | **Temporal Workflow Non-Determinism Regression Across Deploys**: Editing `WaspRunWorkflow` without `workflow.patched()` breaks in-flight long-running workflows.                       | High     | Medium     | Mandatory `Replayer` CI test against committed golden JSON histories for every workflow release (`P1-ORC-002`, `P3-VER-004`).                                                                                                                                                       |
| `RSK-111` | **Accidental `/dev-login` Exposure Outside Dev**: Misconfigured environment flags could expose passwordless persona switching in staging or production.                                  | Critical | Low        | Double-gated (`WASP_ENV=dev` AND `WASP_ENABLE_DEV_LOGIN=true`), fail-closed startup abort (`DEV_AUTH_FORBIDDEN_IN_NON_DEV`), dedicated dev-only keypair allowlisted solely to `DEV_MOCK_TENANT_IDS`, and blocking CI security test (`ADR-020`, `P1-WEB-007`, `P2-VER-003`). |

---

## 19. Appendices

### Appendix A: Closed `ErrorCode` Taxonomy (`libs/wasp-common`)

| `ErrorCode`                     | HTTP | gRPC Status             | Retryable | When Raised                                                                                           |
| --------------------------------- | ---- | ----------------------- | --------- | ----------------------------------------------------------------------------------------------------- |
| `VALIDATION_ERROR`              | 422  | `INVALID_ARGUMENT`    | No        | Invalid REST/gRPC input, JSON Schema mismatch, or malformed IR                                        |
| `UNAUTHENTICATED`               | 401  | `UNAUTHENTICATED`     | No        | Missing, expired, or invalid JWT / HMAC signature / SCIM token                                        |
| `FORBIDDEN`                     | 403  | `PERMISSION_DENIED`   | No        | OPA RBAC/ABAC denial, wrong tenant org, or unauthorized HITL group                                    |
| `NOT_FOUND`                     | 404  | `NOT_FOUND`           | No        | Entity missing or hidden by tenant RLS                                                                |
| `IR_CONFLICT`                   | 409  | `ABORTED`             | No        | Stale `base_ir_hash` / `If-Match` (returns 3-way merge diff)                                      |
| `CODE_NODE_LOCKED`              | 409  | `FAILED_PRECONDITION` | No        | Patch attempts to mutate `locked: true` `code.*` node without unlock                              |
| `CODE_LOCK_VIOLATION`           | 422  | `FAILED_PRECONDITION` | No        | `code_sha256` mismatch on locked script or lockfile                                                 |
| `PATCH_SCOPE_VIOLATION`         | 422  | `PERMISSION_DENIED`   | No        | Co-Builder patch touches nodes outside `scope_node_ids`                                             |
| `PUBLISH_BLOCKED`               | 422  | `FAILED_PRECONDITION` | No        | Unresolved required `secret://` binding or missing CI attestation                                   |
| `IDEMPOTENCY_KEY_REUSED`        | 422  | `INVALID_ARGUMENT`    | No        | Same `Idempotency-Key` sent with different request body hash                                        |
| `RATE_LIMIT_EXCEEDED`           | 429  | `RESOURCE_EXHAUSTED`  | Yes       | Tenant/credential rate limit hit (includes `Retry-After`)                                           |
| `AUTH_EXPIRED`                  | 401  | `FAILED_PRECONDITION` | No        | OAuth 2.1 refresh token revoked; run paused pending reconnect                                         |
| `MODEL_PROVIDER_EXHAUSTED`      | 503  | `UNAVAILABLE`         | Yes       | All providers in fallback chain failed or tripped circuit breakers                                    |
| `MODEL_REFUSAL`                 | 422  | `FAILED_PRECONDITION` | No        | Provider returned safety refusal (`stop_reason: refusal`); routes to `refusal` edge               |
| `MODEL_SCHEMA_VIOLATION`        | 422  | `FAILED_PRECONDITION` | No        | Output failed Draft 2020-12 JSON Schema after max-2 repair retries                                    |
| `BUDGET_EXCEEDED`               | 402  | `RESOURCE_EXHAUSTED`  | No        | Run, workflow, or tenant FinOps budget circuit breaker tripped                                        |
| `EGRESS_BLOCKED_PII_GUARD_DOWN` | 503  | `UNAVAILABLE`         | Yes       | Regulated profile fail-closed abort when Presidio PII Guard unreachable                               |
| `ACL_CONTEXT_MISSING`           | 403  | `PERMISSION_DENIED`   | No        | RAG retrieval called without verified `SecurityContext`                                             |
| `ACL_INDEX_MISSING`             | 500  | `FAILED_PRECONDITION` | No        | Vector store lacks required strict-mode `tenant_id`/`allowed_groups` index                        |
| `SANDBOX_RESOURCE_EXCEEDED`     | 422  | `RESOURCE_EXHAUSTED`  | No        | Code node exceeded CPU, RAM (OOM), PIDs, or wall-clock timeout                                        |
| `SANDBOX_EGRESS_BLOCKED`        | 403  | `PERMISSION_DENIED`   | No        | Code node or connector attempted blocked RFC1918/metadata/domain egress                               |
| `ARTIFACT_INTEGRITY_ERROR`      | 500  | `DATA_LOSS`           | No        | `$wasp_ref` SHA-256 mismatch on object-storage read                                                 |
| `COMPENSATION_FAILED`           | 500  | `INTERNAL`            | No        | LIFO Saga rollback exhausted retries; manual Inspector intervention required                          |
| `AUDIT_CHAIN_TAMPER_DETECTED`   | 500  | `DATA_LOSS`           | No        | `iam.audit_log` SHA-256 hash-chain discontinuity detected                                           |
| `AIRGAP_POLICY_VIOLATION`       | 500  | `FAILED_PRECONDITION` | No        | Unpinned image digest or external endpoint configured in `WASP_AIRGAP_MODE=true`                    |
| `ENTITLEMENT_REQUIRED`          | 403  | `PERMISSION_DENIED`   | No        | Feature requires `enterprise_byoc` or `air_gapped` signed license                                 |
| `DEV_AUTH_FORBIDDEN_IN_NON_DEV` | 500  | `FAILED_PRECONDITION` | No        | Startup abort if `WASP_ENABLE_DEV_LOGIN=true` when `WASP_ENV != dev` or `WASP_AIRGAP_MODE=true` |

### Appendix B: Master Environment Variable Reference (`.env.example` Baseline)

| Variable                            | Scope                         | Dev Default / Example                                                       | Notes                                                                                                    |
| ----------------------------------- | ----------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `WASP_ENV`                        | All                           | `dev`                                                                     | `dev \| test \| staging \| prod`; `docker-dev` sandbox hard-fails unless `dev`                        |
| `WASP_AIRGAP_MODE`                | All                           | `false`                                                                   | Enables zero-egress & `@sha256:` digest boot guard (`P3-AIR-002`)                                    |
| `WASP_STORAGE_BACKEND`            | Adapters                      | `minio`                                                                   | `minio \| s3 \| gcs \| azure`                                                                             |
| `WASP_VAULT_BACKEND`              | `secrets-broker`            | `openbao`                                                                 | `openbao \| hashicorp_vault \| aws_kms \| gcp_kms \| azure_kv \| k8s \| kmip \| dev_env`                      |
| `WASP_EVENTBUS_BACKEND`           | All                           | `redis`                                                                   | `redis \| kafka`                                                                                        |
| `WASP_SANDBOX_RUNTIME`            | `sandbox-service`           | `docker-dev` (dev) / `gvisor` (prod)                                    | `gvisor \| docker-dev \| firecracker`                                                                    |
| `WASP_<SVC>_DATABASE_URL`         | Per stateful service          | `postgresql+asyncpg://<svc>_svc:...@postgres:5432/wasp`                   | Dedicated `NOBYPASSRLS` role per service                                                               |
| `WASP_REDIS_URL`                  | All                           | `redis://:devpass@redis:6379/0`                                           | Redis 8 streams, locks, rate limits, budgets                                                             |
| `WASP_TEMPORAL_TARGET`            | Temporal clients/workers      | `temporal:7233`                                                           | Namespace via `WASP_TEMPORAL_NAMESPACE=wasp-dev`                                                       |
| `OTEL_EXPORTER_OTLP_ENDPOINT`     | All                           | `http://otel-collector:4317`                                              | OTLP 1.12.0 gRPC endpoint                                                                                |
| `KEYCLOAK_ISSUER`                 | `apps/web`, `api-gateway` | `http://keycloak:8080/realms/wasp`                                        | Public browser URL via `NEXT_PUBLIC_APP_URL`                                                           |
| `KEYCLOAK_CLIENT_ID` / `SECRET` | `apps/web`                  | `wasp-web` / dev secret                                                   | Confidential OIDC client                                                                                 |
| `WEB_DATABASE_URL`                | `apps/web`                  | `postgresql://web_svc:...@postgres:5432/wasp?options=-csearch_path%3Dweb` | Better Auth isolated `web` schema                                                                      |
| `API_GATEWAY_INTERNAL_URL`        | `apps/web`                  | `http://api-gateway:8080`                                                 | Private in-cluster BFF target (never `NEXT_PUBLIC_*`)                                                  |
| `WASP_LICENSE_FILE`               | `metering`                  | `/etc/wasp/license.json`                                                  | Optional offline Ed25519 license; defaults to `core`                                                   |
| `WASP_ENABLE_DEV_LOGIN`           | `apps/web`, `api-gateway` | `false` (code) / `true` (`.env.example` dev)                          | Double-gated with `WASP_ENV=dev`; hard-fails startup if `true` in non-dev/airgap (`ADR-020`)       |
| `WASP_DEV_AUTH_SECRET`            | `apps/web`, `api-gateway` | `dev-only-shared-secret`                                                  | Internal BFF→gateway shared secret for `POST /api/v1/dev/session` (dev only; never `NEXT_PUBLIC_*`) |

### Appendix C: Service & Infrastructure Port Allocation Map

| Component                                                                            | Internal Port(s)                           | Dev Host Port (`compose.override.yaml`) | Protocol                                                    |
| ------------------------------------------------------------------------------------ | ------------------------------------------ | ----------------------------------------- | ----------------------------------------------------------- |
| `envoy` (Edge Proxy)                                                               | `8443` (HTTPS), `8080` (HTTP)          | `8000` (HTTP) / `8443` (HTTPS)        | HTTP/2 → `web` (`/`), `event-ingress` (`/hooks/*`) |
| `apps/web` (Next.js 16)                                                            | `3000`                                   | `3000`                                  | HTTP (BFF + Studio UI)                                      |
| `api-gateway`                                                                      | `8080`                                   | `8080` (dev debug only)                 | FastAPI REST + SSE                                          |
| `iam`                                                                              | `50051` (gRPC), `8080` (health)        | —                                        | gRPC + OPA sidecar `:8181`                                |
| `workflow-service`                                                                 | `50052` (gRPC), `8080` (health)        | —                                        | gRPC                                                        |
| `co-builder`                                                                       | `50053` (gRPC), `8080` (health)        | —                                        | gRPC                                                        |
| `connector-registry`                                                               | `50054` (gRPC), `8080` (health)        | —                                        | gRPC                                                        |
| `gitops-sync` (P2)                                                                 | `50055` (gRPC), `8080` (health)        | —                                        | gRPC                                                        |
| `metering`                                                                         | `50056` (gRPC), `8080` (health)        | —                                        | gRPC                                                        |
| `event-ingress`                                                                    | `8081` (HTTP webhooks), `50061` (gRPC) | `8081` (via Envoy `/hooks/*`)         | HTTP + gRPC                                                 |
| `run-service`                                                                      | `50062` (gRPC), `8080` (health)        | —                                        | gRPC (+ server streaming)                                   |
| `secrets-broker`                                                                   | `50063` (gRPC), `8080` (health)        | —                                        | gRPC (strict mTLS allowlist)                                |
| `sandbox-service`                                                                  | `50064` (gRPC), `8080` (health)        | —                                        | gRPC + Temporal `wasp-sandbox`                            |
| `model-router`                                                                     | `50065` (gRPC), `8080` (health)        | —                                        | gRPC + Temporal `wasp-models`                             |
| `retrieval-service` (P2)                                                           | `50066` (gRPC), `8080` (health)        | —                                        | gRPC + Temporal `wasp-rag`                                |
| `task-runner` (P3)                                                                 | `50067` (gRPC), `8080` (health)        | —                                        | gRPC + Temporal `wasp-tasks:*`                            |
| `orchestrator-worker` / `connector-worker` / `notifier` / `data-plane-agent` | `8080` (health)                          | —                                        | Temporal / EventBus / Outbound mTLS                         |
| `postgres` (18 + pgvector)                                                         | `5432`                                   | `5432`                                  | PostgreSQL                                                  |
| `redis` (8)                                                                        | `6379`                                   | `6379`                                  | Redis                                                       |
| `temporal` / `temporal-ui`                                                       | `7233` / `8080`                        | `7233` / `8088`                       | Temporal gRPC / Web UI                                      |
| `keycloak`                                                                         | `8080`                                   | `8082`                                  | OIDC / Admin UI                                             |
| `minio`                                                                            | `9000` (S3) / `9001` (Console)         | `9000` / `9001`                       | S3 API / Console                                            |
| `openbao`                                                                          | `8200`                                   | `8200`                                  | Vault HTTP API                                              |
| `mailpit`                                                                          | `1025` (SMTP) / `8025` (UI)            | `1025` / `8025`                       | Dev SMTP / Inbox UI                                         |
| `grafana` / `otel-collector`                                                     | `3000` / `4317`, `4318`              | `3001` / `4317`                       | Grafana LGTM / OTLP                                         |
| `qdrant` (`rag`) / `ollama` (`local-llm`) / `kafka` (`scale`)            | `6333,6334` / `11434` / `9092`       | `6333` / `11434` / `9092`           | Vector / Local LLM / Kafka                                  |

### Appendix D: Glossary

- **Auto-UI**: Schema-driven operational intake forms, run launchers, and HITL approval queues generated from `Workflow.inputs_schema` / `editable_fields` (never a general-purpose CRUD app builder).
- **BFF (Backend-for-Frontend)**: `apps/web` (Next.js 16) owning browser sessions and proxying authenticated REST/SSE requests to `api-gateway`.
- **BNT (Billable Node Transition)**: Commercial metering unit counting committed workflow journal step transitions, excluding transient retry attempts.
- **Canonical IR (`wasp.ir/v1`)**: The single deterministic declarative workflow graph shared across Visual Canvas, AI Co-Builder, GitOps, and `WaspRunWorkflow`.
- **Claim-Check (`$wasp_ref`)**: Offloading payloads >256 KiB to `ObjectStorage` and storing a SHA-256 verified URI descriptor inside Temporal and `runs.run_step_event`.
- **HITL (Human-in-the-Loop)**: Durable zero-compute workflow pause awaiting RBAC-verified human approval/edit via Temporal Updates.
- **LIFO Saga**: Last-In, First-Out reverse-order execution of registered rollback handlers when a downstream step hits terminal failure.
- **Patch Guard**: Deterministic validator in `libs/wasp-ir` enforcing `base_ir_hash`, `locked: true` code-node checksums, and `scope_node_ids` boundaries on RFC 6902 patches.

### Appendix E: `Checkpoints.md` Update Protocol

Root [`Checkpoints.md`](../Checkpoints.md) tracks every one of the 116 tasks (`P1-*`, `P2-*`, `P3-*`). Immediately after finishing a task and passing DoD (§0.3), the coding agent updates the task row from `[ ]` to `[x]`, recording:

1. Completion date (`YYYY-MM-DD`) and commit SHA.
2. Concise verification evidence (commands run + key pass metrics).
3. Any approved deviation (or `None`).

Phase Exit Gates at the top of `Checkpoints.md` are checked off **only** after their wave exit task (`P1-OPS-003`, `P2-VER-004`, `P3-VER-005`) passes cleanly.
