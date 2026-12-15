---
status: active
dimension: domain-integrity
date: 2026-12-14
---

# `Scheduler\JobRunner` deactivates a queued job whose scheduler row carries a module that is inactive for the project — a migration setting `scheduler.module = NULL` is load-bearing, not cosmetic

Why: a migration setting `scheduler.module = NULL` is therefore load-bearing for "already queued jobs survive module deactivation" acceptance criteria: without it, queued legacy jobs whose module was turned off could be silently dropped.

Evidence: shoptet/cms4#44542 (MIN-1110) — cms/packages/Scheduler/JobRunner.php:135-147; the PR's migration line 1.
