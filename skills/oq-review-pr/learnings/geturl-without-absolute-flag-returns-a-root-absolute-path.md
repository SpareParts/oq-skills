---
status: active
dimension: security
date: 2026-12-04
---

# FileSystemHelper::get*Url($name) without the absolute flag returns a root-absolute URL string, so file_exists()/unlink() on it never fire — dead delete code hides next to live unguarded deletes

Why: `getBannerUrl($dbFileName)` (no `true`) yields `/user/banners/x.png`, which on Linux is an
absolute filesystem path from `/`, so `file_exists()` is always false and the guarded `unlink()`
below it is dead code — banner files are silently never deleted on banner-element delete. Two
review consequences: (1) a "this delete path never runs" observation does not make an unguarded
unlink safe — someone 'fixing' it by adding `true` re-arms it as a live unguarded delete; (2) when
sweeping for unguarded deletes, treat URL-form joins as latent, not absent.
Evidence: shoptet/cms4#49328 review (MIN-1041, 2026-12-04); cms/packages/Layout/Model/Banner.php:309-323
vs admin/controllers/BannerDetailController.php:202-205 (the `true`-form twin that IS live).
