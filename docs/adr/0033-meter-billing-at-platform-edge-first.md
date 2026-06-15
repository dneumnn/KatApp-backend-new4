---
status: accepted
---

# Meter Billing At Platform Edge First

Billing / Usage Accounting is its own bounded-context service. The initial modernization baseline is platform-edge request metering for REST and websocket usage, plus infrastructure-adapter usage where applicable.

Domain-specific billing events are future extensions and should be introduced only when billing rules vary meaningfully by bounded context. This preserves ADR `0006` while allowing the implementation architecture to change.
