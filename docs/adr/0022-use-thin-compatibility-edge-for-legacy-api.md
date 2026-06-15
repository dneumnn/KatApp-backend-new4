---
status: accepted
---

# Use Thin Compatibility Edge For Legacy API

The API Gateway / compatibility edge is a deployable platform component, not a bounded-context service. It exists to preserve the legacy frontend-facing REST and websocket contracts while routing to the new bounded-context services.

The gateway may handle routing, authentication handoff, legacy request/response translation, error mapping, and simple composition required by legacy endpoints. It must not own business rules, persistence, domain decisions, long-running workflow state, or cross-context event semantics. If gateway logic becomes complex, move that behavior to the owning service or an explicit application workflow.
