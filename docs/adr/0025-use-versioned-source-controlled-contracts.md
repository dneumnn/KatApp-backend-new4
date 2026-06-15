---
status: accepted
---

# Use Versioned Source Controlled Contracts

Source-controlled contracts are mandatory architecture inputs. REST APIs, websocket compatibility, and integration events must be documented independently from implementation code.

REST contracts, event schemas, and legacy compatibility contracts must be versioned and must define compatibility and deprecation rules. Generated code follows contracts, domain docs, and ADRs; generated code is not the source of truth for architecture.
