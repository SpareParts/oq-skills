---
status: active
dimension: domain-integrity
date: 2026-12-18
---

# A cron-loop "abort" claim needs the stage-machine semantics read once — name whether abort means dead-letter or retry

Why: MoveToDomainJob's new markDomainMoveAborted sets stage 7 (STAGE_MOVE_ABORTED), which getPendingDomains (exact stages 1/2/5) and getMovingDomain (stage < 6) both exclude and deleteOldRecords GCs after two weeks — a dead-letter, not a retry; the same loop's trial-project abort is the in-file precedent. A reviewer who reads "abort" as "retried next run" flags the wrong thing (or misses a poison pill).
Evidence: shoptet/cms4#48199; scripts/cron/MoveToDomainJob.php; cms/packages/Miscellaneous/MoveToDomainChecker.php (markDomainMoveAborted, getPendingDomains, getMovingDomain, deleteOldRecords).
