---
status: active
dimension: general
date: 2026-12-14
---

# A cypress DBOptions/DBCommon write already resets the project cache — queryDb's third argument flushes every ${projectId}:* Redis key after the MySQL commit

Why: queryTestDb (cypress_tests/cypress.config.ts:95-112) runs resetProjectRedis after the query when called with resetRedis = true, and resetRedis (cypress_tests/cypress/support/utils/redis.ts:46-73) deletes all ${projectId}:* keys in DBs 0 and 9 — blob, timestamp and invalidation keys alike. Every DBOptions.setOptions, setOptionsAndTranslate, deleteMarketOptionVariants and DBCommon.setModule/deleteModules write passes true. Claims like "direct DB writes skip the cache invalidation" or "no cache reset after the DB write" are therefore false for these helpers, and a cy.resetProjectRedis() right after one is dead weight; only raw cy.queryDb(...) calls without the third argument skip the flush. Verify which form a spec uses before accepting a "missing cache reset" finding.

Evidence: shoptet/cms4#49720 review (MIN-1107, 2026-12-14) — the PR body's follow-up claimed before()'s DBOptions.setOptions writes had "no cache reset"; an intermediate commit's cy.resetProjectRedis() after setOptions was removed as redundant (commit 46201f2).
