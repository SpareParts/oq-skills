---
status: active
dimension: domain-integrity
date: 2026-12-08
---

# OptionsHelper::setOptionValue updates the project-wide options.value base row even for sales-channel-scoped writes — judge the impact by which reader consumes which column

Why: `setOptionValue` runs `UPDATE options SET value = …` on the project-wide base row unconditionally before writing the scoped variant (OptionsHelper.php:505-511), so a per-channel save churns a project-global column with per-channel values and fires the options-cache invalidation inside the transaction. The write is nevertheless inert for project reads: the wired `OptionsVariantsLoader` reads `options_variants.value` only (LEFT JOIN, OptionsVariantsLoader.php:60-73) and `getOptionValue` reads `options_variants` only (:234-241) — a missing global variant row yields NULL, not the base column. Judge scoped-write findings by which reader consumes which column: the base-column write costs locks and mid-transaction cache invalidation, not wrong values; the fix is a variant-only write or a documented intent.
Evidence: shoptet/cms4#44496 (MIN-1071 review, 2026-12-08) — Copilot's September thread r4023871368 re-verified at head 1c411c5328; SetSalesChannelLanguagesCommandHandler.php:78 → SalesChannelOptions.php:20.
