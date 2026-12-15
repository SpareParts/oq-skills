---
status: active
dimension: architecture
date: 2026-12-14
---

# Wrapping a renewable-lease callback API must keep the lease — typing the wrapper's callback `callable(): T` silently deletes the renewal contract for every caller

Why: when wrapping a callback API whose contract hands the caller a renewable lease (`withLock(callable(Lease))`), the wrapper must either renew internally or thread the lease through — and PHP's extra-argument tolerance makes the drop invisible at runtime.

Evidence: shoptet/cms4#50009 round 2 (MIN-1100) — `Contracts\Crm\StoreFee\StoreFeeWriteLock` vs `Crm\Multishop\StoreFee\StoreFeeLock` + `SlotBasedMarketCreationPolicy::createWithinLimit`.
