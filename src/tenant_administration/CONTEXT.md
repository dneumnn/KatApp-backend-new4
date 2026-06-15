# Tenant Administration

Tenant Administration manages organizations that use KatApp, including their onboarding state, public identity, contact information, and billing-facing address information.

## Language

**Tenant**:
An organization registered to use KatApp.
_Avoid_: Customer, client, account

**Tenant Key**:
A stable, public, human-readable identifier for a Tenant.
_Avoid_: Slug, account key, authorization key

**Tenant Contact**:
The person or contact channel responsible for a Tenant's administrative communication.
_Avoid_: User contact, owner

**Tenant Address**:
The operational address associated with a Tenant.
_Avoid_: Customer address

**Invoice Address**:
The address used for billing documents for a Tenant.
_Avoid_: Billing address

**Root User**:
The bootstrap administrative User created when a Tenant is registered.
_Avoid_: Owner, superuser, tenant owner

**Activated Tenant**:
A Tenant that has been approved for active use of KatApp.
_Avoid_: Enabled tenant, verified tenant
