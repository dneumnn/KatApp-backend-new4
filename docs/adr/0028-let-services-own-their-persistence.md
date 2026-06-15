---
status: accepted
---

# Let Services Own Their Persistence

Each bounded-context service owns its durable persistence. Services must not share database tables, collections, schemas, or direct database reads.

Cross-service data access happens through published service APIs, published integration events, or projections owned by the consuming service. This keeps domain ownership enforceable even when implementation technologies change.
