---
status: active
dimension: general
date: 2026-12-01
---

# ProjectSaverHelper::save() never syncs Mailchimp for URL/name-only saves — the update is gated on mode/fakt_email

Why: `updateMailchimp()` returns unless `$this->updateMailchimp` was set, which happens only when
`mode` or `fakt_email` changed (ProjectSaverHelper.php ~315-323); PR bodies justifying an equal-skip
by "save() calls Mailchimp" overstate the cost — the real costs of a redundant URL save are the
`projects` write, a `project_history` row and the env/token cache clears. Check the gate before
repeating the Mailchimp justification.
Evidence: shoptet/cms4#48824 review (MIN-1028); cms/packages/Crm/Helper/ProjectSaverHelper.php; cms/packages/Crm/Helper/ProjectSaverUrlUpdater.php.
