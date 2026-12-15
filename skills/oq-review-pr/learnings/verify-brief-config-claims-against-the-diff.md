---
status: active
dimension: general
date: 2026-12-14
---

# A delegation brief's claims about config-file changes are reviewable artifacts: recount them against the diff before repeating them

Why: the brief asserted `languages.spec.ts` was excluded from the multi configs; the diff only removed the dead `project_language.spec.ts` exclusion, and `languages.spec.ts`'s classic-only exclusion was pre-existing. Repeating the brief's version would have produced a false finding.

Evidence: shoptet/cms4#44542 (MIN-1110) — cypress_tests/cypress/config/{devenv,mobile}/multi.ts vs config/{devenv,mobile}/common.ts.
