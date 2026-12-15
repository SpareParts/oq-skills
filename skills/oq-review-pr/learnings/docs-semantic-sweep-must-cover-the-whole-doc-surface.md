---
status: active
dimension: general
date: 2026-12-14
---

# When a PR rewrites a module-state rule in API docs, grep the whole schema/doc tree for the old qualifier, not just the fields the PR came for

Why: regenerated bundles are consistent *by construction* (CI's OpenAPI diff check enforces source⇄bundle parity), so the reviewable surface is the source schemas; this PR updated 2 fields and left 17 sibling descriptions in 8 files stating the retired rule, which the bundles then faithfully shipped. A one-command `grep -rn "<old qualifier>" api/app/Presenters api/doc` catches it.

Evidence: shoptet/cms4#44542 (MIN-1110) — def.neon:4309…7920, bannerList/article*/systemJobs schemas vs eshop.get.neon:611.
