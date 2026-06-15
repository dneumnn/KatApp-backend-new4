---
status: accepted
---

# Use Synchronous Calls And Durable Events By DDD Need

Cross-service communication is chosen by DDD need. Use synchronous calls for immediate commands or queries that require a direct answer from the service that owns the decision. Use asynchronous integration events for domain facts, projections, realtime notifications, billing updates, and eventual consistency.

Cross-service events are durable integration events, not in-process notifications. They must survive producer restarts, be idempotently consumable, and carry event identity, type, source service, tenant identity when tenant-scoped, occurrence time, schema version, and correlation or causation information where available.
