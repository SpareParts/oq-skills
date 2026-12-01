---
status: active
dimension: general
date: 2026-11-30
---

# The ThemeEditor's preview language survives publish reloads via the BE session, not the URL — reloadEditor drops ?language= by design

Why: `reloadEditor` (`frontend/apps/admin-web/src/ThemeEditor/store/reloadActions.ts`) builds
`new URL(window.location.pathname, origin)` and only re-appends `salesChannel` (and `language`
when `changeLanguage: true`), so a plain save/publish reload strips `?language=`; the BE
`LanguageRequest` re-resolves the previously selected language from its cookie/RegistryHelper
session entry and serves it as `meta.dataLanguage`, which the FE writes back into the store.
Reviewers seeing the URL param disappear should not report a language reset: the session is
the source of truth. (The `?salesChannel=` param, in contrast, IS re-appended from the store,
and without Multishop the BE ignores it entirely.)
Evidence: shoptet/cms4#47790 review (MIN-1021, 2026-11-30) — reloadActions.ts:33-45,
store/index.ts getInitialStateFromUrlParams (no salesChannel/language),
cms/packages/Localization/Model/LanguageRequest.php resolveGetRequest/setDataLanguageCookie.
