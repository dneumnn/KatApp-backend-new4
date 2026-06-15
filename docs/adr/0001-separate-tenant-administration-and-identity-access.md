---
status: accepted
---

# Separate Tenant Administration From Identity & Access

Tenant Administration and Identity & Access are separate bounded contexts because tenant lifecycle and user authorization change for different reasons. Tenant Administration owns tenant onboarding, activation, public tenant identity, contact data, and admin bootstrap; Identity & Access owns Users, Device Users, Roles, Access Rights, authentication claims, and authorization behavior.
