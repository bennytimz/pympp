---
pympp: patch
---

Defer the `PaymentError` for async generator (streaming) request bodies until a 402 response actually requires a replay. Previously this was raised before the initial dispatch, breaking streaming uploads to endpoints that never return 402.
