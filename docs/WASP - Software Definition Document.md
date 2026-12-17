# WASP Enterprise Automation System — Software Definition Document (SDD)

---

## Software Definition Document (SDD)

## 1. Document Control & Executive Overview

### 1.1 Document Metadata

| Field | Specification |
| --- | --- |
| **Document ID** | `WASP-SDD-001` |
| **Version** | `1.0.0-RC1` |
| **Status** | Production Architecture Specification |
| **Architecture Scope** | Control Plane, Durable Execution Data Plane, Model/RAG Governance, Sandboxed Compute, BYOC & Air-Gapped Deployments |

### 1.2 Problem Statement

Enterprise automation stacks currently fragment across four disconnected software categories:

1. **SaaS iPaaS & Visual Webhook Tools (Workato, Zapier, n8n):** Fast for business-systems wiring, but weak on crash-proof multi-month execution, deterministic saga rollbacks, unit-tested GitOps promotion, heavy data processing, and air-gapped VPC residency.
2. **Code-Only Durable Execution Engines (Temporal, Restate, Inngest):** Provide deterministic event-sourced recovery and long-running timers, but require dedicated software engineering teams to write, deploy, and maintain all workflows in compiled SDKs, excluding RevOps, IT, and Finance operations staff.
3. **Batch Data DAG Orchestrators (Apache Airflow, Prefect):** Built for scheduled ETL and backfills, but unsuited for sub-second event triggers, OAuth2 SaaS connector lifecycles, interactive prompt-based workflow authoring, or inline human approval queues.
4. **Ungoverned LLM Agent Scripts:** Custom Python scripts running unconstrained agent loops lack tenant isolation, ACL-enforced vector pre-filtering, PII redaction gates, hard token budgets, and durable Human-in-the-Loop (HITL) pause mechanics—creating unacceptable operational and regulatory exposure under the EU AI Act, SOC 2, and HIPAA.

Running four separate platforms introduces duplicated secret vaults, inconsistent identity/RBAC policies, fragmented observability, and high cross-tool integration overhead.

### 1.3 Core Product Thesis & Architectural Principles

WASP consolidates visual workflow integration, prompt-driven co-building, governed LLM/RAG execution, durable step journaling, sandboxed script/container compute, and cloud-agnostic deployment into one platform.

* **Single Canonical Graph IR:** Both visual canvas operations and natural-language co-builder edits read, validate, and patch one deterministic Intermediate Representation (IR).


* **Durable by Default:** Every node boundary persists an append-only journal entry before dispatching downstream state transitions.


* **Bounded Determinism for Models:** Language models and multi-agent patterns execute inside explicit graph nodes with strict JSON Schema validation, bounded iteration limits, and mandatory HITL gates before mutating actions.


* **Pass-by-Reference Data Plane:** Large files and batch partitions travel as signed object-storage URI pointers rather than serializing megabytes into the execution journal.


* **Zero Cloud Lock-In:** Every stateful dependency (storage, secrets, database, queue, model endpoint) sits behind a typed provider adapter, enabling identical container execution across AWS, GCP, Azure, BYOC VPCs, and air-gapped on-premise clusters.



### 1.4 Explicit Non-Goals

WASP explicitly excludes the following capabilities to prevent architectural bloat and security regressions:

* **No Full-Stack CRUD Application Builder:** WASP auto-generates schema-driven trigger forms, run-input screens, and HITL review queues. It will **not** build custom frontend state management, multi-page customer portals, or WYSIWYG application designers.


* **No Proprietary Database Engine:** WASP integrates with customer PostgreSQL, data warehouses, and vector databases; it does not ship a proprietary transactional database or spreadsheet-database backend.
* **No Unconstrained Autonomous Agent Loops:** Agents cannot spawn unbounded recursive sub-tasks, invent arbitrary unregistered API calls, or bypass graph-level token, cost, or iteration circuit breakers.


* **No Shared Multi-Tenant Data Mixing:** Execution payloads, credentials, and vector embeddings are never commingled in shared unisolated schemas or unfiltered vector indexes.

---

## 2. Business Overview & Commercial Model

### 2.1 Market Category & Consolidation Thesis

WASP occupies the **Unified Enterprise Durable Automation & Governed Intelligence** category. It replaces separate SaaS iPaaS subscriptions, standalone batch DAG clusters, and ad-hoc internal agent microservices with a single self-hostable or BYOC automation fabric. Enterprises reduce vendor count from 3–4 platforms to 1 while unifying SSO, SCIM, secret governance, GitOps SDLC, and audit logging.

### 2.2 Commercial Packaging & Licensing Strategy

1. **Self-Hosted Core (Apache 2.0):** Includes visual workflow studio, durable execution engine (PostgreSQL backend), inline sandboxed scripts, curated open connectors, OpenAPI/MCP importer, Docker Compose deployment, and local OpenTelemetry export. Designed for developer evaluation and single-team internal automation without AGPL copyleft friction.
2. **Enterprise BYOC (Commercial Subscription):** Adds SAML 2.0/OIDC SSO, SCIM 2.0 provisioning, fine-grained RBAC/ABAC, bidirectional GitOps promotion, multi-tenant fair queuing (Redis/Kafka adapters), customer-VPC data plane with managed control plane option, PII redaction service, ACL-enforced RAG connectors, FinOps budget circuit breakers, and tamper-evident audit trails.
3. **Air-Gapped Regulated Edition (Commercial Annual License):** Adds signed offline OCI container bundles, air-gapped Helm chart distribution, FIPS 140-3 compliant cryptographic module configuration `[UNVERIFIED - REQUIRES ENGINEERING VALIDATION]`, hardware HSM/KMIP key integration, local vLLM/Ollama model routing templates, and dedicated 24/7 SLA engineering support.

### 2.3 Enterprise Buyer Economics & Metering Units

* **Primary Infrastructure Cost Drivers:** Sandbox worker compute (vCPU/RAM-seconds for Python/TS/OCI tasks), PostgreSQL IOPS and journal retention storage, object storage egress for batch DAG datasets, and external LLM API token spend.
* **TCO Consolidation Levers:** Eliminating per-task SaaS iPaaS overage fees (replacing opaque task-pack pricing with predictable VPC compute), avoiding idle worker billing during multi-day HITL waits via durable suspension, and enforcing hard per-tenant LLM token caps.
* **Commercial Metering Units (Enterprise Tiers):**
* **Billable Node Transitions (BNT):** Counted per committed journal step (excludes internal retries on transient 5xx/network errors).
* **Managed Worker Compute-Seconds:** Metered only on WASP-hosted compute; BYOC/self-hosted worker compute incurs zero WASP compute markup.
* **Active Builder Seats:** Users with Studio Write, Co-Builder, or GitOps Approve roles (HITL reviewers and form submitters are unmetered or tiered separately).
* **Audit & Journal Retention Tiers:** 30-day hot journal / 1-year cold archive default; 7-year WORM compliance retention add-on.



---

## 3. Target Audience, Personas & Core User Journeys

### 3.1 Enterprise Personas

| Persona | Primary Goals | Technical Depth | Daily Tools | Permission Boundaries |
| --- | --- | --- | --- | --- |
| **1. Platform / Backend Engineer** | Build reliable service orchestrations, custom connectors, and saga rollbacks without boilerplate retry code. | High (Go, TS, Python, SQL, K8s, Git) | VS Code, GitHub/GitLab, Grafana, kubectl | Full IR/code edit in Dev; PR-gated promotion to Staging/Prod; read-only masked prod payloads. |
| **2. Data / ML Engineer** | Orchestrate scheduled ETL DAGs, partition backfills, chunked RAG ingestion, and governed LLM evaluations. | High (Python, SQL, Spark/DuckDB, Vector DBs) | Jupyter, dbt, S3/GCS, Qdrant/pgvector, vLLM | Manage batch DAGs, vector adapters, model routing policies, and evaluation datasets in assigned namespaces. |
| **3. Business Systems / RevOps / IT Automation Builder** | Automate CRM-to-ERP syncs, onboarding, and billing alerts using visual nodes and prompt co-building. | Low-to-Medium (JSON, REST APIs, SaaS admin) | Salesforce, NetSuite, Slack, Jira, Stripe | Author visual/prompt flows in sandbox; cannot modify locked code nodes or bypass FinOps/HITL policies. |
| **4. Security, Risk & Compliance Officer** | Enforce zero-trust boundaries, PII redaction, ACL-scoped RAG, HITL approval gates, and audit compliance. | Medium-to-High (IAM, SOC 2, GDPR, EU AI Act) | Okta/Entra ID, SIEM (Splunk/Datadog), Vault | Define org-wide guardrails, mandatory HITL rules, egress allowlists; read-only tamper-evident audit exports. |
| **5. Enterprise Platform / FinOps Administrator** | Manage K8s/BYOC deployments, tenant quotas, SSO/SCIM, secret vault adapters, and token/compute budgets. | High (Terraform, Helm, Cloud IAM, FinOps) | AWS/GCP/Azure consoles, ArgoCD, Prometheus | Full cluster/tenant lifecycle admin, quota caps, KMS key rotation; zero access to plaintext tenant secrets. |

### 3.2 Core End-to-End Enterprise User Journeys

#### Journey 1: High-Value Financial Refund with HITL Approval & LIFO Saga Rollback

1. **Trigger:** A Stripe webhook (`charge.dispute.created`) arrives at the WASP Webhook Gateway, verified via HMAC signature and mapped into a CloudEvents v1.0.2 envelope.
2. **Enrichment & Policy Check:** The durable runtime executes parallel read nodes fetching customer history from PostgreSQL and invoice metadata from NetSuite, persisting both results to the append-only journal.
3. **Mutating Step 1 (With Compensation):** A typed ERP connector places a hold on the customer's NetSuite credit ledger (`credit_hold_id: CH-9021`) and registers its deterministic compensation handler (`release_credit_hold(CH-9021)`).
4. **Mandatory HITL Gate:** Because refund amount > $5,000, the graph hits an `approval.gate` node. Execution journals a `SUSPENDED_HITL` state, releases the worker slot (zero idle compute), and renders a schema-driven approval view in the Finance queue.
5. **Review & Resume:** Six hours later, a Finance Controller inspects the evidence, edits the approved partial amount, and clicks **Approve**. The runtime validates the signed actor JWT, logs the audit event, and resumes execution.
6. **Downstream Failure & LIFO Rollback:** The downstream payout gateway returns a permanent `422 Account Closed` error. The Saga Engine automatically executes registered compensations in reverse order (`release_credit_hold(CH-9021)`), records `COMPENSATED`, and alerts Ops via Slack with a clickable Visual Inspector link.

#### Journey 2: Prompt-to-Graph Co-Building with Sandbox Dry-Run & GitOps PR Promotion

1. **Prompt Authoring:** A RevOps builder opens WASP Studio and enters: *"When a HubSpot deal hits Closed Won, enrich the account via Clearbit, draft an onboarding email with Claude using strict JSON output, pause for AE approval, and create a Jira onboarding epic."*
2. **Canonical IR Generation:** The Co-Builder Compiler emits a typed IR patch referencing curated HubSpot, Clearbit, Anthropic, HITL, and Jira nodes, auto-wiring upstream JSON fields and referencing `vault://revops/hubspot_oauth` without exposing secret values.
3. **Scoped Refinement:** The builder selects only the Clearbit node and prompts: *"Add a 5 req/sec rate limit and fallback to a static enrichment defaults object on 429."* The compiler patches only that subgraph, leaving surrounding nodes untouched.
4. **Sandbox Simulation & Auto-Fix:** The builder clicks **Simulate**. WASP executes the graph against mock payloads in an isolated sandbox, detects a missing `priority` enum field on the Jira node, and proposes a one-click mapping fix.
5. **Diff Review & PR Promotion:** The builder inspects the Visual Node Diff, Git YAML Diff, permission scope delta, and estimated $0.014/run LLM cost, then clicks **Create Pull Request**. CI runs deterministic contract tests, a Platform Engineer approves the PR, and immutable promotion deploys the signed artifact from Dev -> Staging -> Prod.

#### Journey 3: Permission-Aware Internal Document RAG Pipeline

1. **Document Ingestion:** A scheduled SharePoint/Confluence connector detects updated HR and Legal PDFs, hashes content, and writes raw blobs to customer S3 (`s3://corp-wasp-docs/...`), passing only URIs through the workflow journal.
2. **Parsing & ACL Indexing:** A containerized Python task parses text, splits chunks, generates embeddings via an internal VPC vLLM endpoint, and upserts vectors into Qdrant alongside mandatory indexed metadata (`tenant_id`, `allowed_group_ids`, `classification_tier`).
3. **Authorized Query Execution:** An employee asks a policy question through an Auto-UI intake form. WASP resolves the user's OIDC/SCIM group claims (`["eng-india", "ft-employee"]`).
4. **Pre-Filtered Hybrid Search:** The Retrieval Service constructs a mandatory pre-filter (`tenant_id == "acme" AND allowed_group_ids INTERSECTS user_groups`) enforced at the vector index level before nearest-neighbor traversal—guaranteeing unauthorized Legal documents are never retrieved or scored.
5. **PII Redaction & Cited Synthesis:** Retrieved chunks pass through the Presidio PII redactor before calling the LLM router, which returns a strict JSON-schema response containing citations and confidence scores, verified against the user's token budget.

#### Journey 4: Scheduled Pass-by-Reference Batch ETL DAG with Partition Backfill

1. **Cron Trigger:** A nightly `02:00 UTC` schedule triggers a data pipeline for partition `dt=2026-12-12`.
2. **Extract & Pointer Handoff:** A containerized Rust extractor pulls 18 GB of clickstream logs from Kafka/S3, writes Parquet shards to `s3://lake-bronze/dt=2026-12-12/part-*.parquet`, and emits a compact 2 KB JSON manifest of URI pointers to the WASP journal.
3. **Dynamic Parallel Fan-Out:** A `map.parallel` node reads the manifest and spawns 32 isolated OCI DuckDB/Python workers capped at concurrency=8 to aggregate metrics per region, writing results to `s3://lake-silver/`.
4. **Failure & Partition Backfill:** Shard 19 fails due to corrupt UTF-8 records. The operator patches the parser script via GitOps, opens the Visual Execution Inspector, and triggers a deterministic replay solely for Shard 19 (reusing memoized outputs for Shards 1–18 and 20–32) followed by a 7-day partition backfill range.

---

## 4. Functional Requirements & Capability Specification

Requirements are prioritized as **P0** (Launch MVP), **P1** (Enterprise GA), and **P2** (Scale & Regulated Expansion).

### Pillar 1: Visual Drag-and-Drop Workflow Canvas & Connectors

| ID | Pillar | Requirement Description | Priority | Acceptance Criteria | Failure / Edge-Case Behavior |
| --- | --- | --- | --- | --- | --- |
| `REQ-001` | P1 | Visual node canvas supporting event triggers, HTTP webhooks, cron schedules, `if/switch` branching, `for/while` bounded loops, parallel fan-out/join, HTTP calls, and SQL queries. | P0 | Users assemble, connect, and validate a 50-node graph at 60 FPS with real-time port type checking. | Invalid edge type connections are rejected immediately with inline JSON Schema mismatch diagnostics. |
| `REQ-002` | P1 | Curated connector catalog for relational DBs (Postgres, MySQL, Snowflake), CRMs (Salesforce, HubSpot), payments (Stripe), and messaging (Slack, Teams, SMTP). | P0 | Minimum 30 versioned connectors with typed input/output schemas and automated contract test suites. | Deprecated connector versions remain executable for pinned workflows; new flows display deprecation warnings. |
| `REQ-003` | P1 | Automated typed-node importer for OpenAPI 3.1.1 specs, REST/GraphQL webhooks, and MCP (2026-07-28) servers (`server/discover`). | P0 | Uploading a valid OpenAPI 3.1.1 JSON/YAML or MCP endpoint generates typed canvas nodes within 5 seconds. | Spec parse failures or unsupported `$ref` cycles return line-numbered validation errors without partial registration. |
| `REQ-004` | P1 | Managed OAuth 2.1 (PKCE) token lifecycle with automated background refresh, cursor/offset pagination engine, and idempotency key injection. | P0 | Expired access tokens refresh automatically with distributed mutex locking; paginated endpoints stream up to configured page cap. | Refresh token revocation transitions connection state to `AUTH_EXPIRED`, pauses affected runs, and alerts connection owners. |
| `REQ-005` | P1 | Visual JSON payload mapper allowing drag-to-map field wiring, JSONPath/CEL expressions, and type coercion previews across upstream/downstream nodes. | P0 | Expression previews evaluate deterministically against sample payloads in <100 ms. | Missing optional fields evaluate to explicit `null` or configured defaults; missing required fields fail pre-flight validation. |
| `REQ-006` | P1 | Schema-driven Auto-UI generating webhook trigger forms, operator launch screens, and HITL approval/edit views directly from workflow I/O JSON Schemas. | P1 | Publishing a workflow with an input JSON Schema renders an RBAC-protected intake form automatically with zero frontend code. | Unsupported custom JSON Schema keywords degrade gracefully to raw validated JSON textarea input with schema error banners. |

### Pillar 2: Prompt-Based Workflow Co-Builder

| ID | Pillar | Requirement Description | Priority | Acceptance Criteria | Failure / Edge-Case Behavior |
| --- | --- | --- | --- | --- | --- |
| `REQ-007` | P2 | Natural-language prompt compiler generating complete typed workflows from registered triggers, connectors, control-flow nodes, model blocks, and saga compensations. | P0 | Plain-text prompt compiles to valid Canonical IR passing schema validation on >=95% of benchmark scenarios within 2 repair passes. | Unrecognized external systems prompt the user to import an OpenAPI/MCP spec or fall back to a typed HTTP node. |
| `REQ-008` | P2 | Single Canonical Graph IR synchronization between visual canvas edits, chat co-builder patches, and Git files with checksum-locked manual code-node protection. | P0 | Editing a node visually updates Co-Builder context immediately; Co-Builder patch attempts against `locked: true` code blocks are blocked at compiler level. | Checksum mismatch or concurrent edit triggers an optimistic concurrency conflict (`409 Conflict`) requiring merge resolution. |
| `REQ-009` | P2 | Scoped node and subgraph editing enabling targeted natural-language edits on selected nodes, branches, or error handlers without mutating unselected graph nodes. | P0 | AST/IR patch validator verifies zero mutations to nodes outside the declared `scope_node_ids` set (except adjacent edge re-wiring). | Any proposed patch mutating out-of-scope nodes is automatically rejected by the IR Patch Guard before UI presentation. |
| `REQ-010` | P2 | Smart payload wiring and credential discovery auto-mapping compatible JSON schemas and binding environment-agnostic secret URIs (`secret://...`). | P1 | Ambiguous field mappings or unbound credentials trigger structured inline clarification prompts rather than hallucinated placeholders. | Unresolved secret references prevent deployment (`PUBLISH_BLOCKED`) while permitting sandbox mock dry-runs. |
| `REQ-011` | P2 | Isolated sandbox simulation and guided auto-fix executing generated or edited workflows against mock payloads with step-by-step I/O trace inspection. | P1 | Dry-run completes with external side-effect connectors stubbed; schema/expression errors yield targeted JSON Patch fix suggestions. | Infinite-loop or timeout dry-runs terminate at 30-second sandbox ceiling and report the offending node ID. |
| `REQ-012` | P2 | Pre-acceptance visual node diff, underlying Git/IR YAML diff, permission scope delta, and estimated per-run compute/token cost calculator. | P1 | Every Co-Builder proposal displays added/modified/removed nodes, new OAuth/RBAC scopes, and min/max USD cost estimates before `Apply`. | Cost estimate exceeding workspace policy budget flags a mandatory warning or blocks acceptance if hard policy is enabled. |

### Pillar 3: Governed Model & Agent Orchestration

| ID | Pillar | Requirement Description | Priority | Acceptance Criteria | Failure / Edge-Case Behavior |
| --- | --- | --- | --- | --- | --- |
| `REQ-013` | P3 | Multi-provider LLM router supporting OpenAI, Anthropic, Google Gemini, self-hosted vLLM, and local Ollama with latency/error circuit breakers and ordered fallback chains. | P0 | Provider 429/5xx or timeout > configured SLA fails over automatically to secondary provider within 500 ms using normalized message payloads. | If all providers in fallback chain fail or trip circuit breakers, node records `MODEL_PROVIDER_EXHAUSTED` and routes to error/DLQ branch. |
| `REQ-014` | P3 | Native constrained decoding and post-call JSON Schema validation for structured outputs and deterministic tool calling across supported providers. | P0 | 100% of returned structured outputs validate against declared JSON Schema before advancing to downstream nodes. | Provider refusal (`stop_reason: refusal`) or schema violation triggers bounded repair retry (max 2) before routing to deterministic failure edge. |
| `REQ-015` | P3 | Bounded multi-agent orchestration nodes supporting supervisor-worker routing, parallel specialist workers, and typed shared blackboard state inside graph bounds. | P1 | Every agent node mandates explicit `max_iterations`, `max_tool_calls`, and `timeout_seconds` fields at compile time. | Hitting iteration/tool limits halts loop deterministically and emits partial state to the `on_bound_exceeded` branch. |
| `REQ-016` | P3 | Mandatory durable HITL approval gates pausing execution prior to mutating external writes, financial actions, or policy-flagged operations with zero idle compute. | P0 | Suspended runs consume 0 worker CPU/memory; reviewers inspect evidence, edit allowed payload fields, and approve/reject with signed audit attribution. | Approval timeout triggers configurable escalation (re-assign reviewer, auto-reject, or trigger compensation path). |
| `REQ-017` | P3 | Permission-aware RAG pipeline with pluggable parsing, chunking, hybrid retrieval, and mandatory index-level ACL pre-filtering across pgvector, Qdrant, Pinecone, and Weaviate. | P1 | Retrieval engine rejects any query lacking a verified `tenant_id` and principal ACL filter; post-filtering is disabled by architecture. | Vector store missing required ACL payload index (e.g., Qdrant strict mode error) aborts query with `ACL_INDEX_MISSING` rather than falling back to unfiltered search. |
| `REQ-018` | P3 | Pre-call PII detection and reversible/irreversible redaction pipeline plus hard per-run and per-tenant token, cost, and iteration circuit breakers. | P1 | Configured PII classes (SSN, PAN, email, phone) are masked via Presidio + regex rules prior to external LLM egress; budget exhaustion halts execution immediately. | PII redactor service outage fails closed (`BLOCK_EXTERNAL_EGRESS`) for regulated workspaces rather than leaking raw text. |

### Pillar 4: Durable Execution & Fault-Tolerant Runtime

| ID | Pillar | Requirement Description | Priority | Acceptance Criteria | Failure / Edge-Case Behavior |
| --- | --- | --- | --- | --- | --- |
| `REQ-019` | P4 | Append-only crash-proof step journaling persisting state transitions, idempotency keys, and memoized outputs at every node boundary for runs lasting milliseconds to months. | P0 | Killing a worker process mid-workflow resumes execution on another worker from the last committed step with zero duplicate side effects. | Uncommitted in-flight step exceeds lease TTL and is reclaimed by lease reaper using the deterministic step idempotency key. |
| `REQ-020` | P4 | First-class LIFO Saga Compensation engine binding deterministic rollback nodes to mutating steps and executing reverse-order compensations on downstream terminal failures. | P0 | On terminal failure at Step N, all completed mutating steps N-1..1 execute compensations sequentially in strict LIFO order. | If a compensation step itself fails after exhausting retries, workflow enters `COMPENSATION_FAILED` and raises a critical PagerDuty/DLQ incident. |
| `REQ-021` | P4 | Durable sleep timers (`sleep_until`, `delay`) persisted in the scheduler table without occupying worker threads or memory. | P0 | 100,000 concurrently sleeping workflows consume zero sandbox worker slots and wake within +/- 2 seconds of scheduled timestamp. | Clock skew across nodes is mitigated via centralized PostgreSQL DB clock (`now()`) as single timer authority. |
| `REQ-022` | P4 | Native event buffering, per-tenant fair queuing (Weighted Fair Queuing / Deficit Round Robin), concurrency caps, outbound rate limiting, exponential backoff with jitter, and DLQs. | P1 | A noisy tenant submitting 10,000 burst runs cannot starve another tenant's P95 dispatch latency beyond SLO thresholds. | Poison messages exceeding retry budget route cleanly to tenant-scoped DLQ with full error stack and input snapshot for batch replay. |

### Pillar 5: Sandboxed Code Nodes & Batch Data Orchestration

| ID | Pillar | Requirement Description | Priority | Acceptance Criteria | Failure / Edge-Case Behavior |
| --- | --- | --- | --- | --- | --- |
| `REQ-023` | P5 | Inline sandboxed Python, TypeScript, and SQL script nodes with deterministic lockfile dependency caching, CPU/RAM/wall-clock quotas, egress allowlists, and typed I/O contracts. | P0 | Untrusted script attempting host filesystem escape, fork bomb, or unauthorized egress is blocked by sandbox boundary and terminated cleanly. | OOM or timeout kills the isolated microVM/gVisor/isolate container and records `SANDBOX_RESOURCE_EXCEEDED` without impacting co-located workers. |
| `REQ-024` | P5 | Containerized polyglot task runners dispatching Go, Rust, or custom ML/data OCI images as ephemeral K8s Jobs or external polling workers. | P1 | Custom OCI image executes with injected OIDC workload identity, mounted input manifest, and structured output capture. | Image pull failure or non-zero exit code captures stderr tail (up to 64 KB) into journal and applies configured retry policy. |
| `REQ-025` | P5 | Pass-by-reference batch and scheduled DAGs supporting cron/event triggers, dynamic parallel fan-out, partition backfills, and dataset lineage via object-storage URI pointers. | P1 | Any payload > 256 KB is automatically offloaded to object storage as a SHA-256 verified URI pointer; journal rows stay under 64 KB. | Checksum mismatch on artifact read aborts downstream task with `ARTIFACT_INTEGRITY_ERROR`. |

### Pillar 6: Cloud-Agnostic Infrastructure, Observability & GitOps

| ID | Pillar | Requirement Description | Priority | Acceptance Criteria | Failure / Edge-Case Behavior |
| --- | --- | --- | --- | --- | --- |
| `REQ-026` | P6 | Container-first deployment via Docker Compose (single-node) and Kubernetes Helm chart (HA multi-AZ, BYOC VPC, and air-gapped offline OCI registries). | P0 | Identical workflow IR executes identically on local Docker Compose and multi-AZ EKS/GKE/AKS/on-prem clusters with zero node rewrites. | Air-gapped boot fails fast if any image digest is unpinned or external internet egress is attempted. |
| `REQ-027` | P6 | Pluggable provider adapters for object storage (S3, GCS, Azure Blob, MinIO), secret vaults (HashiCorp Vault, Cloud KMS, env/K8s), state/queue (Postgres, Redis, Kafka), and models. | P1 | Swapping S3 to MinIO or Vault to AWS KMS requires only Helm/config YAML changes and zero workflow IR edits. | Adapter health check failure prevents pod readiness probe from accepting traffic. |
| `REQ-028` | P6 | Visual Execution Inspector with per-node payload inspection, deterministic checkpoint replay from any memoized node, DLQ batch replay, and native OTLP 1.12.0 telemetry. | P0 | Operator replays a failed run from Step 4 with patched input; Steps 1–3 return memoized outputs without re-calling external APIs. | Replaying a workflow whose IR schema broke compatibility with old memoized payloads prompts explicit input migration or fresh run. |
| `REQ-029` | P6 | Bidirectional GitOps sync, automated CI contract/sandbox tests, immutable Dev -> Staging -> Prod promotion with instant rollback, SSO/SCIM, RBAC/ABAC, and tamper-evident audit logs. | P1 | Merging a PR triggers signed immutable release artifact creation; rollback restores previous pinned workflow version in <5 seconds. | Audit log hash-chain verification failure triggers immediate SIEM integrity alert (`AUDIT_CHAIN_TAMPER_DETECTED`). |

---

## 5. Canonical Workflow Intermediate Representation (IR) & Co-Builder Compiler

### 5.1 Canonical IR Schema Specification

Every WASP workflow compiles to and serializes as a deterministic JSON/YAML Canonical IR (`wasp.ir/v1`). The graph permits DAG topologies plus **explicitly bounded cyclic edges** (restricted solely to `loop.while` and `agent.supervisor` nodes with mandatory compile-time `max_iterations`).

```yaml
apiVersion: wasp.ir/v1
kind: Workflow
metadata:
  workflow_id: wf_refund_dispute_v1
  tenant_id: org_acme_prod
  version: "1.4.2"
  ir_hash: "sha256:9f84b2c1..."
  environment_bindings:
    secrets:
      - ref: "secret://finance/stripe_api_key"
      - ref: "secret://finance/netsuite_oauth"
policies:
  max_run_duration_sec: 604800        # 7 days (supports durable HITL sleep)
  max_total_cost_usd: 1.50            # Hard FinOps circuit breaker
  pii_redaction_profile: "strict-pci-hipaa"
  default_retry:
    max_attempts: 4
    initial_backoff_ms: 500
    max_backoff_ms: 30000
    jitter: "full"
inputs_schema:
  type: object
  required: [dispute_id, amount_cents, currency]
  properties:
    dispute_id: { type: string }
    amount_cents: { type: integer, minimum: 1 }
    currency: { type: string, enum: [USD, EUR, INR] }
nodes:
  - id: hold_credit
    type: connector.netsuite.credit_hold
    version: "2.3.0"
    auth_ref: "secret://finance/netsuite_oauth"
    idempotency_key_expr: "${run.id}:hold_credit:${inputs.dispute_id}"
    timeout_sec: 30
    inputs:
      dispute_id: "${inputs.dispute_id}"
      amount_cents: "${inputs.amount_cents}"
    compensation:
      node_type: connector.netsuite.release_credit_hold
      version: "2.3.0"
      auth_ref: "secret://finance/netsuite_oauth"
      inputs:
        hold_id: "${nodes.hold_credit.output.hold_id}"
  - id: custom_risk_score
    type: code.python
    runtime: "python3.12-sandbox"
    locked: true                      # Protected from Co-Builder overwrite
    code_sha256: "e3b0c44298fc1c14..."
    dependencies_lock_uri: "artifact://locks/risk_score_v2.lock"
    quotas: { cpu_millicores: 500, memory_mb: 256, wall_timeout_sec: 15 }
    output_schema:
      type: object
      required: [risk_score, reason]
      properties:
        risk_score: { type: number, minimum: 0, maximum: 1 }
        reason: { type: string }
    source_file: "./scripts/custom_risk_score.py"
  - id: finance_hitl
    type: hitl.approval
    assignee_groups: ["scim:finance-controllers"]
    timeout_sec: 259200               # 72 hours zero-compute suspension
    editable_fields: ["approved_amount_cents"]
    evidence_expr: "${nodes.custom_risk_score.output}"
edges:
  - from: trigger.webhook
    to: hold_credit
    condition: "true"
  - from: hold_credit
    to: custom_risk_score
    condition: "true"
  - from: custom_risk_score
    to: finance_hitl
    condition: "${inputs.amount_cents} >= 500000 || ${nodes.custom_risk_score.output.risk_score} > 0.7"

```

### 5.2 Synchronization & Checksum-Locking Protocol

1. **Optimistic Concurrency Control:** Every canvas action, Co-Builder prompt, or Git push carries `base_ir_hash`. The IR Service rejects stale writes with `409 Conflict` and produces a three-way structural merge diff.
2. **Code-Node Checksum Lock:** Any node with `type: code.*` authored or edited manually by an engineer sets `locked: true` and computes `code_sha256` over its script source and dependency lockfile. The Co-Builder Patch Validator strictly forbids RFC 6902 JSON Patch operations targeting `source_file`, `inline_code`, or `dependencies_lock_uri` of any locked node unless the user explicitly unlocks that node with an RBAC-authorized UI confirmation.
3. **Scoped Patch Isolation:** When a user highlights nodes `[N3, N4]` on the canvas and prompts the Co-Builder, the compiler receives `scope_node_ids: ["N3", "N4"]` plus read-only upstream/downstream JSON Schemas. The deterministic **IR Patch Guard** rejects any emitted JSON Patch touching node IDs outside `scope_node_ids` (permitting only edge reconnection on immediate boundary ports).
4. **Auto-Wiring & Credential Discovery:** The Schema Wire Resolver runs bidirectional type unification between upstream `output_schema` and downstream `inputs_schema`, binding exact/compatible fields automatically and surfacing an explicit **Missing Inputs / Credentials Checklist** for unresolved required fields or missing `secret://` bindings.
5. **Sandbox Simulation & Guided Auto-Fix:** Before commit, the Dry-Run Runner executes the proposed IR in an ephemeral sandbox where mutating connectors resolve to deterministic schema-compliant mock stubs. Expression or type failures feed back into a bounded 2-iteration Auto-Fix pass producing reviewable JSON Patches.
6. **Visual, Git & Cost Safety Diffs:** Every Co-Builder proposal renders four synchronized diff views prior to acceptance: (a) Canvas topology diff (green/amber/red nodes), (b) Canonical YAML Git diff, (c) Permission & Egress delta (new OAuth scopes, newly touched tables/domains), and (d) Static Token/Compute Cost delta.

### 5.3 Dual-Mode Authoring & Canonical IR Patch/Diff Lifecycle

```text
+-------------------+      +-----------------------+      +----------------------+
|  Visual Canvas UI |      | Prompt Co-Builder UI  |      |   Git Repository     |
| (Drag/Drop Edits) |      | (Full / Scoped Edit)  |      | (YAML + Code Files)  |
+---------+---------+      +-----------+-----------+      +----------+-----------+
          |                            |                             |
          | Typed Graph Delta          | NL Prompt + Scope IDs       | Webhook / PR Sync
          v                            v                             v
+---------------------------------------------------------------------------------+
|                         CANONICAL IR COMPILER & PATCH GUARD                     |
|  1. Schema & Type Validator   2. Checksum-Lock Enforcer   3. Scope BoundaryChk  |
|  4. Auto-Wire & Secret Binder 5. Static Cost & Permission Scope Diff Engine     |
+--------------------------------------+------------------------------------------+
                                       | Proposed RFC 6902 Patch + Base IR Hash
                                       v
                         +---------------------------+
                         |  Isolated Sandbox Dry-Run |<----+
                         |  (Mock Stubs + I/O Trace) |     | Guided Auto-Fix Patch
                         +-------------+-------------+     | (Max 2 Passes)
                                       |                   |
                             Pass? ----+---- Fail ---------+
                               |
                               v
         +-------------------------------------------+
         | Human Review: Visual + Git + Cost + Scope |
         |   [ Accept & Commit ]   [ Reject Patch ]  |
         +---------------------+---------------------+
                               |
                               v
         +-------------------------------------------+
         |  Immutable IR Version Store + Git Commit  |
         +-------------------------------------------+

```

---

## 6. System Architecture & Component Specification

### 6.1 Control Plane vs. Data/Execution Plane Separation

WASP enforces strict architectural separation between the **Control Plane** (authoring, identity, compilation, metadata, and governance) and the **Data/Execution Plane** (durable orchestration, payload storage, sandboxed execution, model routing, and secret decryption). In Hybrid BYOC deployments, zero customer workflow payloads, database rows, or credentials traverse the Control Plane.

#### Control Plane Components

* **API Gateway & Ingress:** Envoy-based reverse proxy terminating TLS 1.3, enforcing OIDC/SAML JWT validation, mTLS for internal services, per-tenant API rate limits, and routing REST/WebSocket/gRPC traffic.
* **Studio Web App & Auto-UI Renderer:** TypeScript/React SPA serving the visual node canvas, execution inspector, diff viewer, and dynamically rendered JSON-Schema forms/HITL queues.
* **Co-Builder & IR Compiler Service:** Translates natural language into Canonical IR patches, enforces checksum locks and scope boundaries, executes static cost/permission diffing, and coordinates sandbox dry-runs.
* **Connector & Schema Registry:** Stores versioned curated connectors, OpenAPI 3.1.1 / GraphQL / MCP (2026-07-28) generated typed schemas, and OAuth 2.1 client metadata.
* **IAM, RBAC/ABAC & Audit Service:** Integrates SAML 2.0, OIDC, and SCIM 2.0 (including RFC 9865 cursor pagination), evaluates policy rules (OPA/Rego), and writes hash-chained immutable audit logs.
* **GitOps Sync Controller:** Performs bidirectional deterministic YAML/code serialization with GitHub, GitLab, and Bitbucket, verifies signed CI attestations, and promotes immutable artifacts across Dev -> Staging -> Prod.

#### Data/Execution Plane Components

* **Webhook & Event Ingress Service:** Receives external HTTP webhooks and CloudEvents v1.0.2 messages, verifies HMAC/mTLS signatures, deduplicates via idempotency keys, and enqueues triggers.
* **Durable Orchestrator Core:** Stateless horizontally scaled Rust/Go service executing graph transitions, managing append-only step journals, LIFO saga rollbacks, durable timers, and checkpoint replays.
* **Fair Queue & Traffic Shaper:** Manages tenant-partitioned queues (PostgreSQL `SKIP LOCKED` for standard tier; Redis/Kafka adapter for high-throughput tier), Deficit Round Robin (DRR) scheduling, distributed concurrency semaphores, outbound rate limiters, and DLQs.
* **Sandboxed Code Workers:** Execute inline Python, TypeScript, and SQL nodes inside hardware-isolated Firecracker microVMs (bare-metal/KVM hosts) or gVisor Sentry containers (standard K8s nodes), plus V8 isolates for lightweight pure-TS transforms.
* **Polyglot OCI Task Runner:** Dispatches Go, Rust, and heavy ML/data container workloads as ephemeral Kubernetes Jobs or routes jobs to customer-hosted external worker pools polling via mTLS gRPC.
* **Governed Model Router & PII Guard:** Normalizes multi-provider LLM calls (OpenAI, Anthropic, Gemini, vLLM, Ollama), runs pre-call Presidio + deterministic regex PII redaction, enforces JSON Schema decoding, tracks real-time token spend, and trips FinOps circuit breakers.
* **ACL-Enforced Retrieval Service:** Connects to customer-owned pgvector, Qdrant, Pinecone, or Weaviate instances, injecting mandatory index-level tenant and principal ACL pre-filters on every vector/hybrid query.

### 6.2 Internal Communication Protocols

| Boundary | Protocol & Encoding | Transport Security | Semantics |
| --- | --- | --- | --- |
| Studio / External Clients -> API Gateway | HTTPS/2 (REST JSON + WebSockets) | TLS 1.3 + OIDC JWT | Request/Response + live execution streaming |
| Control Plane <-> Data Plane (BYOC) | gRPC / Protobuf (Outbound-only tunnel from VPC) | mTLS (SPIFFE/SPIRE short-lived X.509) | Metadata/IR push & heartbeat only; zero raw payloads |
| Orchestrator <-> Workers / Model Router | gRPC / Protobuf | mTLS | Lease-based task dispatch, heartbeat, idempotent completion |
| Event Ingress -> Durable Orchestrator | CloudEvents v1.0.2 (JSON/Protobuf) | mTLS | At-least-once delivery with idempotency deduplication |
| All Services -> Telemetry Backend | OpenTelemetry OTLP 1.12.0 (gRPC/HTTP) | TLS 1.3 / mTLS | W3C Trace Context (`traceparent`/`tracestate`/`baggage`) |

### 6.3 End-to-End WASP System Architecture

```text
+-----------------------------------------------------------------------------------------+
|                                     CONTROL PLANE                                       |
|  +---------------+  +------------------+  +-------------------+  +-------------------+  |
|  | Visual Studio |  | Co-Builder & IR  |  | Connector / MCP / |  | IAM (SAML/OIDC/   |  |
|  | & Auto-UI SPA |  | Compiler Service |  | OpenAPI Registry  |  | SCIM) + Audit Log |  |
|  +-------+-------+  +--------+---------+  +---------+---------+  +---------+---------+  |
|          |                   |                      |                      |            |
|          +-------------------+----------------------+----------------------+            |
|                                         |  +-----------------------------------------+  |
|                                         |  | GitOps Sync & CI/CD Promotion Engine    |  |
|                                         v  +-----------------------------------------+  |
|                        +------------------------------------+                           |
|                        |  API Gateway (Envoy, TLS 1.3/mTLS) |                           |
|                        +-----------------+------------------+                           |
+------------------------------------------|----------------------------------------------+
                                           | Metadata / Signed IR Only (mTLS gRPC)
+------------------------------------------|----------------------------------------------+
|                                 DATA / EXECUTION PLANE                                  |
|  +------------------+  +-----------------v-----------------+  +----------------------+  |
|  | Webhook / Event  |->|    Durable Orchestrator Core      |->| Fair Queue & Traffic |  |
|  | Ingress (CE 1.0) |  | (Journal, Saga LIFO, Timers, HITL)|  | Shaper (DRR, RL, DLQ)|  |
|  +------------------+  +---+-------------+-------------+---+  +----------+-----------+  |
|                            |             |             |                 |              |
|        +-------------------+             |             +---------+       |              |
|        v                                 v                       v       v              |
|  +-------------------+   +-----------------------------+   +-------------------------+  |
|  | Governed Model    |   | ACL-Enforced Retrieval Svc  |   | Sandboxed Code Workers  |  |
|  | Router + PII Red. |   | (Mandatory Pre-Filter RAG)  |   | (Firecracker/gVisor/OCI)|  |
|  +---------+---------+   +--------------+--------------+   +------------+------------+  |
+------------|----------------------------|-------------------------------|---------------+
             |                            |                               |
             v                            v                               v
+-----------------------------------------------------------------------------------------+
|                         PLUGGABLE INFRASTRUCTURE ADAPTERS                               |
|  [State/Queue: Postgres/Redis/Kafka]  [Storage: S3/GCS/Blob/MinIO]                      |
|  [Secrets: Vault/Cloud KMS/K8s]       [Vectors: pgvector/Qdrant/Pinecone/Weaviate]      |
|  [Models: OpenAI/Anthropic/Gemini/vLLM/Ollama]  [Telemetry: OTLP 1.12.0]                |
+-----------------------------------------------------------------------------------------+

```

### 6.4 Control Plane vs. Customer VPC Data Plane Boundary (BYOC Mode)

```text
+-------------------------------------+       +-------------------------------------------+
|      WASP MANAGED CONTROL PLANE     |       |          CUSTOMER VPC (BYOC)              |
|                                     |       |                                           |
|  +-------------------------------+  |       |  +-------------------------------------+  |
|  | Studio UI / Co-Builder / IAM  |  |       |  | Data Plane Agent (Outbound mTLS)    |  |
|  +---------------+---------------+  |       |  +------------------+------------------+  |
|                  |                  |       |                     |                     |
|  +---------------v---------------+  |       |  +------------------v------------------+  |
|  | Signed IR Bundle & Metadata   |<-+-mTLS--+--| Orchestrator + Sandbox Workers      |  |
|  | (NO Payloads, NO Secrets)     |  |Tunnel |  | + PII Guard + Model/RAG Routers     |  |
|  +-------------------------------+  |       |  +----+-------------+-------------+----+  |
|                                     |       |       |             |             |       |
+-------------------------------------+       |       v             v             v       |
                                              |  +---------+   +---------+   +---------+  |
  * Zero inbound firewall ports opened        |  |Customer |   |Customer |   |Customer |  |
    into Customer VPC.                        |  |Postgres |   |Vault/KMS|   |S3/Vector|  |
  * Browser Inspector fetches raw payloads    |  |Journal  |   |Secrets  |   |DB/vLLM  |  |
    directly from VPC via private/VPN proxy.  |  +---------+   +---------+   +---------+  |
                                              +-------------------------------------------+

```

---

## 7. Durable Execution Engine, State Journaling & Saga Runtime

### 7.1 Append-Only Step Journal Data Model

Execution durability is backed by an append-only partitioned relational journal (`workflow_journal_events`) stored in PostgreSQL (primary authoritative log). Unlike Temporal's 51,200-event / 50 MB single-history ceiling (verified in Phase 1), WASP enforces pass-by-reference blob offloading (>256 KB automatically stored in Object Storage) and supports deterministic checkpoint compaction for multi-month loops.

| Column | Type | Purpose |
| --- | --- | --- |
| `tenant_id` | `UUID` | Mandatory partition & Row-Level Security (RLS) isolation key |
| `run_id` | `UUID` | Unique workflow execution identifier |
| `seq_no` | `BIGINT` | Monotonic per-run sequence number (enforces strict ordering via unique constraint) |
| `step_id` | `TEXT` | Canonical IR node ID + iteration index (e.g., `map_shard[19]`) |
| `event_type` | `ENUM` | `RUN_STARTED`, `STEP_SCHEDULED`, `STEP_COMPLETED`, `STEP_FAILED`, `COMP_REGISTERED`, `COMP_EXECUTED`, `SLEEP_SET`, `HITL_SUSPENDED`, `HITL_RESUMED` |
| `idempotency_key` | `TEXT` | Deterministic key (`sha256(run_id:step_id:attempt_epoch)`) propagated to downstream APIs |
| `ir_version_hash` | `TEXT` | Pinned immutable IR version for replay compatibility checks |
| `payload_inline` | `JSONB` | Memoized input/output JSON when `<= 256 KB` (NULL if offloaded) |
| `payload_uri` | `TEXT` | Signed object-storage URI pointer (`s3://...`) + `payload_sha256` when `> 256 KB` |
| `cost_micros` | `BIGINT` | Attributed model/compute cost in micro-USD for FinOps aggregation |
| `recorded_at` | `TIMESTAMPTZ` | Authoritative database commit timestamp |

### 7.2 Deterministic Replay & Crash Recovery Mechanics

1. **Commit-Before-Advance:** Workers submit step results via `CompleteStep(run_id, step_id, lease_token, result)`. The Orchestrator atomically verifies the active lease, inserts `STEP_COMPLETED`, advances the graph frontier, and enqueues successor steps inside a single ACID transaction.
2. **Worker Crash & Lease Reclamation:** Every claimed step receives a 30-second lease extended via worker heartbeats. If a worker crashes or is evicted during a Kubernetes rolling deploy, the lease expires; the Lease Reaper transitions the step back to `PENDING`, incrementing `attempt_count`. Downstream connectors receive the identical `idempotency_key`, preventing duplicate side effects.
3. **Versioned Code Deployments:** Running workflows stay pinned to the `ir_version_hash` active at `RUN_STARTED`. Newly deployed IR versions apply only to new runs unless an operator triggers an explicit migrated checkpoint replay.

### 7.3 First-Class LIFO Saga Compensation Engine

1. **Registration:** Immediately upon committing `STEP_COMPLETED` for any node declaring a `compensation` block, the Orchestrator appends a `COMP_REGISTERED` entry onto the run's persisted compensation stack containing the frozen compensation input bindings.
2. **Trigger Condition:** When a downstream step hits a non-retryable terminal error (e.g., HTTP 422, policy rejection, HITL rejection, or exhausted retry budget), the workflow transitions from `RUNNING` to `COMPENSATING`.
3. **LIFO Execution:** The Orchestrator pops registered compensations in strict reverse order (`N-1` down to `1`). Each compensation runs as a durable step with its own idempotency key and retry policy (default: 10 attempts, exponential backoff up to 5 minutes).
4. **Escalation on Compensation Failure:** If a compensation exhausts retries, the run enters `COMPENSATION_FAILED`, freezes remaining rollback actions to prevent partial corruption, writes a high-severity alert to the DLQ and PagerDuty/webhook sink, and exposes a manual **Retry Compensation / Mark Resolved** action in the Visual Inspector.

### 7.4 Durable Sleep Timers & Zero-Compute HITL Suspension

* **Durable Timers:** A `timer.sleep` node writes a row to `scheduled_timers(wake_at, run_id, step_id)` and immediately releases its worker slot. A lightweight timer poller claims due timers using `FOR UPDATE SKIP LOCKED` against database `now()`.
* **HITL Suspension:** An `hitl.approval` node commits `HITL_SUSPENDED`, emits a notification event (Slack, email, webhook), inserts a pending review record into the Auto-UI approval queue, and frees all compute resources. Upon reviewer action, the API validates the reviewer's RBAC/ABAC group membership, verifies edits against the node's `editable_fields` JSON Schema, commits `HITL_RESUMED`, and re-enqueues the downstream step.

### 7.5 Traffic Shaping, Fair Queuing & DLQ Operations

* **Per-Tenant Fair Queuing:** To prevent noisy-neighbor starvation, the Queue Scheduler runs **Deficit Round Robin (DRR)** across active tenant buckets weighted by tier allocation, layered over PostgreSQL partitioned queues (up to ~5,000 steps/sec per primary cluster) or Redis/Kafka adapters for high-volume clusters (>50,000 steps/sec).
* **Concurrency & Outbound Rate Limiting:** Workflow and connector nodes support distributed concurrency semaphores (e.g., max 10 concurrent NetSuite calls per tenant) and token-bucket outbound rate limiters (e.g., 5 req/sec per API credential) backed by Redis Lua scripts or PostgreSQL advisory leases.
* **Exponential Backoff with Full Jitter:** Retry delay calculates as `random(0, min(max_backoff, initial_backoff * 2^attempt))`, honoring upstream `Retry-After` HTTP headers when present.
* **Dead-Letter Queue (DLQ):** Terminal failures route to a tenant-isolated DLQ table storing full error classification, stack traces, and input pointers. Operators can filter DLQ items by error code or node ID and execute bulk rate-limited batch replays after fixing downstream incidents.

### 7.6 Workflow & Node Durable State Machine

```text
                       +-----------+
                       |  QUEUED   |
                       +-----+-----+
                             | Claim Lease (DRR Fair Queue)
                             v
                       +-----------+    Timer / HITL Gate     +--------------------+
            +--------->|  RUNNING  |------------------------->|  SUSPENDED_WAIT    |
            |          +--+--+--+--+                          | (0 Worker Compute) |
            |             |  |  |                             +---------+----------+
  Retryable |     Success |  |  | Terminal Error                        | Wake / Approve
  Error     |             |  |  | (Has Compensations)                   |
  (Backoff) |             v  |  +--------------------------+            |
            |     +-------+--+-+                           |            |
            +-----+ STEP_RETRY |                           v            |
                  +------------+                  +-----------------+   |
                                                  |  COMPENSATING   |<--+ (On Reject)
                  +------------+                  |  (LIFO Stack)   |
                  | COMPLETED  |<-- All Nodes OK  +--------+--------+
                  +------------+                           |
                                             +-------------+-------------+
                                             | All OK                    | Comp Exhausted
                                             v                           v
                                      +-------------+          +---------------------+
                                      | COMPENSATED |          | COMPENSATION_FAILED |
                                      +-------------+          |   (DLQ + Incident)  |
                                                               +---------------------+

```

### 7.7 LIFO Saga Compensation Execution Sequence

```text
Orchestrator          Journal DB          Step 1 (ERP Hold)    Step 2 (CRM Lock)    Step 3 (Payout)
     |                     |                      |                    |                   |
     |-- Exec Step 1 ----->|                      |                    |                   |
     |-- Call Hold ------------------------------->|                    |                   |
     |<-- OK (CH-9021) ----------------------------|                    |                   |
     |-- Append STEP_OK + COMP_REG(Release CH) --->|                    |                   |
     |                     |                      |                    |                   |
     |-- Exec Step 2 ----->|                      |                    |                   |
     |-- Call Lock ---------------------------------------------------->|                   |
     |<-- OK (LK-441) --------------------------------------------------|                   |
     |-- Append STEP_OK + COMP_REG(Unlock LK) ---->|                    |                   |
     |                     |                      |                    |                   |
     |-- Exec Step 3 ----->|                      |                    |                   |
     |-- Call Payout ---------------------------------------------------------------------->|
     |<-- HTTP 422 Account Closed (Terminal) -----------------------------------------------|
     |-- Append STEP_FAIL + State=COMPENSATING --->|                    |                   |
     |                     |                      |                    |                   |
     |== POP LIFO #1 ======|                      |                    |                   |
     |-- Call Unlock(LK-441) [IdemKey] -------------------------------->|                   |
     |<-- OK -----------------------------------------------------------|                   |
     |-- Append COMP_EXECUTED(#1) ---------------->|                    |                   |
     |                     |                      |                    |                   |
     |== POP LIFO #2 ======|                      |                    |                   |
     |-- Call Release(CH-9021) [IdemKey] --------->|                    |                   |
     |<-- OK --------------------------------------|                    |                   |
     |-- Append COMP_EXECUTED(#2) + COMPENSATED -->|                    |                   |

```

---

## 8. Governed Model Orchestration, Retrieval & Safety Architecture

### 8.1 Multi-Provider LLM Router & Structured Output Enforcement

The **Governed Model Router** exposes one unified internal gRPC contract across OpenAI, Anthropic, Google Gemini, self-hosted vLLM, and local Ollama endpoints:

* **Provider Capability Adapters:**
* **OpenAI:** Uses native JSON Schema structured outputs and strict tool definitions via REST API.
* **Anthropic Claude:** Uses `output_config.format` (`type: "json_schema"`) and `strict: true` tool schemas; explicitly traps `stop_reason: "refusal"` (which bypasses schema constraints per Anthropic documentation) and routes it to the deterministic refusal edge.
* **Google Gemini:** Uses `response_format` with `mime_type: "application/json"` and `tool_choice: "validated"` for schema-enforced function calling; sets `store=false` in stateless enterprise modes to prohibit provider-side conversation persistence.
* **Self-Hosted vLLM:** Routes to OpenAI-compatible endpoints using `xgrammar` or `guidance` constrained decoding backends (`--structured-outputs-config.enable_in_reasoning=True` when reasoning models are active).
* **Local Ollama:** Routes to local `/api/chat` with JSON Schema `format` enforcement (explicitly blocking Ollama Cloud routing for structured-output nodes since Ollama Cloud does not currently support structured outputs).


* **Fallback Chains & Circuit Breakers:** Each model node references a named routing policy (e.g., `tier1-reasoning: [anthropic/claude, openai/gpt, vpc/vllm-llama]`). A sliding-window circuit breaker trips per provider after 5 consecutive 5xx/429 failures or >10% error rate over 60 seconds, shifting traffic automatically to the next ordered fallback while preserving strict JSON Schema validation on the output.

### 8.2 Bounded Multi-Agent Patterns

WASP prohibits unconstrained autonomous agent loops. Multi-agent logic executes strictly inside three typed graph nodes:

1. **`agent.supervisor`:** Routes tasks to a fixed allowlist of registered worker subgraphs/tools, updating a typed JSON Schema **Shared Blackboard State** after each step. Compile-time validation enforces mandatory `max_iterations` (hard ceiling 25), `max_tool_calls`, and `max_step_cost_usd`.
2. **`agent.parallel_specialists`:** Fans out read-only context to `N` specialist model nodes concurrently and merges typed outputs through a deterministic reducer node (schema merge, majority vote, or adjudicator LLM).
3. **Mutating Tool Interception:** Any tool marked `destructive: true` or `mutating: true` (aligned with MCP tool annotations) cannot execute directly inside an agent loop without passing through either a registered compensation wrapper or an explicit `hitl.approval` gate.

### 8.3 Pre-Call PII Redaction Pipeline

Before any prompt leaves the customer VPC to an external LLM API, payloads pass through the **PII Guard**:

* Combines **Presidio Analyzer/Anonymizer** (NLP + pattern recognizers) with deterministic compiled regex rules (PAN/Luhn checks, IBAN, SSN, API key entropy detectors) because Presidio's official documentation explicitly notes automated NLP detection cannot guarantee 100% recall alone.
* Supports two modes: **Irreversible Redaction** (`[REDACTED_SSN]`) and **Scoped Reversible Tokenization** (`<PII_EMAIL_1>` mapped in an ephemeral encrypted per-run Redis/Postgres vault table with automatic post-run TTL purge, re-hydrated only inside trusted VPC nodes).
* Configured in **fail-closed mode** for regulated tenants: if the PII Guard is unreachable, external model egress is blocked (`EGRESS_BLOCKED_PII_GUARD_DOWN`).

### 8.4 Permission-Aware RAG with Mandatory ACL Pre-Filtering

Post-filtering vector search results (fetching top-K globally and discarding unauthorized documents afterward) is **architecturally forbidden** in WASP for two reasons: (a) it causes severe recall collapse (returning 0 results when top-K chunks belong to restricted folders), and (b) it creates side-channel leakage of restricted document distributions.

Every retrieval request requires an authenticated `SecurityContext(tenant_id, principal_id, group_ids[], clearance_level)` resolved from the workflow caller's OIDC/SCIM identity:

| Vector Store Adapter | Mandatory Tenant & ACL Pre-Filter Enforcement Mechanism | Verified Constraint Handled by Adapter |
| --- | --- | --- |
| **pgvector (0.8.0+)** | PostgreSQL RLS on `tenant_id` + GIN-indexed `allowed_principals && ARRAY[...]` predicate with `SET LOCAL hnsw.iterative_scan = strict_order` and `hnsw.max_scan_tuples`. | Iterative scan prevents empty top-K results on restrictive ACL filters. |
| **Qdrant (1.11+/1.19+)** | Collection payload indexes on `tenant_id` (Principal/Tenant index) and `allowed_groups` (`keyword` index) created prior to HNSW build; Qdrant **Strict Mode** enabled to reject unindexed filters. | Adapter refuses queries if strict-mode index verification fails at startup. |
| **Pinecone (Serverless)** | Physical tenant isolation via **one namespace per tenant**; document-level ACLs enforced via metadata `$in` filter on group/role IDs (never raw user ID lists). | Adapter enforces <=10,000 values per `$in` operator limit and compresses ACLs via RBAC groups. |
| **Weaviate (1.34+/1.40+)** | Native multi-tenancy shard isolation + inverted-index roaring-bitmap allow-list pre-filtering using `acorn` (default) or `pathseer` HNSW filter strategy. | Automatically switches to flat scan below ~15% selectivity cutoff without losing recall. |

### 8.5 Deterministic FinOps Circuit Breakers

* **Pre-Execution Cost Estimation:** Tokenizers estimate worst-case prompt + `max_output_tokens` cost against a versioned provider rate card before dispatching the request.
* **Real-Time Budget Ledger:** An atomic Redis/PostgreSQL counter tracks spend per `run_id`, per `workflow_id`, and per `tenant_id` (daily/monthly rolling windows).
* **Hard Enforcement:** If `current_spend + estimated_call_cost > budget_limit`, the Model Router rejects the call locally with `BUDGET_EXCEEDED` before opening an outbound TCP socket—preventing runaway loops from generating surprise invoices.

### 8.6 Governed Model Call & ACL Pre-Filtered RAG Data Flow

```text
  Workflow Node (SecurityContext: tenant_id, scim_groups[], budget_id)
       |
       +----------------------------------------+
       | (If RAG Enabled)                       |
       v                                        |
+---------------------------------------+       |
| ACL-Enforced Retrieval Service        |       |
| - Validate tenant_id & group claims   |       |
| - Inject Mandatory Index Pre-Filter   |       |
| - Hybrid Search (Dense + BM25/Sparse) |       |
+-------------------+-------------------+       |
                    | Authorized Chunks Only    |
                    v                           v
          +-------------------------------------------+
          |         Pre-Call PII Guard Service        |
          |  Presidio NLP + Regex/Luhn (Fail-Closed)  |
          |  -> Tokenize / Redact Sensitive Entities  |
          +---------------------+---------------------+
                                | Sanitized Prompt
                                v
          +-------------------------------------------+
          |      FinOps Budget & Iteration Gate       |
          |  Check: run_cost, tenant_cap, max_iters   |
          +---------------------+---------------------+
                                | Within Budget
                                v
          +-------------------------------------------+
          |        Multi-Provider Model Router        |
          |  Circuit Breaker + Ordered Fallback Chain |
          |  [vLLM/Ollama | Claude | OpenAI | Gemini] |
          +---------------------+---------------------+
                                | Raw Model Response
                                v
          +-------------------------------------------+
          |  JSON Schema Validator + Tool Auth Check  |
          |  - Trap Refusals / Schema Violations      |
          |  - Route Mutating Tools -> HITL / Saga    |
          +---------------------+---------------------+
                                | Validated Typed Output (+ Optional Re-Hydration)
                                v
                     Durable Step Journal

```

---

## 9. Sandboxed Code Nodes & Batch Data Orchestration

### 9.1 Inline Sandbox Isolation Matrix

Based on Phase 1 verification of Firecracker, gVisor, V8 isolates (`workerd`), and WASI 0.2, WASP selects isolation runtimes by workload threat model and host capability rather than relying on plain shared-kernel Linux containers:

| Code Node Profile | Primary Runtime | Fallback Runtime (No `/dev/kvm`) | Startup Target | Security Boundary & Quotas |
| --- | --- | --- | --- | --- |
| **Inline Python 3.12** | **Firecracker microVM** (dedicated guest kernel) | **gVisor (`runsc` systrap)** | <150 ms (snapshot restore) / <300 ms gVisor | Dedicated virtualized kernel or Sentry syscall filter; read-only rootfs; cgroups CPU/RAM caps; zero host metadata IP (`169.254.169.254`) access. |
| **Inline TypeScript / JS** | **V8 Isolate** inside outer OS sandbox (or WASI 0.2 component) | **gVisor Node/Deno container** | <15 ms | Memory-capped V8 heap, frozen/jittered high-resolution timers against Spectre timing leaks, capability-scoped HTTP fetch only. |
| **Inline SQL Query** | **Parameterized Read/Write Proxy** (no arbitrary OS exec) | N/A | <5 ms | Strict prepared statements, AST parser enforcing read-only mode when configured, row-count & statement timeout caps. |

* **Deterministic Dependency Caching:** Python (`uv`/`pip` lockfiles) and TypeScript (`pnpm`/Deno lockfiles) resolve into immutable content-addressed filesystem layers cached on worker NVMe/object storage, keyed by `sha256(runtime_version + lockfile)`. Cold installs occur once per unique lockfile; subsequent executions mount the read-only dependency squashfs/layer in milliseconds.
* **Egress Allowlisting:** All sandbox network traffic routes through a per-tenant transparent egress proxy enforcing DNS/CIDR allowlists and blocking RFC 1918 internal subnets and cloud metadata endpoints by default.

### 9.2 Containerized Polyglot Task Runners

Heavy compiled workloads (Go, Rust, C++, CUDA ML inference, geospatial processing) execute via two modes without bloating core workflow workers:

1. **Ephemeral OCI Task Dispatch:** The Orchestrator schedules signed OCI images as isolated Kubernetes Jobs (using RuntimeClass `gvisor` or `kata`/`firecracker` where available) with short-lived Workload Identity credentials, injecting the input manifest URI via environment variable and capturing structured JSON output from a designated artifact path.
2. **External Worker Pool Polling:** Customers running specialized GPU servers or legacy on-premise hosts run a lightweight stateless `wasp-worker` agent that polls the Data Plane queue over outbound mTLS gRPC for specific task-queue tags (e.g., `queue:gpu-a100-onprem`).

### 9.3 Pass-by-Reference Batch & Scheduled DAG Orchestration

* **Automatic URI Offloading:** Any node output exceeding `256 KB` is streamed to the configured Object Storage Adapter under `s3://<bucket>/<tenant_id>/runs/<run_id>/<step_id>/output.bin`, returning a lightweight JSON descriptor:
```json
{
  "$wasp_ref": "artifact://s3/org_acme/runs/run_882/extract/part_01.parquet",
  "content_type": "application/vnd.apache.parquet",
  "bytes": 536870912,
  "sha256": "a4f9c2..."
}

```


* **Dynamic Parallel Fan-Out:** A `map.parallel` node iterates over an array of URI pointers or partition keys, dispatching child executions bounded by `max_concurrency` and streaming completed child URI pointers into a reducer manifest.
* **Partition Backfills & Lineage:** Scheduled DAGs register logical `partition_key` values (e.g., `2026-12-01` through `2026-12-12`). Operators can launch rate-limited historical backfills across date ranges. Every artifact read/write emits OpenLineage-compatible dataset lineage events (input URIs, IR version hash, output URIs) persisted in the Metadata Store.

### 9.4 Sandboxed Execution & Pass-by-Reference Batch DAG Flow

```text
  Cron / Event Trigger (partition_key = "2026-12-12")
       |
       v
+-----------------------------------+      Write 18 GB Parquet Shards
| Polyglot OCI Extractor (Rust)     |====================================>+------------------+
+-----------------+-----------------+                                     |  Object Storage  |
                  | Emit 2 KB Manifest (URI Pointers + SHA-256)           | (S3/GCS/MinIO)   |
                  v                                                       +---+----------+---+
+-----------------------------------+                                         ^          |
| Durable Journal (Light Metadata)  |                                         |          |
+-----------------+-----------------+                                   Write |     Read |
                  | Dynamic Fan-Out (max_concurrency = 8)              Output |    Input |
        +---------+-------------------+-------------------+            Shards |   Shards |
        v                             v                   v                   |          |
+-----------------+           +-----------------+   +-----------------+       |          |
| Sandbox Worker  |           | Sandbox Worker  |   | Sandbox Worker  |       |          |
| [Firecracker /  |           | [Firecracker /  |   | [Firecracker /  |-------+----------+
|  gVisor Python] |           |  gVisor Python] |   |  gVisor Python] |
| Shard 0..N      |           | Shard N+1..M    |   | Shard M+1..31   |
+--------+--------+           +--------+--------+   +--------+--------+
         |                             |                     |
         +-----------------------------+---------------------+
                                       | Emit Aggregated Output URI + Lineage
                                       v
                         +---------------------------+
                         | Downstream Warehouse Load |
                         +---------------------------+

```

---

## 10. Connector Framework, Auth Lifecycle & Schema-Driven Auto-UI

### 10.1 Curated Connector SDK & Versioning

Connectors are packaged as strictly versioned manifests (`semver`) pairing declarative HTTP/gRPC/SQL metadata with deterministic TypeScript or Go execution handlers.

* **Immutable Pinning:** Workflows pin exact major/minor connector versions (`2.3.x`), preventing silent breaking schema changes during upstream upgrades.
* **Contract Testing:** Every connector ships with mock-server contract tests validating input serialization, pagination cursor handling, rate-limit header backoff (`Retry-After`), and error classification (`RETRYABLE` vs. `TERMINAL`).

### 10.2 OpenAPI 3.1.1, Webhook & MCP (2026-07-28) Importer

1. **OpenAPI 3.1.1 Ingestion:** Parses JSON Schema Draft 2020-12 component schemas into typed WASP nodes. Because OpenAPI 3.1.1 treats `format` keywords (`date-time`, `email`, `uuid`) as non-validating annotations by default, WASP's generator injects explicit runtime format validators into generated node schemas.
2. **REST / GraphQL Webhooks:** Generates inbound trigger schemas from sample payloads, GraphQL SDL introspection, or CloudEvents profiles, automatically provisioning HMAC/RSA signature verification middleware.
3. **MCP (2026-07-28) Stateless Server Importer:** Calls the mandatory `server/discover` capability endpoint over Streamable HTTP (with no sticky `Mcp-Session-Id` state required). Maps discovered tools into typed canvas nodes, forwards `Mcp-Method` and `Mcp-Name` HTTP headers for gateway routing/rate-limiting, propagates W3C `traceparent`/`tracestate`/`baggage` inside `_meta`, handles Multi Round-Trip Requests (`InputRequiredResult`) by mapping them to durable HITL pauses, and enforces read-only vs. destructive tool annotations.

### 10.3 Auth Lifecycle, Pagination & Idempotency Engine

* **OAuth 2.1 Token Manager:** Implements Authorization Code flow with mandatory PKCE (`S256`), eliminates deprecated implicit/ROPC flows, encrypts refresh tokens via tenant KMS envelopes, and runs a distributed single-flight token refresher so concurrent workers never trigger refresh-token race revocations.
* **Pagination Engine:** Declaratively supports cursor (`next_cursor`), link-header (`RFC 8288`), offset/limit, and page-number iteration with configurable `max_pages` safety ceilings and automatic streaming to Object Storage when combined results exceed 256 KB.
* **Idempotency Propagation:** Automatically injects deterministic `Idempotency-Key` headers (or vendor equivalents like Stripe/Adyen keys) derived from `(run_id, step_id, compensation_flag)` across retries.

### 10.4 Schema-Driven Auto-UI Renderer

Auto-UI strictly serves **operational workflow invocation and governance**—never general-purpose CRUD app development:

* **Webhook & Trigger Intake Forms:** Renders typed form controls (text, numeric ranges, dropdown enums, file upload direct-to-object-storage presigned URLs) from `Workflow.inputs_schema`.
* **Operator Run-Input Views:** Displays parameterized launch forms for manual runs and batch partition backfills with RBAC access checks.
* **HITL Approval & Payload-Edit Queues:** Renders side-by-side read-only evidence panels and editable form inputs strictly constrained to fields declared in `hitl.approval.editable_fields`, capturing cryptographic actor attribution and reviewer rationale into the audit log.

---

## 11. Cloud-Agnostic Infrastructure, Deployment Topologies & Provider Adapters

### 11.1 Formal Provider Adapter Interface Contracts

All cloud and infrastructure dependencies bind through typed Go/gRPC internal trait interfaces selected via Helm/environment configuration, guaranteeing zero workflow IR changes across cloud migrations:

```go
// ObjectStorageAdapter: Implementations for AWS S3, GCP GCS, Azure Blob, MinIO
type ObjectStorageAdapter interface {
    PutObject(ctx context.Context, tenantID, key string, r io.Reader, expectedSHA256 string) (ArtifactURI, error)
    GetObject(ctx context.Context, tenantID string, uri ArtifactURI) (io.ReadCloser, error)
    PresignUpload(ctx context.Context, tenantID, key string, ttl time.Duration, maxBytes int64) (string, error)
    DeletePrefix(ctx context.Context, tenantID, prefix string) error
}

// SecretVaultAdapter: Implementations for HashiCorp Vault, AWS/GCP/Azure KMS+Secrets, K8s Secrets
type SecretVaultAdapter interface {
    ResolveSecret(ctx context.Context, tenantID, secretRef string) (ZeroizableSecret, error)
    EncryptDEK(ctx context.Context, tenantID string, plaintextDEK []byte) (ciphertext []byte, keyVersion string, err error)
    DecryptDEK(ctx context.Context, tenantID string, ciphertext []byte, keyVersion string) (plaintextDEK []byte, err error)
}

// QueueAdapter: Implementations for PostgreSQL (SKIP LOCKED), Redis Streams, Apache Kafka
type QueueAdapter interface {
    Enqueue(ctx context.Context, tenantID string, msg StepTaskEnvelope) error
    ClaimBatch(ctx context.Context, workerCaps WorkerCapabilities, maxItems int, leaseTTL time.Duration) ([]LeasedTask, error)
    ExtendLease(ctx context.Context, leaseID string, ttl time.Duration) error
    Ack(ctx context.Context, leaseID string) error
    NackToDLQ(ctx context.Context, leaseID string, reason FailureClassification) error
}

// ModelEndpointAdapter: Implementations for OpenAI, Anthropic, Gemini, vLLM, Ollama
type ModelEndpointAdapter interface {
    InvokeStructured(ctx context.Context, req NormalizedModelRequest) (NormalizedModelResponse, error)
    Capabilities() ProviderCapabilities // strict_schema, tool_calling, stateless_flag, max_context
    HealthCheck(ctx context.Context) error
}

```

### 11.2 Supported Deployment Topologies

| Topology | Target Use Case | Orchestration Stack | High Availability & Data Residency |
| --- | --- | --- | --- |
| **1. Single-Node Developer / Eval** | Local dev, PoC, CI runners | Docker Compose (`wasp-server`, `wasp-worker`, PostgreSQL 17/18 + pgvector, MinIO) | Single node; local volumes; boots in <30 seconds. |
| **2. Multi-AZ Enterprise HA** | Self-hosted production on EKS, GKE, AKS, or OpenShift | Kubernetes + official OCI Helm chart; multi-AZ stateless replicas, HA PostgreSQL (Patroni/RDS Multi-AZ), Redis/Kafka, KEDA worker autoscaling | Zero-downtime rolling upgrades; multi-AZ failover; 100% in customer cloud account. |
| **3. Hybrid BYOC** | Enterprises wanting managed Control Plane upgrades with strict data residency | WASP-hosted Control Plane + Customer VPC Kubernetes Data Plane connected via outbound-only mTLS tunnel | All payloads, secrets, vector data, and journals stay exclusively inside Customer VPC. |
| **4. Air-Gapped On-Premise Regulated** | Defense, banking, healthcare, sovereign environments | Offline Helm chart + SHA-256 pinned OCI image bundle mirrored to internal Harbor/Artifactory registry; internal PKI CA; local vLLM/Ollama GPU cluster | Zero public internet egress; offline license token validation; hardware HSM/Vault support. |

### 11.3 Kubernetes HA & Air-Gapped / BYOC Deployment Topology

```text
                  [ Customer VPC / Air-Gapped On-Premise Perimeter ]
+--------------------------------------------------------------------------------------+
|  +-----------------------+     +--------------------------------------------------+  |
|  | Internal OCI Registry |     | Ingress Gateway (mTLS / Internal CA / WAF)       |  |
|  | (Signed Pinned Images |     +------------------------+-------------------------+  |
|  |  + Offline Helm Chart)|                              |                            |
|  +-----------+-----------+       +----------------------+----------------------+     |
|              | Image Pull        v                                             v     |
|  +-----------v------------------------------------+  +-----------------------------+ |
|  | Availability Zone A (K8s Nodes + KVM/gVisor)   |  | Availability Zone B         | |
|  | [Control/API Pod] [Orchestrator Pod]           |  | [Control/API Pod]           | |
|  | [Model/RAG Router][Sandbox Workers (KEDA HPA)] |  | [Orchestrator Pod]          | |
|  +-------+---------------------------+------------+  | [Sandbox Workers (KEDA HPA)]| |
|          |                           |               +--------------+--------------+ |
|          +-------------+-------------+------------------------------+                |
|                        v                                            v                |
|  +-------------------------------------------+  +----------------------------------+ |
|  | HA State & Queue Tier                     |  | Storage, Secrets & Local Models  | |
|  | - PostgreSQL Multi-AZ Primary + Sync Stby |  | - MinIO / S3 (CMEK Encrypted)    | |
|  | - Redis Cluster / Kafka (Optional Scale)  |  | - HashiCorp Vault / HSM          | |
|  | - Vector DB (Qdrant / pgvector Cluster)   |  | - Internal vLLM / Ollama GPUs    | |
|  +-------------------------------------------+  +----------------------------------+ |
+--------------------------------------------------------------------------------------+

```

---

## 12. Security, Multi-Tenancy, Governance & Compliance

### 12.1 Multi-Tenant Isolation Model

| Layer | Isolation Enforcement Mechanism |
| --- | --- |
| **Compute (Code Nodes)** | Dedicated ephemeral Firecracker microVM or gVisor container per execution; zero cross-tenant sandbox reuse. |
| **Database (PostgreSQL)** | Mandatory `tenant_id` column on every table enforced by PostgreSQL Row-Level Security (RLS) policies bound to session transaction variables; dedicated schema/database option for Enterprise regulated tiers. |
| **Queues & Traffic** | Tenant-keyed DRR fair-queue partitions and per-tenant concurrency/rate-limit buckets. |
| **Object Storage** | Dedicated prefix `s3://<bucket>/<tenant_id>/...` (or dedicated bucket per tenant) with IAM session policies preventing cross-prefix traversal. |
| **Encryption Keys** | Envelope encryption: each tenant receives a unique Data Encryption Key (DEK) wrapped by a Customer-Managed Encryption Key (BYOK/CMEK) in KMS/Vault; instant cryptographic tenant erasure via CMEK revocation. |
| **Vector Stores** | Physical namespace/collection isolation (Pinecone namespaces, Weaviate multi-tenancy shards) or mandatory indexed `tenant_id` pre-filtering (Qdrant/pgvector). |

### 12.2 Identity, SSO, SCIM & RBAC/ABAC Matrix

* **Authentication:** Enterprise SSO via SAML 2.0 and OIDC (Okta, Microsoft Entra ID, Ping Identity, Keycloak). Local password login can be hard-disabled per organization.
* **Automated Provisioning:** SCIM 2.0 (RFC 7643/7644 + RFC 9865 cursor pagination) syncs user lifecycle, immediate deprovisioning, and group-to-role mappings.
* **RBAC/ABAC Permission Matrix:**

| Capability / Resource | Org Admin | Platform Eng | Automation Builder | HITL Reviewer | Security Auditor |
| --- | --- | --- | --- | --- | --- |
| Manage SSO, SCIM, KMS, Tenant Quotas | Full | None | None | None | Read |
| Edit Dev IR, Visual Canvas & Co-Builder | Full | Full | Full (Non-Locked) | None | Read |
| Edit Locked `code.*` Nodes & OCI Tasks | Full | Full | Read-Only | None | Read |
| Promote Artifacts Staging -> Prod (GitOps) | Full | Approve/Deploy | Request PR Only | None | Read |
| Manage OAuth / Vault Secret Bindings | Full | Bind Reference | Bind Reference | None | Metadata Only |
| Approve / Edit / Reject HITL Queue Items | Full | Scoped Group | Scoped Group | Scoped Group | Read |
| View Unmasked Production Run Payloads | Policy-Gated | Masked Default | Masked Default | Evidence Only | Policy-Gated |
| Export Tamper-Evident Audit Logs | Full | None | None | None | Full |

### 12.3 Secrets Architecture & Log Scrubbing

* **Zero Plaintext Persistence:** Workflow IR files and Git repositories store solely symbolic references (`secret://namespace/key`). Plaintext secrets are never written to PostgreSQL journal tables, browser localStorage, or Co-Builder LLM prompts.
* **Just-In-Time Injection:** Secret values are resolved from the configured Vault/KMS adapter inside the Execution Plane immediately prior to connector or sandbox execution, held in zeroizable memory buffers, and wiped immediately on step exit.
* **Automatic Log Scrubbing:** All structured logs, error traces, and OTLP span attributes pass through an inline scrubbing filter that redacts known active secret values and bearer/JWT patterns before emission.

### 12.4 Bidirectional GitOps & SDLC Governance

Every workflow exports cleanly to a deterministic directory layout (`workflows/<id>/workflow.ir.yaml`, `workflows/<id>/scripts/*.py`, `workflows/<id>/tests/*.mock.json`).

1. **PR Validation Pipeline:** Automated CI executes IR schema validation, static security/egress checks, and deterministic sandbox unit tests against recorded mock payloads.
2. **Immutable Artifact Signing:** Passing merges build a signed immutable workflow bundle (`sha256` + Cosign/Sigstore attestation) stored in the Artifact Registry.
3. **Environment Promotion & Instant Rollback:** Environments (`Dev` -> `Staging` -> `Prod`) bind environment-specific `secret://` and connector targets to the exact same immutable artifact hash. Rollback updates the active environment pointer to the prior pinned hash in <5 seconds without disrupting in-flight executions.

### 12.5 Tamper-Evident Audit Logging & Compliance Control Mapping

Every control-plane mutation, secret access, HITL decision, model call metadata record, and permission change writes to an append-only audit stream where each record computes `entry_hash = SHA-256(prev_entry_hash || canonical_event_json)`, periodically anchored to WORM object storage (S3 Object Lock Compliance Mode) and streamed to customer SIEMs (Splunk, Datadog, Sentinel).

| Framework | Relevant Technical Control Expectation | WASP Architectural Enforcement |
| --- | --- | --- |
| **SOC 2 Type II** | Logical access, change management, monitoring, availability `[UNVERIFIED - REQUIRES ENGINEERING VALIDATION]` | SAML/OIDC + SCIM, RBAC/ABAC, GitOps PR approvals, hash-chained audit logs, multi-AZ HA, OTLP alerting. |
| **ISO/IEC 27001** | Cryptographic controls, supplier/boundary isolation, logging `[UNVERIFIED - REQUIRES ENGINEERING VALIDATION]` | TLS 1.3/mTLS, BYOK/CMEK envelope encryption, BYOC VPC isolation, air-gapped signed images, WORM audit export. |
| **GDPR** | Data minimization, residency, right to erasure `[UNVERIFIED - REQUIRES ENGINEERING VALIDATION]` | Regional/BYOC data residency, pre-call PII redaction, configurable journal TTL, cryptographic erasure via tenant DEK destruction. |
| **HIPAA** | PHI access controls, audit controls, transmission security `[UNVERIFIED - REQUIRES ENGINEERING VALIDATION]` | Fail-closed Presidio PII/PHI redaction, private VPC vLLM routing (zero third-party PHI egress), mTLS, 7-year immutable audit trails. |
| **EU AI Act (2026–2028)** | Transparency (Art. 50 active Aug 2026), logging, human oversight & risk governance (Annex III Dec 2027) | Mandatory HITL oversight gates before high-impact writes, immutable model/prompt/decision provenance logs, bounded agent iteration caps, explicit synthetic-content metadata tagging. |

### 12.6 Bidirectional GitOps & Environment Promotion Pipeline

```text
+-------------------+      +-------------------+      +----------------------------+
| Studio / Co-Build |<---->| Git Feature Branch|----->| Automated CI Pipeline      |
| (IR + Code Nodes) | Sync | (PR + Code Review)|      | 1. IR & Lockfile Lint      |
+-------------------+      +-------------------+      | 2. Sandbox Mock Unit Tests |
                                                      | 3. Secret/Egress Scan      |
                                                      +-------------+--------------+
                                                                    | Sign Bundle (SHA256)
                                                                    v
                                                      +----------------------------+
                                                      | Immutable Artifact Registry|
                                                      +-------------+--------------+
                                                                    |
          +---------------------------------------------------------+
          | Promote (Auto)                | Promote (QA Gate)       | Promote (CAB/RBAC Gate)
          v                               v                         v
+-------------------+           +-------------------+     +------------------------+
| DEV Environment   |---------->| STAGING Env       |---->| PROD Environment       |
| (Dev Secret Map)  |           | (Staging Secrets) |     | (Prod Secrets + WORM)  |
+-------------------+           +-------------------+     +-----------+------------+
                                                                      | Instant Rollback
                                                                      v (<5s Pointer Swap)
                                                          +------------------------+
                                                          | Prior Pinned IR Hash   |
                                                          +------------------------+

```

---

## 13. Observability, Debugging & Non-Functional Requirements (NFRs)

### 13.1 OpenTelemetry (OTLP 1.12.0) Instrumentation

WASP emits native traces, metrics, and structured logs over OTLP/gRPC and OTLP/HTTP (conforming to OTLP 1.12.0 hex `traceId`/`spanId` and integer enum JSON mappings):

* **Distributed Trace Continuity:** Every workflow run initializes a root W3C `traceparent` stored in the durable journal. Async queue dispatches, child batch DAG tasks, MCP (2026-07-28) `_meta` calls, and outbound HTTP connectors carry the exact trace context—stitching multi-day workflows with HITL suspensions into one coherent trace graph via Span Links.
* **Core Prometheus / OTLP Metrics:** `wasp_step_transition_latency_ms`, `wasp_queue_depth_by_tenant`, `wasp_sandbox_cold_start_ms`, `wasp_llm_tokens_total{provider,model,tenant}`, `wasp_llm_cost_micros_total`, `wasp_saga_compensations_total{status}`, `wasp_dlq_messages_total`.
* **Structured Logs:** JSON logs emitted with `tenant_id`, `run_id`, `step_id`, `trace_id`, and `ir_version_hash`, scrubbed of secrets prior to export.

### 13.2 Visual Execution Inspector & Deterministic Checkpoint Replay

Operators open any historical or active run directly on the visual canvas:

* **Per-Node Payload Inspection:** Displays timing waterfall, retry attempts, sanitized inputs/outputs, offloaded artifact previews, LLM token/cost breakdown, and saga compensation stack status.
* **Deterministic Checkpoint Replay:** Selecting Step `K` and clicking **Replay From Here** creates a forked child run (`parent_run_id`) that copies memoized `STEP_COMPLETED` entries for Steps `1..K-1` directly from the journal and re-executes from Step `K` onward (optionally with edited input overrides or a patched IR version)—guaranteeing Steps `1..K-1` never re-trigger external side effects.

### 13.3 Quantitative NFR & SLO Matrix

| Dimension | Metric | Standard HA Tier | High-Scale Enterprise Tier | Measurement / Verification Method |
| --- | --- | --- | --- | --- |
| **Control Plane API** | Latency (p50 / p95 / p99) | <30 ms / <120 ms / <300 ms | <25 ms / <100 ms / <250 ms | Envoy ingress histogram under 500 RPS |
| **Durable Orchestrator** | Step transition overhead (excl. external I/O) | p95 < 40 ms | p95 < 25 ms | Journal commit to next-step enqueue timestamp |
| **Throughput** | Sustained step transitions / sec | 2,500 steps/sec (Postgres) | 50,000+ steps/sec (Kafka/Redis) | K6 + synthetic multi-tenant load harness |
| **Concurrency** | Active sleeping / HITL suspended workflows | 250,000 concurrent runs | 5,000,000+ concurrent runs | Zero worker RAM growth verified under soak test |
| **Sandbox Cold Start** | Inline script boot time (p95) | <250 ms (gVisor) / <150 ms (Firecracker) | <150 ms (Firecracker snapshots) | Worker telemetry histogram |
| **Availability SLA** | Monthly Uptime (Control + Data Plane) | 99.9% (43.8 min/mo budget) | 99.95% (21.9 min/mo budget) | Multi-AZ synthetic canary probes |
| **Disaster Recovery** | RPO / RTO | RPO <= 60 sec / RTO <= 15 min | RPO = 0 (Sync Standby) / RTO <= 5 min | Quarterly automated regional failover drill |

### 13.4 Backup, PITR & Chaos Testing

* **Point-in-Time Recovery (PITR):** Continuous PostgreSQL WAL archiving to encrypted object storage supports 1-second granular PITR; object storage versioning preserves offloaded batch artifacts across accidental deletion.
* **Chaos Engineering Cadence:** Automated pre-release chaos suites inject random worker `SIGKILL`s mid-step, primary DB failovers, 500-ms LLM provider latency spikes, and Redis network partitions—verifying zero duplicate side effects and 100% LIFO saga consistency.

---

## 14. Delivery Roadmap, Architecture Decision Records (ADRs) & Risk Register

### 14.1 Three-Phase Engineering Roadmap

| Phase | Scope & Deliverables | Concrete Exit Criteria |
| --- | --- | --- |
| **Phase 1: Core Durable Studio MVP (Months 1–4)** | Canonical IR (`wasp.ir/v1`), Visual Canvas, Prompt Co-Builder (full + scoped edit + checksum lock), Durable Orchestrator (PostgreSQL journal + LIFO sagas + HITL suspension), 30 curated connectors, OpenAPI 3.1.1 & MCP (2026-07-28) importer, Inline Python/TS/SQL sandbox (gVisor/V8), Multi-provider LLM router (structured outputs), Visual Execution Inspector + checkpoint replay, Docker Compose & base Helm chart. | 100% pass rate on chaos kill-recovery and LIFO saga test suites; >=95% valid IR compilation on 100-prompt benchmark; p95 step overhead <50 ms at 1,000 steps/sec. |
| **Phase 2: Enterprise Governance, GitOps & Governed RAG (Months 5–8)** | Bidirectional GitOps + CI promotion/rollback, SAML 2.0/OIDC/SCIM 2.0, RBAC/ABAC, Presidio + regex PII redaction (fail-closed), ACL pre-filtered RAG adapters (pgvector, Qdrant, Pinecone, Weaviate), FinOps real-time budget circuit breakers, Schema-driven Auto-UI intake/approval queues, Hash-chained WORM audit logs, BYOC outbound mTLS Data Plane agent, Redis/Kafka DRR fair queuing. | External penetration test with zero critical/high findings; verified zero unauthorized document leakage across all 4 vector adapters; SOC 2 Type II readiness audit completed. |
| **Phase 3: Scale, Air-Gapped & Polyglot Data DAGs (Months 9–12)** | Firecracker microVM snapshot pooling, Polyglot OCI Task Runners & external GPU worker pools, Pass-by-reference batch DAGs with dynamic fan-out, partition backfills & OpenLineage tracking, Air-Gapped offline signed Helm/OCI release pipeline, Local vLLM/Ollama GPU reference architectures, Multi-region active-passive DR automation. | 50,000 steps/sec sustained benchmark; full air-gapped install verified in zero-egress test enclave; 20 GB pass-by-reference batch DAG runs with <64 KB journal row ceiling. |

### 14.2 Architecture Decision Records (ADRs)

#### ADR-001: Purpose-Built Durable Orchestrator vs. Embedding Temporal or Restate

* **Context:** Temporal enforces a 51,200-event / 50 MB workflow history ceiling and expects code-first SDK determinism; Restate excels at service RPC journaling via its own Rust log cluster but introduces an independent storage consensus tier alongside PostgreSQL.
* **Decision:** Build a purpose-built graph-native Durable Orchestrator backed directly by PostgreSQL partitioned journals (with optional Kafka/Redis queue scaling).
* **Consequences:** Eliminates dual-database operational burden for self-hosted/air-gapped customers, natively integrates pass-by-reference URI offloading, visual checkpoint replay, and LIFO saga inspection without translating between graph IR and external SDK replay semantics. Trade-off: requires rigorous internal engineering investment in lease reclamation and chaos testing.

#### ADR-002: Tiered Sandbox Runtime (Firecracker + gVisor + V8 Isolates) vs. Standard Docker Containers

* **Context:** Standard Linux containers share the host kernel, making multi-tenant execution of prompt-generated or user-authored Python/TS code an unacceptable container-escape risk. However, Firecracker requires `/dev/kvm`, which is absent on many managed Kubernetes VMs.
* **Decision:** Use Firecracker microVMs on KVM-capable bare-metal/nested-virt nodes for maximum hardware isolation (<150 ms snapshot boot), gVisor (`systrap`) as the universal drop-in Kubernetes fallback without KVM dependencies, and V8 isolates for lightweight pure-TS transforms.
* **Consequences:** Guarantees multi-tenant security on every Kubernetes cluster while offering hardware-virtualized isolation for regulated/high-risk tiers. Trade-off: maintaining two container runtime integration paths (Firecracker snapshot lifecycle and gVisor RuntimeClass).

#### ADR-003: Single Canonical Graph IR (`wasp.ir/v1`) with Checksum-Locked Code Nodes

* **Context:** Dual authoring (visual drag-and-drop + natural-language chat) routinely breaks when visual tools store opaque layout JSON while LLMs generate raw imperative scripts.
* **Decision:** All authoring modes mutate one deterministic declarative JSON/YAML IR via validated RFC 6902 patches, separating visual layout coordinates into a secondary non-executable UI metadata section and protecting manual `code.*` scripts via `locked: true` + `code_sha256`.
* **Consequences:** Enables clean Git PR diffs, deterministic sandbox dry-runs, and zero accidental AI overwrites of production code. Trade-off: restricts arbitrary imperative control flow to explicit graph constructs (bounded loops, branches, and sandboxed script nodes).

#### ADR-004: PostgreSQL-First State & Queuing with Optional Redis/Kafka Adapter

* **Context:** Requiring Apache Kafka and Redis on day one makes local Docker Compose and small enterprise deployments operationally heavy, whereas PostgreSQL `FOR UPDATE SKIP LOCKED` alone hits MVCC bloat and fan-out ceilings beyond ~5,000–10,000 steps/sec.
* **Decision:** Ship PostgreSQL as the unified default for state journals, timers, and queues (using short leases, partial indexes, and time-partition drops), while abstracting queue dispatch behind `QueueAdapter` for seamless cutover to Redis Streams or Kafka at enterprise scale.
* **Consequences:** Single-dependency evaluation and small production footprint with a clear horizontal scaling runway. Trade-off: queue semantics must adhere to the lowest-common-denominator at-least-once idempotent contract.

#### ADR-005: Mandatory Index-Level Vector ACL Pre-Filtering (Zero Post-Filtering)

* **Context:** Naive RAG pipelines fetch top-K vectors globally and filter unauthorized chunks in application code, causing recall collapse and data leakage.
* **Decision:** Enforce mandatory index-level pre-filtering (`tenant_id` + principal/group ACLs) across all vector adapters (pgvector 0.8+ iterative scans, Qdrant strict-mode payload indexes, Pinecone per-tenant namespaces + group filters, Weaviate ACORN/PathSeer pre-filtering) and reject queries missing ACL context.
* **Consequences:** Eliminates cross-tenant and cross-group retrieval leaks by construction. Trade-off: requires customers to maintain synchronized group/role metadata during document ingestion and honor provider filter limits (e.g., Pinecone's 10,000-item `$in` limit).

### 14.3 Technical & Operational Risk Register

| Risk ID | Risk Description | Severity | Likelihood | Concrete Engineering Mitigation |
| --- | --- | --- | --- | --- |
| `RSK-001` | **Co-Builder IR Hallucination or Scope Drift:** LLM proposes invalid connector parameters or edits unselected nodes. | High | Medium | Deterministic IR Patch Guard enforces `scope_node_ids`, JSON Schema validation, `code_sha256` locks, and mandatory sandbox dry-run before UI apply. |
| `RSK-002` | **PII Detection False Negatives:** Automated NLP PII redactor misses domain-specific sensitive identifiers prior to external LLM call. | Critical | Medium | Combine Presidio NLP with tenant-configurable deterministic regex/checksum rules, fail-closed egress blocking, and private VPC vLLM/Ollama routing for restricted workspaces. |
| `RSK-003` | **PostgreSQL Queue MVCC Bloat Under High Churn:** Heavy step-queue updates degrade PostgreSQL vacuum performance. | High | Medium | Enforce time-based table partitioning with instant partition drops, short lease-claim transactions, aggressive autovacuum tuning, and KEDA-guided migration threshold to Redis/Kafka adapter. |
| `RSK-004` | **Non-Idempotent Third-Party Connectors During Crash Recovery:** External API lacks native idempotency key support, risking duplicate writes on worker retry. | High | High | Require explicit connector metadata flagging `idempotent: false`; automatically wrap non-idempotent mutating connectors with pre-flight lookup-before-write guards or mandatory HITL confirmation. |
| `RSK-005` | **MCP or LLM Provider Breaking Schema/API Changes:** Rapidly evolving provider structured-output or MCP extensions break production nodes. | Medium | High | Pin explicit protocol versions (`MCP 2026-07-28`), isolate provider quirks behind `ModelEndpointAdapter`, enforce client-side JSON Schema post-validation, and configure multi-provider fallback chains. |
| `RSK-006` | **Unbounded Compensation Failure ("Stuck Saga"):** Downstream target system is down during LIFO rollback, leaving partial state. | High | Low | Persistent compensation queue with long-horizon exponential backoff, explicit `COMPENSATION_FAILED` state, SIEM/PagerDuty paging, and manual operator replay/override controls in Visual Inspector. |

---
