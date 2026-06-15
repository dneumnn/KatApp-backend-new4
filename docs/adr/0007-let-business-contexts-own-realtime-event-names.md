---
status: accepted
---

# Let Business Contexts Own Realtime Event Names

Realtime Notifications owns websocket connections, entitlement filtering, and delivery attempts, but it does not own the meaning of business events. Event names and business semantics remain owned by the emitting bounded contexts so Realtime stays a transport and delivery context rather than a cross-domain event authority.
