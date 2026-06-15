---
status: accepted
---

# Defer Concrete Technology Decisions

Concrete implementation technologies are intentionally undecided. The architecture must not choose or imply a language, framework, API gateway product, event broker, persistence engine, contract tool, observability tool, CI/CD tool, or orchestration detail until that choice is recorded in `ARCHITECTURE.md` or an ADR.

Technology choices belong in a separate Technology Decisions chapter or dedicated ADRs. This keeps the target architecture valid whether the new backend is implemented in Go, Python, or another explicitly chosen technology.
