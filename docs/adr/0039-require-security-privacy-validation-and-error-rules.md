---
status: accepted
---

# Require Security Privacy Validation And Error Rules

Security and privacy apply across every service. The architecture must protect authentication secrets, avoid treating public identifiers as credentials, protect Patient ID values and sensitive patient data, and avoid leaking tenant, identity, or clinical data through logs, events, errors, metrics, or traces.

Protocol-level validation belongs at the edge, but each bounded-context service validates its own commands and enforces its own invariants. Service errors use domain or application language internally; the compatibility edge maps them to legacy frontend-visible status codes and error response shapes without leaking secrets, stack traces, cross-tenant data, or clinical data.
