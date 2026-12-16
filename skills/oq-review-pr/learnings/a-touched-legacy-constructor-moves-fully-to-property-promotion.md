---
status: active
dimension: code-quality
date: 2026-12-15
---

# A cms4 diff that touches a legacy constructor promotes the whole constructor — even the pre-existing properties

Why: the coding standard requires constructor property promotion "when possible" (the ruleset includes `SlevomatCodingStandard` wholesale and its `RequireConstructorPropertyPromotion` sniff is not excluded), but the sniff skips any property whose native type hint does not equal the parameter's — and legacy classes declare `/** @var X */ private $x;` (untyped, `@var` docblock) next to typed constructor parameters, so their whole constructor is invisible to the sniff and CodeSniffer stays green on un-promoted code. The team still wants a touched class modernized: on cms4#50179 the reviewer first asked "Just use constructor property promotion, right?" about newly added dependencies, and when only those were promoted escalated to "switch the class to fully property promotion - even the pre-existing properties. It's just an old class that can be moved to 'modern' PHP syntax"; the full promotion was a two-file, +5/−25 change. Catch it by shape, not by tooling: constructor dependencies added without promotion are a should-fix finding, a diff that already touches a legacy constructor should recommend promoting all of it, "CodeSniffer passed" is not evidence, and mirroring the file's legacy `@var`-property style for new dependencies is the exact shape that hides the problem.
Evidence: shoptet/cms4#50179 review round (MIN-1121, 2026-12-15) — cms/packages/Mail/Helper/ProductRatingRequest.php, where a typed parameter plus an untyped `/** @var OrderMarketContext */ private $orderMarketContext;` property passed CodeSniffer un-promoted — comments https://github.com/shoptet/cms4/pull/50179#discussion_r4932805104 and https://github.com/shoptet/cms4/pull/50179#discussion_r4933850972.
