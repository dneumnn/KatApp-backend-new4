---
status: accepted
---

# Map Bounded Contexts To Independent Service Containers

Each bounded context from `CONTEXT-MAP.md` is the default boundary for one independently deployable service container. The target services are Tenant Administration, Identity & Access, Disaster Management, Triage Management, Patient Registry, Hospital Capacity, Rescue Logistics, Operational Reporting, Billing / Usage Accounting, and Realtime Notifications.

Future service renames, splits, merges, or boundary changes require ADRs. Temporary implementation convenience must not erase the domain ownership described in the context docs.
