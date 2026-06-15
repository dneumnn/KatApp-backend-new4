---
status: accepted
---

# Treat Tenant Key As Public Stable Identifier

Tenant Key is a stable, public, human-readable identifier for a Tenant, not an authorization key or secret. Authentication and authorization must come from Identity & Access concepts, because treating Tenant Key as a credential would blur tenant lookup with access control.
