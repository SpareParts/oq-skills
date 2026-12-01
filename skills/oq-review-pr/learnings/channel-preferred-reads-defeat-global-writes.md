---
status: active
dimension: domain-integrity
date: 2026-11-30
---

# Before accepting a "writes the global variant, matching legacy storage" claim, read the READ side's ORDER BY — a channel-preferred read renders a global-only write invisible wherever a stale channel variant exists

Why: cms4 option reads are preference-ordered (language DESC, salesChannelId DESC for the admin helper; "channel-specific comes first" in the storefront OptionsVariantsLoader), so writing only the (NULL, NULL) variant changes nothing for any option that still carries a channel- or language-scoped row — typically a project whose Multishop module was later disabled. The cms4#47790 publish path pins "existing channel variants unchanged" as intended behavior, which is safe only while no ex-multishop project has stale channel variants. Reviews of scope-changing option writes must inventory the variant table state the write does NOT touch and name who reads it.
Evidence: shoptet/cms4#47790 (MIN-1021 BE slice) — ThemeEditorController::saveContactVisibility + ContactInformationGeneralCest::publishingVisibilityWithoutMultishopIgnoresPostedSalesChannel vs libraries/lib-common OptionsVariantsLoader::prepareRows.
