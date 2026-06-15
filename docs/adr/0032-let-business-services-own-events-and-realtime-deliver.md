---
status: accepted
---

# Let Business Services Own Events And Realtime Deliver

Bounded-context services own their domain event names and payload semantics. Realtime Notifications owns connection management, entitlement filtering, and delivery attempts.

Realtime Notifications must not become a cross-domain event authority. It may translate eligible integration events into frontend-visible websocket events when required for legacy compatibility. This applies ADR `0007` to the target microservice architecture.
