---
status: active
dimension: general
date: 2026-12-01
---

# When a fix replaces an all-or-nothing transfer with phases, review what a retry of the failed operation sees — a phase that lands objects early turns the "already have it" checks into silent no-ops

Why: a phased transfer that fails late leaves the earlier phases' output in place, and any idempotent retry consults "already have it" checks (object presence, row existence, file created) to skip finished work. A phase that lands objects before the operation completes makes those checks lie: the retry skips the unfinished part as if it were done, emits no error, and the system records success-adjacent state (here: a handoff reporting "nothing" while the branch tip arrived without its payload). Reviews of such fixes must trace each failure point (phase N fails) forward into the retry and ask: what does the next attempt see, what does it skip, and what record does it emit — the all-or-nothing operation the fix replaced did not need this question.
Evidence: shoptet/multishop-software-factory#199 (MIN-1024 review round) — the delegation handoff's new two-phase fetch landed a branch's tip commits in phase 1; a forced phase-2 failure left the platform's automatic retry (same delegation id, up to MAX_HANDOFF_ATTEMPTS) seeing the tip object present and silently skipping the branch (apps/workspace-manager/src/handoff.ts branch-skip check; reproduced empirically in review; fixed in the same PR with a pending-tips marker).
