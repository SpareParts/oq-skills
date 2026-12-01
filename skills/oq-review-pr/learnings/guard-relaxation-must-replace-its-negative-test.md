---
status: active
dimension: domain-integrity
date: 2026-11-30
---

# When a PR relaxes an authorization guard, the same PR's test diff must show the deleted negative test's replacement — a vanished 403 test with no successor is the trace of a silently widened write surface

Why: a guard's guarantee usually exists only as a negative functional test (403 + unchanged row). Relaxing the guard REQUIRES deleting that test, and the reviewer sees "test removed" as mechanical cleanup unless they diff the test file against master. On shoptet/cms4#47790 the `!$market->isPrimary → 403` guard for module-off submits was removed together with `moduleInactiveCannotUpdateSecondaryMarket`; the replacement tests asserted only `count(markets) === 1`, so writes to secondary markets of ex-multishop projects were silently accepted. Always: (1) grep the base's test suite for tests that assert the old guard, (2) check each still exists or has a successor pinning the NEW boundary, (3) compare the documented intent ("the sole market") with the implemented boundary (any market).
Evidence: shoptet/cms4#47790 (MIN-1021 BE slice) — MarketSettingsSubmitController.php:45-48 vs master; deleted moduleInactiveCannotUpdateSecondaryMarket.
