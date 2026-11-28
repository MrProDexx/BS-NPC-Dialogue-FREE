# Test report – v1.0.0 development package

## Executed checks

- Lua 5.4 syntax validation: 48 Lua files, no syntax errors.
- Lua 5.4 test suite (`tests/run.lua` with mocked FiveM APIs): **1057 passed, 0 failed**. Includes 500 canonical topic checks, phrase and answer counts, selected alternate phrasing and typo cases, ambiguous/unknown queries, UTF-8 limits, multi-question parsing, context and GPS, central configuration, routing bucket and distance, ACE, exact secret passwords, unauthorized GPS, action replay, event input validation and configuration checks. Counts are individual assertions, not 1057 different live gameplay scenarios.
- JavaScript syntax: `node --check html/app.js` passed.
- Chromium DOM smoke test: initial hidden/transparent layout, send/reply, GPS callback payload, rendering HTML/script-like text safely, Escape close, late session reply rejection, debug form, and five viewport sizes (1920×1080, 1280×720, 1024×576, 640×480, 390×844) passed. The browser test injected local HTML/CSS/JS with mocked NUI callbacks; it did not test FiveM's CEF origin/CSP or native bridge. Navigation was blocked by the test environment, so local content was loaded into a blank page for the DOM test.

## Not executed

No live FXServer or GTA/FiveM client was available. The framework/target integrations, model coordinates, real GPS, focus, camera, animation, headshot, network events and native compatibility must be verified in-game. No resmon values were measured; the specified 0.00–0.01 ms is an optimization goal only. No Tebex publication or release certification was performed. See `docs/RELEASE_CHECKLIST.md`.

## v1.0.1 NUI transparency hotfix

- `node --check html/app.js` and `texluac -p client/main.lua` passed.
- Chromium screenshot alpha-channel checks: all pixels fully transparent at startup, after Escape, and after closing the debug panel, with both dark and light browser preferences. When open, the panel renders while the far corner remains transparent. Passed.
- HTML-only startup with external CSS and JavaScript unavailable: root hidden and screenshot alpha fully transparent. Passed.
- Browser navigation to the FiveM-like origin was blocked by the test environment. The browser test used injected local HTML/CSS/JS and mocked callbacks; the full CEF/NUI bridge was not tested. No actual FiveM client or FXServer was available. The root dark color-scheme was a likely source, not a confirmed live diagnosis.
- The 1.0.0 test results above are historical; no dialogue-engine files were changed by this patch.

## v1.0.2 NPC presentation hotfix

- `texlua tests/run.lua`: 1057 assertions passed, 0 failed.
- `texlua tests/client_presentation.lua`: passed. Mocked NPC appearance application, player exclusion, 10 reply reactions without task clearing/scenario restart, scenario protection, native headshot fallback and release.
- All Lua files parsed with `texluac -p`; `node --check html/app.js` passed.
- Chromium DOM smoke test: transparent startup and Escape close, removed dialogue header branding and X, send path. Passed (local HTML/CSS/JS injected with mocked NUI bridge).
- No live FiveM test was possible. Actual freemode appearance, outfit index compatibility, spawn height on MLOs, headshot rendering, animation and prop cleanup need in-game verification. Existing dropped objects from the old version are deliberately not mass-deleted.

## v1.0.3 source cleanup and documentation

- All Lua files parsed successfully with `texluac -p`; `node --check html/app.js` passed.
- `texlua tests/run.lua`: 1057 assertions passed, 0 failed.
- `texlua tests/client_presentation.lua`: passed.
- Compared source against the v1.0.2 archive after removing comments and normalizing the manifest version. No operational source differences were found. No new gameplay or browser test was performed for this documentation-only release.
- Live FiveM checks and the distribution licence decision remain pending.
