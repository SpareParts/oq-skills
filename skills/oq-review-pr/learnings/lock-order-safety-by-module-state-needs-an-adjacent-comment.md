---
status: active
dimension: domain-integrity
date: 2026-12-08
---

# Lock-order safety argued from an environmental invariant needs the invariant comment at the lock site — a lock-graph reviewer keeps re-flagging the latent cycle otherwise

Why: when a deadlock-free argument rests on an environmental invariant (a module on/off gate, a caller that only runs at creation time) rather than on aligned lock order, the abstract lock graph still contains the AB/BA cycle and nothing next to the code says why it is unreachable — the argument lives only in the PR description, and one future trigger that runs with the module ON reopens the deadlock. Ask for the argument where it is load-bearing: a one-line invariant comment at the lock site (the sparse-comments-allowed kind — an invariant the code cannot say), or a test pinning the exclusivity. Do not accept "superseded" for a lock-graph cycle without one of the two.
Evidence: shoptet/cms4#44496 (MIN-1071 review, 2026-12-08) — LanguageSynchronizer.php:69-81 locks default_language_code_frontend before the command's sales_channel_languages locks; safety rests on every non-trial sync dispatcher running with the multishop module OFF (MarketSynchronizationTrait.php:44-46) while the counterparty admin paths require it ON — argued only in the PR description vs Copilot's thread r4839545197.
