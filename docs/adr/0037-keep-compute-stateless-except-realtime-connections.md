---
status: accepted
---

# Keep Compute Stateless Except Realtime Connections

Services and platform components should be stateless at the compute layer. Durable state belongs in owned persistence or durable messaging.

Realtime Notifications is the explicit exception for ephemeral connection state. Durable client registration, reconnect behavior, entitlement filtering, and delivery attempts must still be modeled explicitly rather than hidden in process memory.
