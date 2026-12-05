---
status: active
dimension: general
date: 2026-12-05
---

# A character-class relaxation widens only the positions the need names — probe the anchor edges it newly admits and the stored data behind them

Why: relaxing an anchored label pattern `[a-z0-9-]` → `[a-z0-9_-]` at BOTH anchors
(`^[a-z0-9_]([a-z0-9_-]*[a-z0-9_])?$`) admits inputs the stated need never asked for
(`_acme-challenge.x.myshoptet.com`, `_.myshoptet.com` — labels with a leading or trailing
underscore); the legacy-slug need was interior underscores only, so
`^[a-z0-9]([a-z0-9_-]*[a-z0-9])?$` carries the whole relaxation. When a diff loosens a
validation pattern: (1) widen only the positions the need names; (2) enumerate the edge inputs
the widened anchors newly accept and say why each is acceptable; (3) check the stored data at
those edges before keeping them ("check that no stored slug has a leading or trailing `_` first").
Evidence: team review on shoptet/cms4#49171 (MIN-1029,
https://github.com/shoptet/cms4/pull/49171#pullrequestreview-6147212779): the reviewed head b962f050
allowed edge underscores in applications/cms/src/ProjectDomains/Domain/Model/DomainName.php:62 and
DomainNormalizer.php:121; the interior-only pattern landed on the PR after the review. General beyond
that PR: every validation-pattern relaxation (domains, codes, slugs) has the same anchor-edge trap.
