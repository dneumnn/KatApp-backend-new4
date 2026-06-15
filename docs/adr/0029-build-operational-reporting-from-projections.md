---
status: accepted
---

# Build Operational Reporting From Projections

Operational Reporting is implemented from projections or read models fed by source services. It must not directly join operational databases owned by Disaster Management, Patient Registry, Triage Management, or other services.

This applies ADR `0004` to the microservice target architecture: Operational Reporting owns reporting and export language, while source services own the underlying facts.
