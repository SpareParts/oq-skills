---
status: active
dimension: general
date: 2026-12-01
---

# A leftover cms4 scheduler row is schedulable only with visible = 1 and a non-@never crontab — read the columns and all three selection paths, not the baseline lastRunDate

Why: `SchedulerJobRepository::getAllJobs()` (the only enqueue source, used by `SchedulerRunner::enqueueScheduledJobs`), `getMessengerCronJobs()` and `SchedulerBackgroundRunner::getJobIdForJobCode` all filter `visible = 1`, and the migration-zero baseline already carries ~17 invisible `st_cms.scheduler` rows pointing at classes absent from `scripts/cron/` — an established, tolerated state. A baseline `lastRunDate` matching the crontab does NOT prove the row is schedulable today: read the `visible`/`crontab` columns and all three selection paths before predicting a fatal loop from an orphaned row. `JobBuilder`'s unguarded `new $jobClass` is reachable only for rows that pass the filters (or a manual run).
Evidence: shoptet/cms4#48814 review (MIN-1028); database/migration-zero/st_cms.sql; cms/packages/Scheduler/ (SchedulerJobRepository.php, SchedulerBackgroundRunner.php, JobRunner.php).
