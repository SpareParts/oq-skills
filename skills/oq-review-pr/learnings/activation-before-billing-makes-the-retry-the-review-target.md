---
status: active
dimension: domain-integrity
date: 2026-12-14
---

# When activation precedes a billed write and the activator early-returns on "already active", trace the retry path, not only the failure response

Why: a mid-chain subscriber throw no longer bills anything, but the *retry* silently skips the failed side effects and bills on top of them; check also whether anything durable marks the activation incomplete.

Evidence: shoptet/cms4#50010 (MIN-1102) — `MultishopModuleActivator.php:27` + `ModuleChangerHelper::save()`.
