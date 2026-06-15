---
status: accepted
---

# Keep Disaster Triage And Patient Contexts Separate

Disaster Management, Triage Management, and Patient Registry remain separate logical bounded contexts even though the legacy triage creation flow coordinates all three. Disasters are operational incidents, Triages are clinical observation records, and Patients are triaged persons represented in KatApp; collapsing them into one Incident Management context would hide important ownership boundaries during modernization.
