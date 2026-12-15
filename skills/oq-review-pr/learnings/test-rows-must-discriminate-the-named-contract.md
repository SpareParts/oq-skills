---
status: active
dimension: testing
date: 2026-12-14
---

# A test whose name asserts semantics X but whose rows all pass under semantics Y pins nothing about X — when a test name carries a contract, add the row that fails under the alternative reading

Why: `testOnlyATruthyOptionMarksTheProjectAsAlpha` with rows '1'/'0'/''/null passes identically under strict `=== '1'`.

Evidence: shoptet/cms4#50009 round 2 (MIN-1100) — `MultishopOptionsTest`.
