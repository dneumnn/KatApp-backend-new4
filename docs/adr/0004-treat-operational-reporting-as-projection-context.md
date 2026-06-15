---
status: accepted
---

# Treat Operational Reporting As A Projection Context

Operational Reporting is a projection-like read context rather than an owner of Disaster, Patient, or Triage source entities. It owns reporting language such as durations and exports, while the source contexts remain responsible for the meaning and lifecycle of the underlying records.
