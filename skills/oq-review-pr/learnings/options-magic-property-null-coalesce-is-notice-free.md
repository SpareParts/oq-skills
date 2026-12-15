---
status: active
dimension: general
date: 2026-12-14
---

# `?? null` on an Options magic property is the only access pattern that is neither a notice nor an exception — reviewers should not flag it as equivalent to `getValue()`

Why: `Shoptet\Lib\Common\Framework\Options::__get` throws `RuntimeException("Missing option …")` for absent rows; `getValue()` converts it to `E_USER_NOTICE` + default; `$options->CONST ?? null` goes through `__isset()` (false for absent rows) and is therefore notice-free.

Evidence: shoptet/cms4#44542 (MIN-1110) — libraries/lib-common/src/Framework/Options.php:969-1030; `getDefaultLanguageCode()`.
