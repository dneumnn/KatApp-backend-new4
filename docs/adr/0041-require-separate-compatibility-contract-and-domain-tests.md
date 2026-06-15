---
status: accepted
---

# Require Separate Compatibility Contract And Domain Tests

Generated services are not compatible until tests prove compatibility and domain correctness.

The architecture requires legacy REST compatibility tests, legacy websocket compatibility tests, workflow compatibility tests, service contract tests, domain/application tests, and event contract tests. Domain and application tests must remain separate from frontend compatibility tests because passing compatibility tests alone does not prove bounded-context ownership or domain invariants are correct.
