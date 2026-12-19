---
status: active
dimension: general
date: 2026-12-18
---

# nette/utils >= v4.0 FileSystem::delete() is a silent no-op on missing paths and FileSystem::write() creates the parent directory — cms4 code needs no file_exists/mkdir guards, so don't ask for them

Why: master-era code guarded unlink with file_exists; the vendored nette/utils v4.1.5 FileSystem::delete (src/Utils/FileSystem.php:101-121) returns silently when the path matches neither is_file nor is_dir, and FileSystem::write (lines 214-223) calls createDir(dirname) first — remove()/create() on a project that never wrote the file cannot throw and first writes into a fresh market directory work.
Evidence: vendor/nette/utils v4.1.5 src/Utils/FileSystem.php:101-121, 214-223; shoptet/cms4#48199 cms/packages/Seo/StaticFile/MarketStaticFileStorage.php.
