# ADR-008: Next.js 16 App Router as BFF; Python `api-gateway` as API Authority

- **Status**: Accepted
- **Date**: 2026-12-14
- **Refines**: SDD §6.1 (Control Plane Ingress & Studio SPA)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §11)

## Context

Browser SPAs storing OIDC access and refresh tokens in `localStorage` expose tokens to XSS and require complex CORS rules across microservices.

## Decision

`apps/web` (Next.js 16 App Router, strictly **no `src/` directory**) acts as the **Backend-for-Frontend (BFF)**. The browser holds only an httpOnly, `Secure`, `SameSite=Lax` session cookie. Next.js Server Components, Server Actions, and an allowlisted `/api/bff/[...path]` Route Handler fetch Keycloak access tokens server-side and call Python `api-gateway` (`/api/v1/*`) over the private container network. Live execution events stream as SSE (`run-service` gRPC stream → `api-gateway` SSE → `apps/web/app/api/runs/[runId]/events/route.ts` → browser `EventSource`). Envoy terminates TLS 1.3 at the edge, routing `/` → `apps/web` and `/hooks/*` → `event-ingress`.

## Consequences

- Zero tokens in browser JavaScript and single CORS-free origin.
- `api-gateway` remains the sole security authority (zero-trust toward Next.js for authorization).
- Adds a negligible ~1–3 ms in-cluster BFF hop.
