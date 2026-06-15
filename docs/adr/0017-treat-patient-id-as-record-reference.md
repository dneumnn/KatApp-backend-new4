---
status: accepted
---

# Treat Patient ID As Record Reference

Patient ID is a reference to a stored Patient record in KatApp, not civil identity or an identity-card number. The legacy backend hashes Patient ID values before storing and joining Patient and Triage records, but that is a storage/protection mechanism rather than a separate domain identity.
