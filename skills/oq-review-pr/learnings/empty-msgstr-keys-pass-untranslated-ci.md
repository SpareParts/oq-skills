---
status: active
dimension: general
date: 2026-09-29
---

# Registered-but-empty msgstr keys pass the untranslated-check CI — the gate verifies registration, not msgstr content, so raw-key rendering is invisible to automated gates

Why: a page can render raw msgids while every CI workflow is green: the Check Untranslated Translations workflow only checks that msgids are registered/extractable, not that the gitignored Weblate-built catalogs carry non-empty msgstr. A PR that swaps to already-translated keys is the only in-code fix; keys left on untranslated msgids keep rendering raw after merge until Weblate is filled, and no gate will catch it. Treat that CI's green as "registered", never as "translated"; verify the swap targets are msgids already rendered translated in shipped UI. Because the catalogs are gitignored, a Pre Install claim that new keys "exist in the branch .po files" is unverifiable from the PR — phrase it as a release-time Weblate publication step instead.
Evidence: PR shoptet/cms4#45485 — run 36586855602 (Check Untranslated Translations) green on head 37f71cc74c while the PR itself documents 3 still-untranslated `_…_DETAIL_*` keys; fix validated by byte-exact reuse of `ADD-MODAL_*`/`NAME-SERVERS_*` keys from AddRedirectionModal.tsx / StateCell.tsx.
Evidence: shoptet/cms4#47790 (MIN-1021, 2026-11-30) — `.gitignore:12 *.po`; three new `_SETTINGS_BASIC_SHOP-SETTINGS_MOVED_{TITLE,DESC,LINK}` keys exist only in the release-time Weblate build, and raw-key rendering is documented in `frontend/apps/admin-web/src/Sofa/AGENTS.md:13`.
