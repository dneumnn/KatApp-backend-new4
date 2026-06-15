---
status: accepted
---

# Use Monorepo For Independent Service Containers

The target backend should be organized as a monorepo containing global architecture requirements, domain docs, ADRs, source-controlled contracts, integration event schemas, service implementations, shared compatibility tests, service-local tests, and deployment/operations definitions.

The monorepo shape is for coordination and agentic generation. It must not imply a shared runtime, shared database, shared domain model, or shared deployment unit. Each service remains independently deployable as its own container.
