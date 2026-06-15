---
status: accepted
---

# Enforce Tenant Isolation And Identity Ownership

Multi-tenancy is a global invariant. Every tenant-scoped business record, command, query, event, projection, and websocket delivery path must preserve tenant identity and tenant isolation.

Identity & Access is the source of truth for Users, Device Users, Activated Users, Roles, Role References, Access Rights, Authentication Claims, token behavior, and authorization behavior. Other services enforce authorization using validated identity, tenant claims, and product-level Access Rights. `Tenant Key` remains a stable public identifier, not a credential.
