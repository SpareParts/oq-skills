---
status: active
dimension: testing
date: 2026-12-09
---

# Prove "X ran before Y" with an exclusive marker asserted absent before the run and observed at Y's seam

Why: when a behavior change removes the observable a test used as an ordering marker (e.g. a rename proving a sync ran before a cleanup callback), the replacement marker must satisfy three properties or the re-pin is weak: (1) its writer set is exclusive to X along the flow — grep every writer of the row/option and rule out the other participants (subscribers on events that do not fire, cleanups that only run after the seam, fixture setup covered by a pre-assertion); (2) it is asserted ABSENT before the run, so fixture noise or cross-test leakage cannot satisfy the in-callback assertion; (3) it is observed at Y's own callback, before any of Y's code executes. Each property is individually checkable from the diff, and the trio turns a cosmetic test fix into a real ordering pin.
Evidence: shoptet/cms4#44496 re-review (MIN-1071); tests/phpunit/scripts/cron/ManageMultipleLanguagesRemovalTest.php:206-224 — scoped `default_language_code_frontend` row, written unconditionally by SetSalesChannelLanguagesCommandHandler (:78-81 → SalesChannelOptions:20) during the synchronously-dispatched sync.
