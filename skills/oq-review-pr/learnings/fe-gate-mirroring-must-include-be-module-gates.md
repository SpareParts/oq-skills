---
status: active
dimension: domain-integrity
date: 2026-11-30
---

# When a FE step gate encodes a BE request validator's contract, diff the module/feature gates too — an ungated BE module check turns the FE's "valid" submit into a 500

Why: a FE gate that mirrors a BE validator's field rules still passes states the BE rejects later at a *module* check, because module gates live outside the request DTO (here `CreateMarketWizardSubmitRequestValidator` gates `currencies` but not `foreignLanguages`, while `Internationalization::createLanguage()` throws `QueueException('Module is not active.')` deep in the handler, wrapped as a 500). When aligning FE validation to a BE contract, enumerate the BE's module/activity checks for every sub-request, not only its field constraints — the asymmetry between two sibling gates in the same validator is the tell.
Evidence: shoptet/cms4#48782 — `cms/packages/Multishop/Application/Market/MarketCreate/Request/CreateMarketWizardSubmitRequestValidator.php:79-93` vs `:128-142`, `cms/packages/I18n/Helper/Internationalization.php:281-283`, `frontend/.../LanguagesAndCurrencies.tsx:17-31`.
