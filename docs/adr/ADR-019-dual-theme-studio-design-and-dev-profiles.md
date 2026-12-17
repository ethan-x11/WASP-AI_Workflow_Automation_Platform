# ADR-019: Dual-Theme Studio Design System (`impeccable` `Operate` Mode) & Hybrid Local Dev Profiles

- **Status**: Accepted
- **Date**: 2026-12-14
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §11.5, §12.2)

## Context

Running 18 microservices plus full infrastructure inside Docker Desktop on Windows can exhaust laptop RAM, while an enterprise automation canvas demands high-density visual precision and accessibility.

## Decision

- **Studio UI**: Build a dual-theme workspace (**dark-default** high-density operator Studio + first-class **light mode** via semantic Tailwind 4 CSS custom properties, WCAG 2.2 AA). Capture `PRODUCT.md` and `DESIGN.md` in `P1-WEB-001` and run `.agent/skills/impeccable/SKILL.md` playbooks in **`Operate` mode** (`init`/`shape`, `document`, `audit`, `harden`, `onboard`, `polish`).
- **Local Dev Ergonomics**: Provide `--profile infra` in `compose.yaml` (Postgres, Temporal, Keycloak, MinIO, Redis, OpenBao, OPA, Envoy, Mailpit) so engineers can run individual Python services via `uv run` or Next.js via `pnpm dev` natively on the host, alongside `--profile core` tuned with explicit container memory limits and Keycloak `-Xmx512m` so the entire core stack fits under **~8 GB RAM** on Windows Docker Desktop.

## Consequences

- Comfortable daily development on 16 GB Windows laptops alongside high-craft, accessible Studio UI.
