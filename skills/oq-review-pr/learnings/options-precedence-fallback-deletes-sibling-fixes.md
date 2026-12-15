---
status: active
dimension: domain-integrity
date: 2026-12-14
---

# When a PR reorders option precedence (e.g. `default_language_code_frontend` ?? `default_language_code`) and removes an older axis (`frontend_text_locale`), grep the test registry for tests pinning the OLD precedence and read the PR/issue that added them

Why: the deleted `LocalizationFrontendStaleDefaultLanguageTest` was the regression guard of a named production incident (#37848), and nothing in the new PR description referenced it.

Evidence: shoptet/cms4#44542 (MIN-1110) vs #37848 — `LocalizationFrontend::resolveFrontendLocale()` at head.
