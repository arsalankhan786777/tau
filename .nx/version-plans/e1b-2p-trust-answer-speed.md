---
filesystem: patch
---

A rooted view's `trustedEntries` answers faster. The Project Index's stat walk keeps up to 16 directory listings in flight as a rolling pool, so a slow directory no longer holds up the rest of its level, and the trust rule reads rule 1 beside rule 2. The rule, its order and its reads are otherwise unchanged.
