---
status: accepted
---

# Avoid Hidden Distributed Transactions

Strong consistency is required only inside one service or aggregate boundary. Cross-service consistency is eventual unless a synchronous call is deliberately chosen for a user-visible decision.

The target architecture must avoid hidden distributed transactions. Cross-context workflows must use explicit application workflows, sagas, event handlers, projections, and idempotent processing.
