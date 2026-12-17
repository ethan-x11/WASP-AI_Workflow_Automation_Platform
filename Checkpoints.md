# WASP — Development Checkpoints & Milestone Tracker

> **Master Blueprint**: [docs/WASP - Development Guide.md](./docs/WASP%20-%20Development%20Guide.md) (`WASP-DEV-001` v1.0.0)
> **Product Spec**: [docs/WASP - Software Definition Document.md](./docs/WASP%20-%20Software%20Definition%20Document.md) (`WASP-SDD-001`)
> **Workspace Rules**: [AGENTS.md](./AGENTS.md) · **Design Decisions**: [docs/QnA.md](./docs/QnA.md)

## Update Rules

1. Pick the lowest-numbered unchecked (`[ ]`) task whose `Depends on` tasks are all marked `[x]`.
2. Do not mark a task `[x]` until every item in `WASP-DEV-001 §0.3` (Definition of Done) passes.
3. Update the task row with `Date` (`YYYY-MM-DD`), `Commit`, concise `Verification Evidence`, and `Deviations` (`None` if exact).
4. Update the Phase Summary progress counts and check off a Phase Exit Gate only after its final verification task passes.

---

## Phase Progress Dashboard


| Phase       | Scope                                                                 | Tasks Completed | Exit Gate Status                 |
| ------------- | ----------------------------------------------------------------------- | ----------------- | ---------------------------------- |
| **Phase 1** | Core Durable Studio MVP (`P1-*`, Waves 1.1–1.8)                      | `31 / 46`       | [ ] Pending (`P1-OPS-003`)       |
| **Phase 2** | Enterprise Governance, GitOps & Governed RAG (`P2-*`, Waves 2.1–2.7) | `0 / 38`        | [ ] Pending (`P2-VER-004`)       |
| **Phase 3** | Scale, Air-Gapped & Polyglot Data DAGs (`P3-*`, Waves 3.1–3.6)       | `0 / 32`        | [ ] Pending (`P3-VER-005`)       |
| **Total**   | **End-to-End WASP Platform**                                          | **`31 / 116`**  | [ ] **Production Release Ready** |

### Phase Exit Gate Checklists

- [ ]  **Phase 1 Exit Gate (`P1-OPS-003`)**: 100% pass on SIGKILL chaos kill-recovery & LIFO saga tests; ≥95% valid IR on 100-prompt Co-Builder benchmark; p95 step overhead `<50 ms` at `1,000 steps/sec`; Compose `--profile core` ≤7.8 GB RAM; Journeys 1 & 2 E2E green.
- [ ]  **Phase 2 Exit Gate (`P2-VER-004`)**: Zero critical/high pen-test findings; verified zero unauthorized document leakage across all 4 vector adapters (`pgvector`, `Qdrant`, `Pinecone`, `Weaviate`); BYOC zero-payload-leakage verified; Journey 3 & GitOps E2E green; SOC 2 Type II technical evidence pack generated.
- [ ]  **Phase 3 Exit Gate (`P3-VER-005`)**: `50,000 steps/sec` sustained benchmark green; `250k+` sleeping runs flat RAM; zero-egress air-gapped enclave E2E green; Journey 4 20 GB pass-by-reference batch DAG green with `<64 KB` max journal row; `REQ-001`..`REQ-029` 100% signed off.

---
