# WASP — Enterprise Durable Workflow & Governed AI Automation Platform

WASP unifies visual drag-and-drop workflow studio, a prompt-driven AI Co-Builder, governed multi-provider LLM/RAG orchestration, Temporal-backed crash-proof durable execution with LIFO saga compensations, sandboxed polyglot code execution, and cloud-agnostic Docker/Kubernetes/air-gapped deployment—all compiling to one canonical graph IR (`wasp.ir/v1`).

## Documentation & Tracking

- **Product Specification (SDD)**: [docs/WASP - Software Definition Document.md](docs/WASP%20-%20Software%20Definition%20Document.md)
- **End-to-End Development Guide**: [docs/WASP - Development Guide.md](docs/WASP%20-%20Development%20Guide.md) (`WASP-DEV-001`)
- **Architecture Decision Records**: [docs/adr/](docs/adr/) (`ADR-006` – `ADR-020`)
- **Pinned Versions Registry**: [docs/versions.md](docs/versions.md)
- **Milestone & Task Tracker**: [Checkpoints.md](Checkpoints.md)

## Prerequisites

- **Python**: `3.15.x` + [`uv`](https://docs.astral.sh/uv/)
- **Node.js**: `22+` + [`pnpm`](https://pnpm.io/) (`12.29.0` via Corepack)
- **Task Runner**: [`just`](https://github.com/casey/just) (installed automatically via `uv` dev dependencies or `uv tool install rust-just`)
- **Containers**: Docker Engine / Docker Desktop with Compose v2

## Quickstart

```powershell
# 1. Optionally customize the development defaults
if (-not (Test-Path .env)) { Copy-Item .env.example .env }

# 2. Verify prerequisites and sync Python (uv) + TypeScript (pnpm) workspaces
just setup

# 3. Run full lint, hygiene, typecheck, and test verification
just verify all

# 4. Start infrastructure for host-run services, or add IAM and the web app
just up infra
# or:
just build-bases
just up core

# 5. Stop both profiles and keep persistent volumes
just down
```

### Local Compose profiles

Use Docker Desktop with Linux containers and Compose supporting `healthcheck.start_interval`.
The recipes read `.env` if present and otherwise use `.env.example`. Merge any missing variables
into older local files before startup. Keep these development defaults on a trusted local machine.
To download the pinned images before timing startup, run
`docker compose --env-file .env.example --profile infra pull`.

- `infra` runs PostgreSQL, Redis, Temporal and its UI, Keycloak, MinIO, OpenBao, OPA, Envoy and Mailpit.
  Host ports in `compose.override.yaml` bind to loopback. PostgreSQL initializes roles and schemas
  only on an empty volume. PostgreSQL, Redis and MinIO persist across `just down`.
  OpenBao dev mode loses secrets and Transit keys on restart.
- `just up core` starts PostgreSQL, runs `just migrate`, then starts [IAM](services/iam/README.md),
  [Secrets Broker](services/secrets-broker/README.md),
  [Workflow Service](services/workflow-service/README.md), and the standalone web app, accessible
  directly on port 3000 or through Envoy on port 8081. The 14 containers have a combined limit of
  4,512 MiB. The budget test reserves 256 MiB for each of 11 pending Phase 1 Python services under
  the 7.8 GB ceiling. Webhooks require event-ingress.
- Run `just build-bases` before building a generated Python service. This creates the
  `wasp/python-base:3.15` and `wasp/node-base:22-alpine` images and their `-builder` variants.
  To rebuild the web image after a source change, use
  `docker compose --env-file .env.example --profile core build web` and rerun `just up core`.

## Shared Python services

Run `uv run pytest libs/wasp-common` with Docker running. The integration tests start an isolated PostgreSQL 18 container. Use `just gen-events` to regenerate the CloudEvents schemas.

- Call `enable_tenant_rls(schema, table)` and `create_outbox_inbox_tables(schema)` from service migrations. Provision the schema's `<schema>_system` role first and grant it schema usage, `SELECT` and `UPDATE (published_at)` on the outbox.
- Use `tenant_tx` with the service role for business changes and `OutboxRepository.enqueue` in the same transaction. Pass a separate system-role engine to `ServiceApp.outbox_relay(relay_engine=...)`. The caller owns that engine and closes it on shutdown.
- Delivery is at least once. Use `InboxGuard.process_once` to commit the event claim and handler's database writes together.
- Supply a `PrincipalJwtVerifier` or configure `principal_jwks_url` in service settings before registering business RPCs. Health probes remain available without a principal.

See [wasp-adapters](libs/wasp-adapters/README.md) for object storage, vault and Redis setup. Run `uv run pytest libs/wasp-adapters` with Docker running to exercise all three backends.

## Local Development URLs (Once Runtime Services Are Up)


| Surface                         | URL                               | Notes                                                                   |
| --------------------------------- | ----------------------------------- | ------------------------------------------------------------------------- |
| Studio Web App (`apps/web`)     | `http://localhost:3000`           | Next.js 16 App Router BFF (no `src/` folder)                            |
| Dev Persona Login               | `http://localhost:3000/dev-login` | Dev-only (`WASP_ENV=dev` + `WASP_ENABLE_DEV_LOGIN=true`; `404` in prod) |
| Temporal UI                     | `http://localhost:8088`           | Workflow histories & task queues                                        |
| Keycloak Admin                  | `http://localhost:8082`           | Realm `wasp` OIDC/Organizations IdP                                     |
| MinIO Console                   | `http://localhost:9001`           | `$wasp_ref` object storage artifacts                                    |
| Mailpit Inbox                   | `http://localhost:8025`           | Local HITL & alert email capture                                        |
| Grafana (observability profile) | `http://localhost:3001`           | OTLP 1.12.0 traces, metrics & logs                                      |

## Monorepo Layout

```text
├── apps/web/          # Next.js 16 App Router BFF + Studio UI (app/ at root, no src/)
├── packages/          # Shared TypeScript packages (@wasp/ir-types, @wasp/api-client)
├── libs/              # Shared Python workspace libs (wasp-common, wasp-proto, wasp-ir, wasp-adapters, ...)
├── services/          # 18 deployable Python 3.15 microservices (Control Plane + Data Plane)
├── connectors/        # 30 curated versioned connectors (connector-manifest.v1)
├── proto/             # Protobuf / gRPC contracts compiled via buf
├── schemas/           # Generated JSON Schemas (wasp.ir.v1.json, connector-manifest.v1.json)
├── deploy/            # Base Dockerfiles, Compose configs, Helm umbrella chart
├── tools/             # wasp-cli, codegen, cobuilder-bench, dev-seed, airgap
└── tests/             # Cross-service unit, E2E, chaos, load, and security suites
```

## License

Self-Hosted Core is licensed under the [Apache License 2.0](LICENSE).
