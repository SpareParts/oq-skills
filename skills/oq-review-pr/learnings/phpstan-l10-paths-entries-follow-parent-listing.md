---
status: active
dimension: general
date: 2026-12-14
---

# A single-file `paths:` entry under an already-listed parent directory is redundant — check both directions whenever the analyzed-paths list changes

Why: the mistake recurs when a PR touches the list again — round 2 of #50009 added three more redundant entries after round 1 flagged the pattern. Check both directions (redundant entry; new file under no analyzed path) whenever the list changes.

Evidence: shoptet/cms4#50009 rounds 1–2 (MIN-1100) — phpstan-l10 paths entries.
