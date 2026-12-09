---
status: active
dimension: testing
date: 2026-12-08
---

# An assertion used as an ordering marker fails red when the redesign removes the marked effect — re-pin the ordering, never delete the assertion

Why: a test that proves "X runs before Y" often does so through X's most visible side effect (a rename, a status flip). When a deliberate redesign removes that side effect for the case under test, the test fails even though the ordering property still holds, and the diff shows the test file untouched. The review must separate the assertion's two meanings (marker vs requirement): ask what the content cleanup / later step actually consumes. If nothing consumes the marked effect, the fix is a new marker that survives the redesign (a desynchronized fixture the pre-step visibly repairs, or a new unconditional write) — deleting the assertion unpins the ordering forever.
Evidence: shoptet/cms4#44496 (MIN-1071, 2026-12-08) — ManageMultipleLanguagesRemovalTest.php:209 used the basic-info rename as proof the pre-cleanup sync ran; commit 1694e81495 removed the rename for existing markets; DeleteLanguageTableManager consumes nothing from the market's basic info.
