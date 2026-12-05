---
status: active
dimension: security
date: 2026-12-04
---

# A path-containment fix must sweep every file-op reader of the stored column, not only the flows named in the ticket

Why: a containment PR that hardens the copy/publish flows but leaves `unlink()` flows on the same
stored client-controlled column closes only half the ticket's vulnerability statement. PR #49328
(cms4) guarded banner copies in three flows and the merchant-photo delete, but `Banner::deleteImage()`,
`BannerDetailController`'s switch-to-text unlink, and `DeleteLanguageTableManager::deleteBanners()`
still `unlink()` raw `banners_lng.fileName` — the exact arbitrary-delete class the PR's Why section
claims to remove, reachable through ordinary admin actions. The sweep is mechanical: grep every
file operation (`unlink`, `copy`, `rename`, `deleteIfExists`, `file_exists`-guarded deletes) over the
stored column's helpers (`getBannerUrl` etc.), not just the code paths the ticket names.
Evidence: shoptet/cms4#49328 review (MIN-1041, 2026-12-04); cms/packages/Layout/Model/Banner.php:332-344,
admin/controllers/BannerDetailController.php:201-205, cms/packages/I18n/Manager/DeleteLanguageTableManager.php:161-172.
