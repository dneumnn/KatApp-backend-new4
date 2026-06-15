---
status: accepted
---

# Preserve Legacy Frontend Visible Contracts

The new backend must keep existing frontends working without coordinated frontend releases. Compatibility covers REST routes, HTTP methods, request JSON shapes, response JSON shapes, authentication expectations, relevant status codes, error shapes, websocket connection behavior, and websocket event behavior.

Internal service APIs may be more domain-shaped than the legacy API. The compatibility edge translates only where frontend-visible legacy contracts differ from internal service contracts. Ambiguous or buggy legacy behavior must be documented before it is changed.
