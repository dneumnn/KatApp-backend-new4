---
status: accepted
---

# Model Device User As A Specialized User

Device User remains a specialized kind of User inside Identity & Access rather than a separate Device Access context. The legacy backend stores device-facing identities in the user model and grants them access through the same role and activation mechanisms, so splitting them now would create a boundary before the domain language justifies it.
