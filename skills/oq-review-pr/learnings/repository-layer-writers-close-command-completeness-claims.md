---
status: active
dimension: domain-integrity
date: 2026-12-18
---

# A command's dispatcher list proves it is the only writer only after the write repository's other callers and their validators are checked

Why: SetSalesChannelLanguagesCommand's three dispatchers looked incomplete until SalesChannelLanguageWriteRepository's other callers (UpdateLanguageCommandHandler, RemoveLanguageCommandHandler, ProcessLanguageRemovalCommandHandler) were checked: UpdateLanguageCommandValidator rejects unassigning a language that is primary for any channel, RemoveLanguageCommandValidator rejects removing a language that is primary for any channel, so no other path can change a market's primary language — the completeness claim holds without those paths dispatching anything.
Evidence: shoptet/cms4#48199; cms/packages/Contracts/SalesChannel/Language/Command/SetSalesChannelLanguagesCommand.php; cms/packages/SalesChannel/Localization/Language/Infrastructure/Persistence/SalesChannelLanguageWriteRepository.php and its CommandHandler/ and Validator/ callers (UpdateLanguage, RemoveLanguage, ProcessLanguageRemoval; UpdateLanguageCommandValidator.php:99-125, RemoveLanguageCommandValidator.php:21-33).
