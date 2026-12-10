---
status: active
dimension: testing
date: 2026-12-09
---

# An `id NOT IN (SELECT parentId …)` over a self-referencing menu table needs the IS NOT NULL guard AND a look-alike test row proving the guard is load-bearing

Why: parentId is nullable, so an unguarded NOT IN subquery poisons the whole condition — one NULL in the list and the filter matches nothing, blanking the entire menu, not just the section. The guard reads as noise ("parentId is never null in practice") precisely because the failure mode is total and silent; unless a test seeds a listed controller as a root/parentless row, deleting the guard keeps every test green. Same shape as the dot-suffix look-alike rule: add the near-miss row that makes the arithmetic locally un-simplifiable, and while there, combine the new clauses in one query — per-filter tests never execute the exact AND-ed shape production runs.
Evidence: shoptet/cms4#49235 review (MIN-1081, 2026-12-09) — cms/packages/Layout/Model/BackendMap.php:332-337; database/schema/st_cms.sql:226; tests/phpunit/cms/packages/Layout/Model/BackendMapRetailFiltersTest.php:48-76.
