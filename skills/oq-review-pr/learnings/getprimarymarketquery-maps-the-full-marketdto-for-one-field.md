---
status: active
dimension: general
date: 2026-12-08
---

# GetPrimaryMarketQuery maps the complete MarketDTO (market + sales channel + ALL project countries + domain generation) — one-field consumers pay for the whole map per call

Why: GetPrimaryMarketQueryHandler delegates to MarketDTOMapper::map, which loads the market, its sales channel, every project country of the market (GetProjectCountriesQuery) and generates the internal domain — regardless of which single field the caller reads. Existing one-field consumers (SalesChannelSettingsTrait:32 ->salesChannelDto->id, DomainSettingsNoticeTrait:22 ->id, CreateMarketWizardController:100 ->defaultLanguage->indexName) each cost ~3 queries. Judge the cost as admin-only/low-frequency and consistent with house style before flagging; a lean read query is the fix only if the call site is hot.
Evidence: shoptet/cms4#49524 review (MIN-1069, 2026-12-08); cms/packages/Multishop/Application/Market/QueryHandler/GetPrimaryMarketQueryHandler.php:25-31, cms/packages/Multishop/Application/Market/Mapper/MarketDTOMapper.php:23-57.
