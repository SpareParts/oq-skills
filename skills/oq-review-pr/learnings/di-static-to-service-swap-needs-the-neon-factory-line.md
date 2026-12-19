---
status: active
dimension: code-quality
date: 2026-12-18
---

# A deprecated-static → injected-service swap is only behaviour-identical when the DI registration returns the singleton

Why: ProjectProvider::getInstance() → injected ProjectProvider looked like it could break identity, but config/app/services.neon registers the service as `factory: Shoptet\Project\ProjectProvider::getInstance()`, so the DI service IS the singleton; the deprecated annotation points at DI and the neon line is what makes the swap safe. Check the neon factory line before accepting "pure refactor".
Evidence: shoptet/cms4#48199; cms/packages/Frontend/Helper/HtmlInclude.php (PLACEHOLDER_PROJECT_ID); config/app/services.neon:41.
