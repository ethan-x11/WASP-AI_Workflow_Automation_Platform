# ADR-015: Single Server-Side Expression Evaluator (`${…}` + `cel-python`)

- **Status**: Accepted
- **Date**: 2026-12-14
- **Implements**: `REQ-005`
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §7.5)

## Context

Maintaining parallel expression evaluators in Python and TypeScript inevitably causes subtle evaluation discrepancies between canvas preview and durable runtime execution.

## Decision

Support `${path}` template interpolation (over `inputs`, `nodes.<id>.output`, `run`, `env`, `item`, `blackboard`) and **CEL** (`cel-python`) for edge conditions and computed expressions, implemented **once** in `libs/wasp-ir`. The visual canvas calls `POST /api/v1/expressions:preview` (target <100 ms, `REQ-005`) against sample payloads. No TypeScript evaluator is written.

## Consequences

- 100% parity between Studio expression previews and runtime evaluation.
- Sandboxed AST depth limit (32) and 50 ms execution ceiling prevent expression DoS.
