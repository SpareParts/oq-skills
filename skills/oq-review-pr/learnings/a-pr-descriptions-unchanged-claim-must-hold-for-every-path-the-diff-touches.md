---
status: active
dimension: general
date: 2026-12-17
---

# A PR description's "X is unchanged" claim must hold for every path the diff touches — audit the edge cases before asserting it

Why: the evidence PR's description said the primary-market prefix stays unchanged. In fact the diff routes channel-ful orders with a market canonical URL through that URL, so the prefix *can* change — a case outside the ticket's acceptance criteria but inside the diff's reach. Internal review had found exactly this nuance and asked for one sentence in the description; the sentence then written overstated stability, and the human reviewer corrected it. An "unchanged" claim is a behavioral-invariant assertion, not a summary: walk every path the diff modifies (not only the acceptance criteria) and state the exceptions instead of a blanket guarantee. A wrong invariant misleads reviewers and QA more than no claim — they stop looking exactly where the change is.
Evidence: shoptet/cms4#50179 (task MIN-1121, review 2026-12-17) — reviewer comment https://github.com/shoptet/cms4/pull/50179#issuecomment-7806794038 ("PR description: Primary-market prefix can change too; description says unchanged.").
