---
status: accepted
---

# Use RESTful Microservices Guided By DDD

The target backend architecture is a RESTful microservices architecture guided by DDD principles. Services expose explicit REST contracts for their owned commands and queries, and their internal models should be shaped by bounded-context language rather than legacy endpoint packages or database tables.

Service-to-service synchronous communication may use a different protocol later if a technology decision explicitly chooses one, but the architecture-level rule remains: calls must go through published service contracts and must not bypass ownership boundaries.
