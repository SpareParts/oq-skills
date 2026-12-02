---
status: active
dimension: general
date: 2026-12-01
---

# When a PR swaps a house-pattern drop migration for a manual Post-Install step, a reviewer's "what about that record?" needs the answer in the thread

Why: a human reviewer's question inside an approving review is a finding-shaped signal — the material answer exists (what the manual path cleans versus the migration pattern), but the thread still needs it, or the migration comes back. Verify what each path actually cleans: cms4's UI `adminDeleteOrphanAction` deletes `scheduler` + `scheduler_log_last` while `scheduler_log` cascades via FK and `scheduler_run_queue` has none; the house migration pattern (idempotent DELETEs resolving by `code`) cleans all four tables explicitly, runs on every environment, and leaves no deploy-to-manual-step window.
Evidence: shoptet/cms4#48814 review (MIN-1028); admin/controllers/SchedulerController.php (adminDeleteOrphanAction); the migration pattern, e.g. CZ3MOA1-286 remove_push_optin_baseline_report_job_drop.sql.
