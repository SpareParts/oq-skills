---
status: active
dimension: code-quality
date: 2026-12-14
---

# `@phpstan-impure` on a re-read method needs its reason inline — removing it makes PHPStan infer the second read as always-false

Why: the same on-site-trail rule as phpstan-str-ends-with-mixed-quirk-needs-pinned-idiom.md: the annotation is load-binding (a counterfactual L10 probe without it yields `if.alwaysFalse` at the re-read), so a future cleanup that "simplifies" it away breaks level 10; the repo's closest twin writes the reason on the same line (`@phpstan-impure read again after the document was written`, SendPeppolDocumentByHandCommandHandler.php:121).
Evidence: PR shoptet/cms4#50010 review (MIN-1102, 2026-12-14); cms/packages/Multishop/Infrastructure/Module/MultishopModuleActivator.php:44 (counterfactual L10 probe).
