---
status: active
dimension: testing
date: 2026-12-09
---

# A routing guard on DB-matched names proves the code side of the drift only — name the DB-side gap it cannot cover

Why: when a code list of names is matched against a DB column (`cms2_admin_section_map.controller`) and guarded by a router test, the guard proves each name still resolves to a controller class — via route map, module locator, or naming convention (`class_exists('{Action}Controller')`). It proves nothing about the DB rows: a migration renaming a row's controller value re-activates the filter's target silently (item reappears / filter stops matching), and a class-derived name can even pass the convention fallback while matching no row at all. Review the guard's resolution chain, report which listed names pass only via the convention fallback, and judge the DB-side gap by visibility and recoverability — a menu item reappearing is recoverable; the same shape guarding access would not be. The seeded test DB usually holds too few rows to add a row-side guard; say so instead of demanding one.
Evidence: shoptet/cms4#49235 review (MIN-1081, 2026-12-09) — tests/phpunit/cms/packages/Layout/Menu/RetailAdminMenuRoutesTest.php:39-41 vs cms/packages/Routing/AdminRouter.php:422-428; PR body admits the 8-row seed.
