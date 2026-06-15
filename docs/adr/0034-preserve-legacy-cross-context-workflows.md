---
status: accepted
---

# Preserve Legacy Cross Context Workflows

Legacy workflows that coordinate multiple contexts must preserve frontend-visible behavior even when the new implementation splits responsibility across services.

For example, legacy triage creation appears to the frontend as one compatible command while internally coordinating Triage Management, Patient Registry, Disaster Management, Realtime Notifications, and Billing / Usage Accounting. The new architecture may implement this with an application workflow, saga, synchronous calls, events, or a combination, but the externally visible behavior must remain compatible.
