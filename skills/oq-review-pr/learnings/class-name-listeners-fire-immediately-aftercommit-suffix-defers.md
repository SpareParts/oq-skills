---
status: active
dimension: general
date: 2026-12-01
---

# cms4's event dispatcher fires class-name listeners immediately — only ':afterCommit'-suffixed listeners defer

Why: `AfterCommitEventDispatcher::dispatch()` always dispatches the plain event first and re-dispatches
`EventClass:afterCommit` via the tracker only if listeners subscribe to the suffixed name
(cms/packages/Event/AfterCommitEventDispatcher.php). A subscriber registered through
`getSubscribedEvents()` with a class-name key therefore runs at dispatch time, inside any caller
transaction — which is why `RefreshPrimaryMarketUrlOnRoutingChangeSubscriber` checks
`getTransactionNestingLevel()` itself. When reviewing events dispatched near transactions, check who
subscribes plain vs suffixed, and whether the dispatch site is post-commit (command handlers publish
after `runInTransactions`, orchestrators dispatch outside their transaction).
Evidence: shoptet/cms4#48824 review (MIN-1028); config/ext/dispatcher.neon; cms/packages/Event/ (AfterCommitEventDispatcher.php, EventDispatcherExtension.php).
