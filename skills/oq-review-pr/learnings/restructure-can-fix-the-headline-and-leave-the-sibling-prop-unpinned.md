---
status: active
dimension: testing
date: 2026-12-14
---

# When a blocking critical asks for a props-level pin and the author answers by pinning a *different* prop, re-derive what remains unpinned at the same glue point before grading the response "addressed"

Why: the redesign here fixed the CTA (round-1 critical) and left `waitlist` at the exact same ternary, as unpinned as before.

Evidence: shoptet/cms4#50010 rounds 1→2 (MIN-1102) — `MarketOverviewController.php:70`.
