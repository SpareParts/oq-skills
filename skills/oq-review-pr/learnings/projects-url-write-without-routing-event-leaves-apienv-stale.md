---
status: active
dimension: domain-integrity
date: 2026-12-01
---

# Repairing projects.url outside a routing event leaves the addon API's per-token environments stale

Why: the addon API caches a whole environment (url, name included — api/framework/Token/EnvironmentDTO.php)
per access token under `apienv:<token>` (AttributesLoader.php), and only the routing-change path clears it
(RefreshProjectOnDomainRoutingChangeSubscriber → ApiPartner::clearEshopRedisTokens). A write to projects.url
that skips the routing event (repair paths, direct ProjectSaver use) leaves those token environments stale
until TTL or the next routing change — the partner-facing `contactInformation.url` is a fresh DB read and
is unaffected, but `Attributes::getUrl()`-derived design URLs go stale. When a PR changes projects.url
without publishing ProjectDomainRoutingChangedEvent, check clearEshopRedisTokens coverage explicitly.
Evidence: shoptet/cms4#48824 review (MIN-1028); cms/packages/Project/DomainChange/RefreshProjectOnDomainRoutingChangeSubscriber.php:46-47.
