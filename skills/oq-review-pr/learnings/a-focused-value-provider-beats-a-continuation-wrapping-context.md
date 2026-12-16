---
status: active
dimension: architecture
date: 2026-12-15
---

# A small provider that returns a value beats a context class that wraps the caller's continuation

Why: the first implementation of cms4#50179 introduced `OrderMarketContext`, a two-dependency class whose method took the caller's continuation as a callable (with a `@template`/`@param callable` generics docblock) and internally wrapped `SalesChannelProvider::runInContext` plus the market canonical-URL query. It was clean by every rule the independent pre-PR review checked — two dependencies, one method, DI-registered, sibling-shaped, not an orchestrator — and was approved, yet the human reviewer returned: "This is unnecessarily complicated. Do it more straightforward. Maybe a simple 'market url provider' or something similar? No need to wrap the class etc I think". The accepted shape was a flat `MarketUrlProvider::getMarketUrl(?int $salesChannelId): ?string` with the decorator calling `runInContext` itself. When the new capability is "get a value in a context", prefer returning the value and leaving control flow with the caller; flag wrapper/context classes that move the caller's body into a callback even when they are tidy and rule-compliant — cleanliness does not make the indirection wanted.
Evidence: shoptet/cms4#50179 review round (MIN-1121, 2026-12-15) — comment https://github.com/shoptet/cms4/pull/50179#discussion_r4932883210; the removed cms/packages/Email/OrderMarketContext.php and its flat replacement MarketUrlProvider (commit 1e1f83a7ca).
