---
status: accepted
---

# Layer Services Around Domain Application And Adapters

Every bounded-context service follows an internal layering rule: domain model and domain services at the core, application/use-case layer around the domain, and adapters at the edge for REST, persistence, messaging, identity, observability, and platform integration.

Domain and application code must not depend on infrastructure frameworks, transport details, database schemas, broker clients, or deployment runtime details. This gives agentic generation a stable structure without forcing a specific implementation language.
