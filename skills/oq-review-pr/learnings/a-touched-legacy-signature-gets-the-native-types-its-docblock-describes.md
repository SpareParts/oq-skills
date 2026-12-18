---
status: active
dimension: code-quality
date: 2026-12-17
---

# A legacy signature the PR touches gets the native types its docblock already describes — docblock-only types on touched code are a finding

Why: the evidence PR extended `composeTemplateData()`, whose `@param DocumentItem|null $product` docblock line described a type the signature did not declare; the reviewer asked to type `$product` natively as `?DocumentItem`, and the now-redundant `@param` line was removed. A docblock is not enforced — the runtime accepts anything — while the native type is what PHPStan checks, so a declaration less precise than its own docblock is drift the analysis quietly tolerates. Touching a legacy method is the moment to move the type it already documents into the signature, the same modernization-by-touch rule that makes a touched legacy constructor move fully to property promotion. Flag any touched signature whose docblock is more precise than the declaration and type it in the same change instead of filing it separately.
Evidence: shoptet/cms4#50179 (task MIN-1121, review 2026-12-17) — reviewer comment https://github.com/shoptet/cms4/pull/50179#discussion_r4962539344 on cms/packages/Email/Decorators/ProductRatingRequestMailDecorator.php:91 ("Type `$product` natively as `?DocumentItem`.").
