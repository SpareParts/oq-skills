---
status: active
dimension: testing
date: 2026-12-02
---

# When a relaxation moves an input across a rule boundary (FORMAT → later guard), a single assertCount(1)+code test at the shared entry pins BOTH the relaxation and the guard

Why: relaxing a format rule does not un-guard the input when a later rule still rejects it — the input only changes violation type. A test at the shared entry asserting exactly one violation of the expected code fails on both regressions: if the relaxation regresses, the violation comes back with the old code; if the later guard is removed, the count changes. The pin works because the validator fail-fasts format-first; it complements single-violation-tests-do-not-pin-fail-fast-order, which pins step order through multi-violation inputs instead.
Evidence: MIN-1029 (shoptet/cms4#49171, review 2026-12-02): DomainDataValidatorTest.php:419-425 (`testAnInternalUnderscoreHostIsTypedAsTaken`, assertCount(1) + the TAKEN violation code) pins both the interior-underscore relaxation in DomainName::isValid/DomainNormalizer::isValid and the validateNotShoptetOperated guard (DomainDataValidator.php:27-59,73-82); requested by the team review in pullrequestreview-6147212779.
