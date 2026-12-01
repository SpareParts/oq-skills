---
status: active
dimension: security
date: 2026-11-30
---

# An InheritPagePermission endpoint whose controller has no cms2_admin_section_map row degrades to logged-in-only access until the row exists

Why: `PageRouterMiddleware` resolves the attribute's controller via `AdminHelper::getAdminPageByController()`, which returns a `NullPageAdmin` (never registered as the `PageAdmin` singleton) when no row matches; `NullPageAdmin` hard-codes `permissionLevel = LOGGED_IN`, so `AdminAccessMiddleware` grants every logged-in admin and `PageAdmin::getInstance()` throws downstream (the 500 this PR fixed). Any JSON write endpoint shipped before its section-map migration (or after a row rename, e.g. CZ3MUL1-602's `rename_market_wizard_section_map_drop.sql`) silently loses per-user section enforcement in the deploy→migration window. Reviews of multishop JSON controllers must check the section-map row exists at review time, and the team should consider failing closed when the attribute resolves to `NullPageAdmin` on a write endpoint.
Evidence: shoptet/cms4#48782 — `cms/packages/Layout/Model/NullPageAdmin.php:24`, `cms/packages/Profiles/Helper/AdminHelper.php:61-71`, `cms/packages/System/Middleware/AdminAccessMiddleware.php:40-47`.
