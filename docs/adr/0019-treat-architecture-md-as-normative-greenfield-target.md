---
status: accepted
---

# Treat Architecture.md As Normative Greenfield Target

`ARCHITECTURE.md` is the normative target architecture for KatApp backend modernization. The new backend is a greenfield reimplementation generated from the target architecture, domain docs, ADRs, and source-controlled contracts.

The legacy backend is a reference for frontend-visible compatibility, existing behavior, terminology, and accepted decisions. It is not the target implementation structure. Agents must not derive the new architecture from legacy package names such as `domain/models`, `domain/query`, `funcs/rest`, generated Gin entrypoints, or generated Lambda entrypoints.

Legacy data migration is out of scope for the global architecture requirements.
