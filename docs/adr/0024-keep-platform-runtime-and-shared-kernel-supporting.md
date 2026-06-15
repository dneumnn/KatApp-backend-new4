---
status: accepted
---

# Keep Platform Runtime And Shared Kernel Supporting

`Platform Runtime` and `Shared Kernel` are supporting architecture concepts, not business microservices.

Platform Runtime covers technical edge concerns such as routing, configuration, logging, health checks, validation plumbing, and error translation. Shared Kernel must remain small and limited to stable cross-context primitives such as IDs, tenant identity primitives, timestamps, geolocation primitives, and generic contract helpers. Product language belongs inside bounded-context services.
