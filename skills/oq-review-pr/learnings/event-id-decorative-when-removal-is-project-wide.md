---
status: active
dimension: domain-integrity
date: 2026-12-18
---

# An invalidation event's single-entity id is decorative when the subscriber's removal is project-wide

Why: RemoveStaticFilesOnMarketChangeSubscriber::onSalesChannelLanguagesUpdated passes the primary market's id, yet MarketStaticFileStorage::removeFromAllDirectories deletes the root copy plus every market copy (glob '[0-9]*/<file>'), so a partial-id dispatch cannot leave stale files; judge staleness by the removal's actual scope, not by whether the event id covers every affected entity — a reviewer chasing the event id's coverage wastes effort on a staleness vector the removal scope already closes.
Evidence: shoptet/cms4#48199; cms/packages/Seo/Subscriber/RemoveStaticFilesOnMarketChangeSubscriber.php; cms/packages/Seo/StaticFile/MarketStaticFileStorage.php.
