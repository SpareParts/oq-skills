---
status: active
dimension: general
date: 2026-12-04
---

# scripts/cron jobs get their inject* methods called reflectively by JobRunner in production — an inject method is real wiring, not test-only scaffolding

Why: cron jobs are instantiated with plain `new $jobClass(...)` in `Scheduler\JobBuilder`,
which looks DI-less, but `JobRunner::setupJobServices()` (cms/packages/Scheduler/JobRunner.php:442-465)
runs before `run()` and calls every public `inject*` method with `container->getByType()` on each
parameter's type. So a job's `injectX(SomeInterface $x)` IS production wiring as long as the
interface has a registered implementation (e.g. Shoptet\Filesystem\RealpathContainedFileResolver in
cms/packages/Filesystem/config.neon). A reviewer questioning "is this injected anywhere?" should
verify setupJobServices + the neon registration, not the job's constructor.
Evidence: shoptet/cms4#49328 review (MIN-1041, 2026-12-04); scripts/cron/MultiLanguageFilesRepairJob.php:29-31,
cms/packages/Scheduler/JobRunner.php:159,442-465, cms/packages/Filesystem/config.neon:4.
