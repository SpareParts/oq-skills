---
status: active
dimension: general
date: 2026-11-30
---

# OptionsHelper::setOptionValue with a null language writes the default-language row AND the (null, NULL) fallback — other languages' variants stay untouched by design

Why: `isMultilingualOption` is data-driven (an option is "multilingual" iff any
`options_variants` row has `language IS NOT NULL`), so a null-language call resolves to the
project's default frontend language, updates `options_lng`/`options` plus the
`(defaultLang, NULL)` variant, and — because the resolved language equals the default — also
the `(NULL, NULL)` fallback. Per-language variants of other languages are never touched. The
cms4 team has declared contact *visibility* global by design ("only contact values may differ
per language", cms4#47790 commit 8eaae7094f); a review seeing per-language visibility rows
should treat them as unexpected state, and a null-language write leaving them stale is the
accepted behavior, not a bug.
Evidence: shoptet/cms4#47790 (MIN-1021, 2026-11-30) — OptionsHelper.php setOptionValue,
ThemeEditorController.php saveContactVisibility, tests/functional/Admin/ContactInformationGeneralCest.php.
