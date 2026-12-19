---
status: active
dimension: general
date: 2026-12-18
---

# A dibi fetchSingle()-based string|false → ?string normalization rarely changes behaviour — verify the single caller's coercion first

Why: dibi fetchSingle()-based adapters return false-on-empty, so the type change looks behavioural. Here getAddonRepositoryUrl(): string|false became ?string; its only caller passes the value through RowValue::string, where is_scalar(false) ? (string) false : '' and non-scalar null → '' both map to the empty string, so old and new are indistinguishable at the call site. Verify the single caller before flagging it as a behaviour change.
Evidence: shoptet/cms4#48199; cms/packages/Frontend/Helper/HtmlInclude.php (getAddonRepositoryUrl); AddonCodeRepository::getRepositoryUrl; vendor dibi Result.php fetchSingle returns false on no row.
