---
status: active
dimension: code-quality
date: 2026-12-14
---

# Consolidating a `!== '1'`-style flag read into an options class is the moment its one-line "why" is most at risk — check the moved production line, not just that the semantics and tests moved

Why: the deleted wrapper class usually carried it.

Evidence: shoptet/cms4#50010 (MIN-1102) — `AdditionalMarketOrderingFlag` → `MultishopOptions::isAdditionalMarketOrderingPaused()`.
