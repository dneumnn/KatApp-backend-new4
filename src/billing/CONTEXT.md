# Billing / Usage Accounting

Billing / Usage Accounting records tenant usage and turns usage into estimated cost and bill views.

## Language

**Billed Request**:
A recorded unit of tenant usage for one handled request or websocket lifecycle action.
_Avoid_: Invoice line, billing event

**Billing Context**:
The accumulated usage counters for a handled request before they are recorded.
_Avoid_: Metering context, usage context

**Usage Counter**:
A count of a resource category consumed while handling a request.
_Avoid_: Metric, usage stat

**Tenant Bill**:
A bill view summarizing Billed Requests for a Tenant.
_Avoid_: Invoice, statement

**Estimated Cost**:
The calculated infrastructure cost derived from Usage Counters.
_Avoid_: Price, charge

**Compensation**:
The amount added to Estimated Cost to produce a billable total.
_Avoid_: Margin, markup
