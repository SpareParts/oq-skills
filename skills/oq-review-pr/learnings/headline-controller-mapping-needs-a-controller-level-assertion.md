---
status: active
dimension: testing
date: 2026-12-14
---

# A controller mapping that delivers a PR's headline is unpinned when unit tests cover the gate class and FE tests hand-build props — require one assertion at the controller/props level

Why: gate unit tests and FE schema tests leave the ternary that connects them untested; inverting it reverts the feature (or mis-gates lower tariffs) with every suite green.
Evidence: PR shoptet/cms4#50010 review (MIN-1102, 2026-12-14); admin/controllers/MultiShop/MarketOverviewController.php:74 vs tests/unit/cms/packages/Multishop/Infrastructure/Market/AdditionalMarketOrderingAccessTest.php and the FE page.test.tsx hand-built props.
