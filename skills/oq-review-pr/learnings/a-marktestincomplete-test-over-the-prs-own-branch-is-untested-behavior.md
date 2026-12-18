---
status: active
dimension: testing
date: 2026-12-17
---

# A `markTestIncomplete` (or skipped) test over a branch the PR itself adds is untested behavior, not coverage — flag it, and treat finishing the test as part of the change

Why: in the evidence PR the new market branch was the core of the fix, and the only test touching it was a `markTestIncomplete()` skeleton. That call aborts before any assertion, so the suite is green while the PR's central claim is verified nowhere. Internal review read the suite as safe — the stub's buses are never reached because the method returns early — and approved, but the branch shipped untested. The human reviewer flagged exactly that. Completing the test with three real methods (default branch; market branch pinning the query-bus choice, the closure actually running inside the sales-channel context, and URL composition; plus the inactive-module path) surfaced gaps the "safe" reading could not see: the skeleton called `create…Mock` helpers that existed nowhere in the repo, and its fixture product would have been stripped by `stripInvalidProductIds()`. A `markTestIncomplete`/`markTestSkipped` in the diff marks precisely the behavior the PR claims but does not verify, so report it as a finding on that claim — a test name is not coverage.
Evidence: shoptet/cms4#50179 (task MIN-1121, review 2026-12-17) — reviewer comment https://github.com/shoptet/cms4/pull/50179#discussion_r4962539325 on cms/packages/Email/Decorators/ProductRatingRequestMailDecorator.php:78 ("Market branch untested; decorator test is markTestIncomplete"); skeleton in tests/phpunit/cms/packages/Email/ReplacementDataDecoratorTest.php, completed in the follow-up commit "CZ3MUL1-1331: Complete the rating request decorator test, type $product as ?DocumentItem".
