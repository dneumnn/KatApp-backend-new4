---
status: accepted
---

# Keep Access Rights As Product Level Grants

Access Rights remain product-level grants, not endpoint permissions. Legacy REST routes and internal service APIs may differ, so authorization language must be stable across transport and implementation changes.

This applies ADR `0010` to the target architecture. Services should authorize product actions, not route names or generated handler names.
