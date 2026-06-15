---
status: accepted
---

# Use Platform Boundary Metering For Billing Baseline

Billing / Usage Accounting remains its own bounded context, but the modernization baseline keeps usage metering at the platform/function boundary. Domain-specific billing events are deferred until billing rules vary meaningfully by business context; this preserves the current behavior without pretending every request already has rich billing semantics.
