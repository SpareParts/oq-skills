---
status: active
dimension: naming
date: 2026-12-08
---

# A Prometheus label value is permanent exported vocabulary — check it against the domain's existing terms before it reaches Grafana

Why: label values outlive refactors and end up in dashboards, so a term that collides with an established domain concept keeps diverging silently. In cms4 Multishop, `active_markets` (metric: has ≥1 order, no status filter) collides with `market.status = 'active'` used by findActiveMarkets()/getActiveMarkets()/Status::ACTIVE — a pending market with orders counts, an active market without orders does not. When the ticket itself coins the term, surface the collision before merge and offer the descriptive alternative (`markets_with_orders`); after the dashboard lands, renaming is a cross-team migration.
Evidence: shoptet/cms4#49506 (MIN-1068 review, 2026-12-08) — ActiveMarketsCountMetric::getLabel() vs ProjectDomainSyncGateway.php:38, MultishopMarketRepository.php:19.
