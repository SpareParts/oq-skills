---
status: active
dimension: general
date: 2026-12-08
---

# Recount a PR body's "still depends on X / Y drops it later" claims per file — a guard removed in one file while kept in another is an unlisted behavior change

Why: behavior-change lists and "condition still applies" claims are written per feature, but guards live per call site. A PR that keeps an add-on/mode condition in one class while silently deleting the same early-return in a sibling class (here: kept in LanguageSynchronizer, removed from SyncOptionsToGlobalSubscriber::syncDefaultLanguage, whose removed docblock carried the why) ships a real, reachable behavior change that the description's "reviewed and deliberate" list does not surface. Diff every early-return/condition the body mentions across ALL files the PR touches, not just the class the body names.
Evidence: shoptet/cms4#44496 (MIN-1071, 2026-12-08) — description claim 1 vs cms/packages/Multishop/Application/Market/Subscribers/SyncOptionsToGlobalSubscriber.php:148.
