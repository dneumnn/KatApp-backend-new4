# KatApp Backend Target Architecture

This document defines the normative target architecture for the KatApp backend
modernization. It is intended for greenfield reimplementation with agentic
engineering.

The legacy backend is evidence for frontend-visible API compatibility, existing
domain behavior, accepted ADRs, and terminology. It is not the target
implementation structure. Do not derive the new architecture from legacy package
names such as `domain/models`, `domain/query`, `funcs/rest`, generated Gin
entrypoints, or generated Lambda entrypoints.

## Source Of Truth

Backend architecture decisions must be read in this order:

1. `ARCHITECTURE.md` for global architecture requirements.
2. `CONTEXT-MAP.md` for bounded contexts and context relationships.
3. `src/<context>/CONTEXT.md` for owned domain language.
4. `docs/adr/` for accepted system-wide decisions.
5. Source-controlled contracts for REST APIs, websocket compatibility, and
   integration events.

If a proposed implementation contradicts this file or an accepted ADR, update
the architecture decision explicitly before implementing the contradiction.

## Modernization Scope

The modernization target is a greenfield backend replacement. The new backend
must preserve frontend-visible behavior, but it must not preserve the legacy
internal architecture for its own sake.

The target architecture must:

- Preserve the legacy frontend-facing REST API contract.
- Preserve frontend-facing websocket connection and event behavior.
- Preserve business behavior that existing frontends depend on.
- Use legacy code and documentation as a behavioral reference only.
- Treat legacy data migration as out of scope.

## Architectural Style

The backend must follow a RESTful microservices architecture guided by DDD
principles.

Each bounded context is the default boundary for one independently deployable
service container. Exceptions, splits, merges, and renames require an ADR.

Target bounded-context services are:

- Tenant Administration
- Identity & Access
- Disaster Management
- Triage Management
- Patient Registry
- Hospital Capacity
- Rescue Logistics
- Operational Reporting
- Billing / Usage Accounting
- Realtime Notifications

Every bounded-context service must document:

- Owned aggregates, entities, and value objects.
- Commands and queries it accepts.
- REST contracts it exposes.
- Integration events it publishes and consumes.
- External service dependencies.
- Persistence it owns.
- Invariants it enforces.

## Quality Goals

Architecture decisions must optimize for these quality goals:

- High availability during real Disaster response.
- Burst scalability when many participants access KatApp at the same time.
- Low operating cost during normal low-load periods.
- Portability across container runtimes and orchestrators.
- Frontend compatibility without coordinated frontend releases.
- Clear service ownership for agentic generation and review.

These goals are binding architecture constraints. If a lower-level decision
trades one goal against another, record the tradeoff in an ADR.

## Platform Components

The API Gateway / compatibility edge is a deployable platform component, not a
bounded-context service.

The gateway must stay thin. It may perform:

- Routing.
- Authentication handoff.
- Legacy request and response shape translation.
- Legacy HTTP status and error shape mapping.
- Simple composition where a legacy endpoint requires data from more than one
  service.

The gateway must not own:

- Business rules.
- Domain decisions.
- Persistence.
- Long-running workflow state.
- Cross-context event semantics.

If gateway logic becomes complex, move that behavior into the owning
bounded-context service or an explicit application workflow.

`Platform Runtime` and `Shared Kernel` are supporting architecture concepts, not
business microservices. `Platform Runtime` covers technical edge concerns such
as routing, configuration, logging, health checks, validation plumbing, and error
translation. `Shared Kernel` must remain small and limited to stable technical
or cross-context primitives such as IDs, tenant identity primitives, timestamps,
geolocation primitives, and generic contract helpers. Product language belongs
inside bounded-context services.

## API Compatibility

The new backend must keep existing frontends working without coordinated
frontend releases.

Frontend-visible compatibility includes:

- REST routes.
- HTTP methods.
- Request JSON shapes.
- Response JSON shapes.
- Authentication expectations.
- Relevant status codes.
- Error response shapes.
- Websocket connection behavior.
- Websocket event behavior.

Internal service APIs may be more domain-shaped than the legacy API. The
gateway translates where the legacy frontend-facing contract differs from
internal service contracts.

Ambiguous or buggy legacy behavior must be documented before it is changed.

## Service Contracts

Every service must expose explicit source-controlled REST contracts for its
owned commands and queries.

REST is the normative service API style. A later technology decision may allow
another synchronous protocol for internal service-to-service calls, but any
synchronous interaction must still use a published service contract and must not
bypass ownership boundaries.

Contracts must be versioned:

- REST API contracts must define versioning and compatibility rules.
- Integration event schemas must define schema versions.
- Legacy compatibility contracts must define deprecation and change rules.

Generated implementation code must follow contracts, domain docs, and ADRs.
Generated code is not the source of truth for architecture.

## Communication

Use synchronous calls for immediate commands or queries that require a direct
answer from the service that owns the decision.

Use asynchronous integration events for domain facts, projections, realtime
notifications, billing updates, and eventual consistency across services.

Cross-service domain events must be durable integration events, not in-process
notifications. Integration events must:

- Be persisted durably enough to survive producer restarts.
- Be safe for idempotent consumption.
- Include event identity.
- Include event type.
- Include source service.
- Include tenant identity when tenant-scoped.
- Include occurrence time.
- Include schema version.
- Include correlation and causation information where available.

The exact broker, outbox, inbox, and schema registry technologies are technology
decisions.

## Consistency

Strong consistency is required only inside one service or aggregate boundary.
Cross-service consistency is eventual unless a synchronous call is deliberately
chosen for a user-visible decision.

The architecture must avoid hidden distributed transactions. Cross-context
workflows must use explicit application workflows, sagas, or event handlers with
idempotent processing.

Legacy workflows that coordinate multiple contexts must preserve
frontend-visible behavior. For example, the legacy triage creation behavior must
still appear as one compatible frontend command even if the new implementation
internally coordinates Disaster Management, Patient Registry, Triage Management,
Realtime Notifications, and Billing / Usage Accounting.

## Persistence Ownership

Each bounded-context service owns its durable persistence. Services must not
share database tables, collections, schemas, or direct database reads.

Cross-service data access must happen through:

- Published service APIs.
- Published integration events.
- Projections owned by the consuming service.

Operational Reporting must be built from projections or read models fed by
source services. It must not directly join operational databases owned by other
services.

## Tenancy And Identity

Multi-tenancy is a global invariant.

Every tenant-scoped business record must carry tenant identity. Every command,
query, event, projection, and websocket delivery path must preserve tenant
isolation.

`Tenant Key` is a stable public identifier, not a credential. Authentication and
authorization belong to Identity & Access.

Identity & Access is the source of truth for:

- Users.
- Device Users.
- Activated Users.
- Roles.
- Role References.
- Access Rights.
- Authentication Claims.
- Token behavior.
- Authorization behavior.

Other services enforce authorization using validated identity, tenant claims,
and product-level Access Rights. They must not become independent sources of
truth for roles or rights. Caching identity or authorization data is a technical
optimization only and must have explicit expiry or invalidation rules.

Access Rights are product-level grants, not endpoint permissions.

## Realtime Notifications

Bounded-context services own their domain event names and payload semantics.
Realtime Notifications owns connection management, entitlement filtering, and
delivery attempts.

Realtime Notifications must not become the owner of cross-domain event meaning.
It may translate eligible integration events into frontend-visible websocket
events when required for legacy compatibility.

Realtime connection state may be ephemeral compute-layer state. Durable client
registration, reconnection behavior, entitlement filtering, and delivery
attempts must be modeled explicitly.

## Billing

Billing / Usage Accounting is its own bounded-context service.

The initial modernization baseline is platform-edge request metering for REST
and websocket usage, plus infrastructure-adapter usage where applicable.
Domain-specific billing events are optional future extensions and should be
introduced only when billing rules vary meaningfully by bounded context.

## Validation And Errors

Protocol-level validation belongs at the edge. Each bounded-context service must
also validate its own commands and enforce its own domain invariants.

Service-internal errors should be expressed in the owning domain or application
language. The gateway maps those errors to the legacy frontend-visible HTTP
status codes and error response shapes.

External error responses and logs must not leak secrets, stack traces,
cross-tenant data, or clinical data.

## Security And Privacy

Security and privacy requirements apply across every service:

- Protect authentication secrets.
- Never treat public identifiers as credentials.
- Enforce tenant isolation at every service boundary and persistence boundary.
- Protect Patient ID values and other sensitive patient data.
- Avoid leaking tenant, identity, or clinical data through logs, events, errors,
  metrics, or traces.
- Keep authorization based on validated identity claims and product-level Access
  Rights.

Concrete cryptography, secret storage, and policy enforcement technologies are
technology decisions.

## Internal Service Structure

Each service must follow explicit internal layering:

1. Domain model and domain services at the core.
2. Application/use-case layer around the domain.
3. Adapters at the edge for REST, persistence, messaging, identity,
   observability, and platform integration.

Domain and application code must not depend on infrastructure frameworks,
transport details, database schemas, broker clients, or deployment runtime
details.

## Delivery

The target backend is container-first. Each bounded-context service and platform
edge component must build as an independently deployable container image.

The target deployment environments are container runtimes and orchestrators such
as Podman, Docker, and Kubernetes. The architecture must not rely on native
single-process deployment or FaaS as a driver.

Compute should be stateless wherever possible. Durable state belongs in owned
persistence or durable messaging. Realtime Notifications is the explicit
exception for ephemeral connection state.

## Observability And Operations

Every service and platform component must provide:

- Structured logs.
- Correlation or request IDs.
- Health endpoints.
- Readiness endpoints where applicable.
- Metrics.
- Tracing across synchronous and asynchronous boundaries.

Observability must preserve tenant, identity, and patient privacy.

## Testing Requirements

Generated services are not compatible until tests prove compatibility and domain
correctness.

The test strategy must include:

- Legacy REST compatibility contract tests.
- Legacy websocket compatibility tests.
- Workflow compatibility tests for key frontend-visible behavior.
- Service contract tests for each bounded-context service.
- Domain and application tests for each bounded-context service.
- Event contract tests for integration events.

Domain/application tests must stay separate from frontend compatibility contract
tests. Passing compatibility tests alone is not evidence that DDD boundaries are
correct.

## Repository Organization

The target backend should be organized as a monorepo with independently
deployable service containers.

The monorepo should contain:

- Global architecture requirements.
- Domain docs and ADRs.
- Source-controlled REST contracts.
- Source-controlled websocket compatibility contracts.
- Source-controlled integration event schemas.
- Bounded-context service implementations.
- Shared compatibility and contract tests.
- Service-local domain and application tests.
- Deployment and operations definitions.

The monorepo shape must not imply a shared runtime, shared database, shared
domain model, or shared deployment unit.

## Technology Decisions

Concrete implementation technologies are intentionally undecided.

This chapter is the placeholder for future decisions about:

- Implementation language.
- Web framework.
- API gateway implementation.
- Event broker.
- Persistence engines.
- Contract tooling.
- Observability tooling.
- CI/CD tooling.
- Runtime and orchestration details.

Do not choose or imply specific technologies in generated architecture or
implementation work until those choices are recorded in this chapter or in ADRs.
