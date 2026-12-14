---
status: active
dimension: general
date: 2026-12-14
---

# A null legacy-event param falls back to the EventManager's session user — check the fallback chain before reporting an unattributed audit entry

Why: `Event::hasParam` is `isset`-based, so `ModuleChangerHelper` passing `'adminUser' => null` makes `ModuleListener` fall back to the EventManager user, which `LegacyEventListenerMiddleware` sets to the logged-in admin on admin requests — a "history entry unattributed" finding dies on the second hop.
Evidence: PR shoptet/cms4#50010 review (MIN-1102, 2026-12-14); cms/packages/Core/Event.php:104-107, cms/packages/System/Middleware/LegacyEventListenerMiddleware.php:32-33, cms/packages/Modules/ModuleListener.php:18.
