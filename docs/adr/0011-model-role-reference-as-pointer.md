---
status: accepted
---

# Model Role Reference As Pointer

A Role Reference assigned to a User is a pointer to the current Role, not a snapshot of that Role's Access Rights at assignment time. Role changes therefore affect Users through their references, which matches the glossary and avoids introducing historical permission snapshots without an explicit requirement.
