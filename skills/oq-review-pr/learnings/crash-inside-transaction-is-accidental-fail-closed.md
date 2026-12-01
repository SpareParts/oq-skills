---
status: active
dimension: security
date: 2026-11-30
---

# Fixing a crash inside a transaction-wrapped handler re-opens the operation — audit the permission posture of the window the crash was accidentally protecting

Why: when a handler runs its writes inside `TransactionGuardOrchestrator::runInTransactions()` (or any transaction boundary), a throw anywhere in the callback rolls everything back — so the crash is also a security control, however unintended. In #48782, master's `actionLog()` singleton throw meant a permission-less logged-in admin could not actually create a market with a new language (500 + rollback); the null-tolerance fix turned that into a 201 in the same pre-migration window where the endpoint only enforced "logged in". Reviews that fix a 500 on a write path must therefore ask "what did this crash use to prevent, and who can do it now?" — not just "does the happy path work".
Evidence: shoptet/cms4#48782 — `cms/packages/Multishop/Application/Market/MarketCreate/CommandHandler/CreateMarketWizardCommandHandler.php:112-149`, `cms/packages/Multishop/Infrastructure/Persistence/TransactionGuardOrchestrator.php`.
