# KatApp Backend Context Map

This map captures the logical bounded contexts inferred from the legacy KatApp
backend. The legacy implementation centralizes many concepts under
`domain/models`, `domain/query`, `domain/stores`, and function packages, so the
contexts below are domain boundaries, not a claim about the current package
layout.

## Extraction Evidence

- Chroma collection: `katapp-backend` with 165 indexed documents.
- Neo4j graph: `/extractor` project with Go packages, structs, methods, and
  `CALLS` edges.
- Product documentation: `README.md`, `docs/content/2_architecture/...`, and
  `docs/content/1_api/websocket/_index.md`.
- Code evidence: model structs in `domain/models/*`, query/store functions in
  `domain/query/*` and `domain/stores/stores.go`, REST functions under
  `funcs/rest/*`, websocket functions under `funcs/ws/*`, and cross-context
  call paths from `createtriage`, `addimage`, `gettenantbill`, and `wsconnect`.
- Persistence evidence: stores/tables for Users, Tenants, Triages, Patients,
  Disasters, Assignments, Hospitals, Vehicles, Billing, and WebSocketClients.

The OpenAPI JSON route table was not present in the indexed Chroma documents or
Neo4j document nodes. API surfaces below therefore use the indexed function
areas and handler names rather than exact route strings.

## Contexts

| Context | Proposed glossary path | Core responsibility | Owns / speaks about | Legacy function surface |
| --- | --- | --- | --- | --- |
| Tenant Administration | `src/tenant_administration/CONTEXT.md` | Tenant onboarding, tenant lookup, tenant activation, tenant contact data, invoice address data, and admin bootstrap. | Tenant, Tenant Key, Tenant Contact, Tenant Address, Invoice Address, Root User, Activated Tenant. | `funcs/rest/admins/registeradmin`, `funcs/rest/tenants/*` |
| Identity & Access | `src/identity_access/CONTEXT.md` | Human identity, device identity, login, activation, roles, rights, token claims, and authorization. | User, Device User, Role, Role Reference, Access Right, Authentication Claim, Activated User. | `funcs/rest/users/*`, `funcs/rest/devices/*`, `funcs/rest/roles/*`, `domain/access`, `domain/auth` |
| Disaster Management | `src/disaster_management/CONTEXT.md` | Disaster identity and disaster lifecycle as the operational anchor for triages, patients, vehicles, and exports. | Disaster, Disaster Category, Victim Count, Disaster Location, Disaster Time Window, Nearby Disaster. | `funcs/rest/disasters/getdisasters`, `funcs/rest/disasters/getdisaster`, disaster creation/update inside `createtriage` |
| Triage Management | `src/triage_management/CONTEXT.md` | Clinical triage capture, classification, triage timing, triage images, and triage-originated domain events. | Triage, Triage Classification, Triage Sub-Classification, Triage Measure, Triage Location, Triage Time Info, Triage Image. | `funcs/rest/triages/*`, analysis of individual triage duration |
| Patient Registry | `src/patient_registry/CONTEXT.md` | Records for triaged persons, patient demographics, patient lookup, patient updates, and patient-triage history. | Patient, Patient ID, Patient Health Condition, Patient Triage History, Patient Duration. | `funcs/rest/patients/*`, `funcs/rest/disasters/getpatients`, patient creation inside `createtriage` |
| Hospital Capacity | `src/hospital_capacity/CONTEXT.md` | Hospital locations and available bed capacity. | Hospital, Hospital Location, Available Beds. | `funcs/rest/hospitals/*`, `domain/query/hospitals.go` |
| Rescue Logistics | `src/rescue_logistics/CONTEXT.md` | Rescue vehicles and patient/disaster transport assignments. | Vehicle, Vehicle Type, License Plate, Origin, Call Signature, Vehicle Capacity, Rescue Vehicle Assignment, Assignment Destination, Assignment Status, Assignment Order, Occupancy. | `funcs/rest/vehicles/*`, `funcs/rest/assignments/*` |
| Operational Reporting | `src/operational_reporting/CONTEXT.md` | Projection-like analysis and export over disaster, patient, and triage data. | Triage Duration, Patient Duration, Disaster Patient Export, Disaster Triage Export, CSV Export. | `funcs/rest/analysis/*`, `funcs/rest/exports/*` |
| Billing / Usage Accounting | `src/billing/CONTEXT.md` | Tenant usage metering, cost estimation, billed request records, and bill aggregation. | Billed Request, Billing Context, Usage Counter, Tenant Bill, Compensation, Estimated Cost. | `domain/billing/*`, `funcs/rest/billing/gettenantbill`, automatic `FuncContext` billing |
| Realtime Notifications | `src/realtime_notifications/CONTEXT.md` | Websocket authentication, connection registration, entitlement-filtered event delivery, and websocket disconnect cleanup. | Realtime Connection, Websocket Client, Websocket Event, Connection ID, Entitled Client, Notification Attempt. | `funcs/ws/wsconnect`, `funcs/ws/wsdisconnect`, `domain/messenger`, `domain/models/websocket.go` |

## Supporting Technical Contexts

| Context | Responsibility | Notes |
| --- | --- | --- |
| Platform Runtime | HTTP/websocket adapters, health check/API info, deployment metadata, settings, logging, validation, error translation, database/bootstrap plumbing. | Technical context only. It should not own product language. |
| Shared Kernel | Stable cross-context primitives such as IDs, address-like value objects, geolocation primitives, and generic persistence abstractions. | Keep small. Promote terms out of the shared kernel whenever one product context clearly owns them. |

## Relationship Notes

- `Tenant Administration` defines tenant boundaries used by nearly every
  protected record. `Billing / Usage Accounting` aggregates by tenant key.
- `Identity & Access` is upstream of protected behavior. Rights such as
  `ActionCreateTriage`, `ActionViewHospital`, `ActionCreateAssignment`, and
  `WebSocket` gate other contexts.
- `Device User` currently behaves as a special user identity. It is stored in
  the User model with device metadata, queried via `FindDevicesByTenantKey`,
  and receives device tokens.
- `Triage Management` is the heaviest coordinator in the legacy code. The
  `createtriage.CreateTriage` call path validates a triage, hashes patient IDs,
  finds or creates a patient, finds or creates/updates a nearby disaster, and
  writes the triage.
- `Patient Registry` and `Disaster Management` are tightly coupled to triage
  creation, but they still have distinct language: patients are triaged
  persons represented in KatApp; disasters are operational incidents; triages
  are clinical observations.
- `Rescue Logistics` depends on Disaster and Patient identities but owns
  vehicle and assignment language. Vehicle lookup by disaster ID uses the
  vehicle's disaster list; assignments separately link vehicles, disasters,
  and patients.
- `Hospital Capacity` owns structured hospital identity, location, and bed
  availability. `Rescue Logistics` owns assignment destination language until a
  destination is explicitly modeled as a selected Hospital.
- `Operational Reporting` reads across Disaster, Patient, and Triage data. It
  is a projection-like read context: it owns reporting vocabulary, not the
  source entities.
- `Billing / Usage Accounting` is domain language even though metering is
  triggered at the platform/function boundary. It owns cost and usage terms;
  the platform boundary produces usage facts for it.
- `Realtime Notifications` owns connection state and entitlement-filtered
  delivery. Event names and business event meaning remain owned by the
  emitting business contexts.

## Context Relationships

```mermaid
flowchart TD
  Apps[Mobile Clients / Operational Dashboard] --> Platform[Platform Runtime]

  Platform --> Tenant[Tenant Administration]
  Platform --> IAM[Identity & Access]
  Platform --> Disaster[Disaster Management]
  Platform --> Triage[Triage Management]
  Platform --> Patient[Patient Registry]
  Platform --> Hospital[Hospital Capacity]
  Platform --> Logistics[Rescue Logistics]
  Platform --> Reporting[Operational Reporting]
  Platform --> Billing[Billing / Usage Accounting]
  Platform --> Realtime[Realtime Notifications]

  Tenant --> IAM
  IAM --> Tenant
  IAM --> Disaster
  IAM --> Triage
  IAM --> Patient
  IAM --> Hospital
  IAM --> Logistics
  IAM --> Reporting
  IAM --> Billing
  IAM --> Realtime

  Triage --> Disaster
  Triage --> Patient
  Triage --> Realtime
  Disaster --> Patient
  Disaster --> Triage
  Disaster --> Logistics
  Patient --> Triage
  Logistics --> Disaster
  Logistics --> Patient
  Logistics --> Hospital
  Reporting --> Disaster
  Reporting --> Patient
  Reporting --> Triage
  Billing --> Tenant
  Realtime --> IAM
```

## Legacy Implementation Compression

The legacy backend compresses product boundaries into broad implementation
folders:

- `domain/models`: shared structs for tenants, users, roles, disasters,
  triages, patients, hospitals, vehicles, assignments, billing, and websocket
  clients.
- `domain/query` and `domain/stores`: persistence access by model/table rather
  than by bounded context.
- `funcs/rest`: one function package per REST endpoint area.
- `funcs/ws`: websocket connect/disconnect handlers.

Modernization should not blindly mirror those folders as bounded contexts.
They are useful migration seams, but the domain language is finer-grained.

## Resolved Grilling Decisions

- Tenant Administration and Identity & Access are separate logical contexts.
  Tenant Administration owns tenant lifecycle; Identity & Access owns users,
  device users, roles, rights, and authentication.
- Device User remains a specialized User inside Identity & Access. There is no
  separate Device Access context yet.
- Disaster Management, Triage Management, and Patient Registry remain separate
  logical bounded contexts, even if an early modernization keeps them in one
  implementation module.
- Operational Reporting is a projection-like read context. It owns reporting
  vocabulary, not the source entities it reads.
- Hospital Capacity owns structured hospital identity/location/bed capacity.
  Rescue Logistics owns assignment destinations until destinations are modeled
  as selected Hospitals.
- Billing / Usage Accounting remains its own context, but its modernization
  baseline is synchronous platform-boundary request metering. Domain-specific
  usage events should wait until billing rules vary by business context.
- Realtime Notifications owns connection state and entitlement-filtered
  delivery. Event names remain owned by the emitting business contexts.

## Open Grilling Questions

- `Patient Health Condition`: is this only pre-existing health data captured
  for the Patient, or can it also include triage-time observations/findings
  that may belong to Triage Management? Status: open until domain knowledge is
  available.
