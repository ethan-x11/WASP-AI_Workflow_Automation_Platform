# ADR-009: Keycloak IdP + Better Auth Client + OPA-Backed `iam` Service

- **Status**: Accepted
- **Date**: 2026-12-14
- **Implements**: SDD §12.2 (Identity, SSO, SCIM & RBAC/ABAC)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, §6.4, §11.2)

## Context

WASP requires enterprise OIDC/SAML 2.0 SSO, multi-tenant org switching, SCIM 2.0 provisioning (including RFC 9865 cursor pagination), fine-grained RBAC/ABAC, and tamper-evident audit logs. Auth.js (next-auth v5) is effectively in maintenance mode.

## Decision

- **Keycloak** (single realm `wasp`) manages authentication, MFA, SAML/OIDC IdP brokering, groups, and **Keycloak Organizations** (1 Organization = 1 WASP `tenant_id`). Enable the `organization` scope with `oidc-organization-membership-mapper` (*Add organization ID* = ON) so immutable tenant UUIDs appear in JWTs.
- **Better Auth** runs inside `apps/web` (`genericOAuth` plugin configured for Keycloak with `scopes: ["openid", "profile", "email", "offline_access", "organization"]`, server-side sessions persisted in PostgreSQL schema `web`, `advanced.encryptTokens = true`, automatic refresh via `auth.api.getAccessToken`).
- **`iam` service** owns tenant metadata, RBAC/ABAC policy evaluation via an **OPA sidecar** (Rego v1), the **SCIM 2.0** server (syncing users/groups into Keycloak Admin API), and the SHA-256 hash-chained `iam.audit_log`.

## Consequences

- Full enterprise identity and SAML/SCIM compliance without building a custom IdP.
- Active TypeScript auth client with encrypted DB-backed refresh tokens.
