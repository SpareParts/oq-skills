---
status: active
dimension: architecture
date: 2026-12-09
---

# cms4's BackendMap is a shared sticky-filter service — new menu filters belong on the getAfterHeaderSectionMap clone, and only there

Why: BackendMap's filter setters (`excludeController`, `excludeSectionsOf`, `showInHiddenEshop`, `hiddenEshopMode`) accumulate on the instance, and several consumers use the shared service uncloned (getTariffMenu, getSuperAdminMenu, CRM navigation via `BackendMap::getInstance()`, the rights-editing tree). `LayoutAdminPackageHelper::getAfterHeaderSectionMap()` applies every menu-shaping filter to a `clone` (the "filters are sticky" comment at LayoutAdminPackageHelper.php:497), which is why the Retail filters corrupt nobody else. A future PR adding a BackendMap filter must apply it to that clone — applying it anywhere else leaks into the tariff menu, the superadmin menu and CRM navigation, and a suite whose tests also clone per test would stay green while production cross-contaminates.
Evidence: shoptet/cms4#49235 review (MIN-1081, 2026-12-09) — cms/packages/Layout/Helper/LayoutAdminPackageHelper.php:497-535, :568; cms/packages/Layout/Model/BackendMap.php:144-158,196-199.
