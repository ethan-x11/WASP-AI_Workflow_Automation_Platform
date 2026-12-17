# ADR-013: Pydantic v2 Models as Canonical IR (`wasp.ir/v1`) Source of Truth

- **Status**: Accepted
- **Date**: 2026-12-14
- **Refines**: SDD `ADR-003` (Single Canonical Graph IR)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §7)

## Context

Both the Python execution/validation plane and the TypeScript visual canvas must agree on `wasp.ir/v1` without manual schema drift.

## Decision

Author `wasp.ir/v1` as strict frozen Pydantic v2 models in `libs/wasp-ir/src/wasp_ir/models.py`. `just gen-ir` exports `schemas/wasp.ir.v1.json` (JSON Schema Draft 2020-12) and generates `packages/ir-types/src/{types.ts,zod.ts}`. CI runs `just gen-ir` followed by `git diff --exit-code` to fail on any drift. Client-side Zod provides instant UX hints; `workflow-service` server-side validation is authoritative.

## Consequences

- Single source of truth eliminates Python↔TypeScript IR drift.
- Separates non-executable `ui_layout` metadata from `ir_hash` so canvas moves never invalidate signed releases.
