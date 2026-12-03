---
status: active
dimension: general
date: 2026-12-02
---

# A "review the delta on top of head X" assignment must first check ancestry; a rebase makes the stated range span the whole upstream history

Why: the range `<old-head>..<new-head>` is the change's own delta only while the old head is an ancestor of the new one. When the branch was rebased onto a newer base between the two reviews, the same range spans the whole upstream history (here 233 files, +5985/−1020, for a true delta of 6 files, +35/−2), and a reviewer who trusts it reviews other teams' commits or invents scope findings. Check first with `git merge-base --is-ancestor <old-head> <new-head>`; when it is not an ancestor, find the old head's rebased twin (same subject) in the new chain, diff the twin against the old head over the files the old chain touched (0 lines means the rebase introduced no drift), and review `git show <new-commit>` against its real parent.
Evidence: MIN-1029 (shoptet/cms4#49171, delta review 2026-12-02): the stated range b962f05075..24294c0900 showed 233 files because the branch had been rebased onto master 91fdc1f3b0; the old head's rebased twin 78d89997b8 was the reviewed commit's direct parent, and the true delta was 6 files, +35/−2.
