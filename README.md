# BS NPC Dialogue – FREE

BlackSector Development · version 1.0.3 · editable FiveM resource.

An offline, rule-based Hungarian/English NPC conversation system. It selects answers from local configurable topics and does not invent answers to unknown questions. No audio, database, separate Node server, CDN, mandatory telemetry or licence validation.


**[English guide](README.md) · [Magyar útmutató](README_HU.md) · [Test report](TEST_REPORT.md) · [Changelog](CHANGELOG.md)**

## Table of contents

- [Installation](#installation)
- [Configuration and development](#configuration-and-development)
- [Tests and release status](#tests-and-release-status)
- [1.0.2 appearance and animation update](#102-appearance-and-animation-update)
- [Complete general configuration reference](#complete-general-configuration-reference)
- [Developer file map](#developer-file-map)
- [First setup and verification](#first-setup-and-verification)
- [Detailed NPC fields (`config/npcs.lua`)](#detailed-npc-fields-confignpcslua)
- [Character appearance and portraits (`config/appearance.lua`)](#character-appearance-and-portraits-configappearancelua)
- [Theme, camera, animation, notification and log reference](#theme-camera-animation-notification-and-log-reference)
- [Complete location and question example](#complete-location-and-question-example)
- [Integration contracts and safe examples](#integration-contracts-and-safe-examples)
- [Troubleshooting](#troubleshooting)

- [Topic categories](#topic-categories)

## Installation

1. Extract the `blacksector_npcdialogue` folder into your FiveM resources directory. Keep the resource name.
2. Enable OneSync. It is required for server-authoritative positions and routing buckets.
3. Start your framework (if any), your target and its own dependencies before this resource. Supported adapters: ESX Legacy, QBCore, standalone, ox_target and qb-target. Automatic precedence: ESX before QB, ox_target before qb-target.
4. Edit `config/config.lua`. Set `framework='esx'`, `'qb'`, `'standalone'` or `'auto'`; set `target='ox_target'`, `'qb-target'` or `'auto'`. English is the default. Set `language='hu'` for Hungarian. `responseLanguage` and `acceptedLanguages` can be set independently.
5. Verify the example NPCs, ped models, map coordinates and locations in `config/npcs.lua` and `config/locations.lua` against your actual map/MLOs. Unverified service examples are disabled by default; the city guide is enabled.
6. Populate the server-specific data in `config/serverinfo.lua`. Unconfigured prices and rules are deliberately unavailable. Some topics have non-server-specific guidance instead of guessing.
7. Start the resource and use your target to select Talk on an NPC. There is no standard open command or E prompt.

```cfg
# Example ESX + ox_target setup; use dependencies required by your installed target.
ensure es_extended
ensure ox_lib
ensure ox_target
ensure blacksector_npcdialogue
```

```cfg
# Example QBCore + qb-target setup
ensure qb-core
ensure qb-target
ensure blacksector_npcdialogue
```

## Configuration and development

- `config/appearance.lua`: six editable character presets, face, hair, clothing and props.
- `config/npcs.lua`: NPC ID, vector4 position, model, category whitelist, topic whitelist/exclusions, conditions, language, persona, portrait, scenario, optional blip, hours and camera. `categories={'*'}` enables all permitted categories. Local non-networked peds avoid multiplayer animation conflicts; proximity checks use the configured position.
- `config/locations.lua`: vector4 location ID/category, localized name/description, GPS access, distance and optional local image. Coordinates are examples. Distance is straight-line, not driving distance.
- `config/serverinfo.lua`: centralized facts, prices, links and optional safe general guidance. Use localized `{hu='...',en='...'}` values, strings or numbers. The list of supported data keys is included.
- `questions/hu.lua` and `questions/en.lua`: 250 distinct topic IDs per language with 5–10 phrases, keywords and at least three answer variants per topic. `kind` is `text`, `data`, `provider`, `loc` or `special`; `value` identifies the relevant data/provider/location or built-in behavior. Optional fields: `required` (AND groups, OR within a group), `excluded`, `priority`, `related`, `costTopic`, `conditions`, `actions`, `image`, `description`, `secret`, `password`, `enabled`.
- `dictionary/`: synonyms, inflections, slang and normalization. New languages require locale, dictionary, question files and manifest entries; additional alphabets need normalization support. English and Hungarian are implemented and tested with the included fixtures.
- `config/actions.lua`: allowlisted server-only callbacks; user text never executes arbitrary code or events.
- `config/conditions.lua`: custom server-side condition functions. Built-in conditions: `job` (string or list), `grade`, `duty`, `ace`, `item`, `hours`, `custom`. All conditions must pass.
- `config/integrations.lua`: optional authoritative duty, item, player, GTA time, restart, and data providers. An unknown duty state never counts as active duty. Real hours use OS server timezone; GTA hours need an authoritative adapter.
- `config/theme.lua`, `config/notify.lua`, `config/animations.lua`, `config/camera.lua`, `config/logging.lua`: separate theme, notifications, animation, optional camera and opt-in logging settings.

### Examples

```lua
-- NPC (append to BS.NPCs)
{id='custom_guide',name={hu='Informátor',en='Guide'},model='mp_m_freemode_01',
 appearance=BS.AppearancePresets.city,
 zOffset=-1.0,
 coords=vector4(-268.62,-956.12,31.22,205.0),categories={'general','jobs','chat'},
 personality='friendly',language='en',suggestions={'best_paying_job'},
 frozen=true,invincible=true,blockEvents=true}
```

```lua
-- Location (append to BS.Locations)
{id='custom_store',category='food',name={hu='Üzlet',en='Store'},
 coords=vector4(25.7,-1347.3,29.5,0.0),gps=true,enabled=true}
```

```lua
-- Topic (append to BS.Questions.en; translate with same ID for Hungarian)
{id='custom_store_topic',category='shops',question='Where is the custom store?',
 phrases={'Where is the custom store?','How do I find the custom store?',
 'Custom store location','Where can I find the custom store?','Show the custom store!'},
 keywords={'custom','store','location'}, required={{'custom'},{'store'}},
 answers={'Find it here: {location}.','Look for {location}.','Try {location}.'},
 kind='loc',value='custom_store',related={'food_price'},enabled=true}
```

```lua
-- Actual values must be supplied by your server owner
BS.ServerInfo.server_name='My RP server'
BS.ServerInfo.best_job={hu='Kamionos',en='Truck driver'}
-- Custom notification adapter: set mode='custom' and implement Custom(message,kind).
-- Custom server data provider: BS.Integrations.providers.weather=function(source,lang) return nil end
```

### Exports

Server exports (`exports['blacksector_npcdialogue']:ExportName(...)`) return a boolean:

| Export | Arguments |
|---|---|
| OpenDialogue | source, npcId |
| CloseDialogue | source |
| IsDialogueOpen | source |
| RegisterNPC | npcTable |
| RemoveNPC | npcId (owned dynamic NPC only) |
| RegisterQuestion | language, topicTable |
| RegisterLocation | locationTable |
| RegisterAction | id, table with run callback and optional conditions |
| RegisterCondition | id, function(source,player,context) |
| RegisterDataProvider | id, function(source,language) |

Client exports: `OpenDialogue(npcId)`, `CloseDialogue()`, `IsDialogueOpen()`. Open is a request, not guaranteed success. All openings still use server-side distance, bucket and permission checks. Register after BS has started. Runtime registrations are not persistent and are removed when their owning resource stops. Server-side adapters must use trusted data and should not yield or introduce side effects during condition/data lookup.

### Security and operation

A server session is bound to the player, NPC, distance and bucket. Action IDs are session-scoped, allowlisted and single-use; old cards may expire when the configured action history is full. Multi-question requests avoid automatic GPS when ambiguous. Secret topics require an exact case-sensitive password, are excluded from public matching/suggestions and should be configured in both languages with `secret=true`. Secret locations must also be marked `secret=true`. Never place private information in shared or NUI files. Once coordinates are sent to an authorized client, the client can read them; enforce actual location access separately.

Use `BS.Config.debug=true` and `add_ace group.admin blacksector.npcdialogue.debug allow` to enable `/bsnpcdebug`. It displays diagnostics and simulates actions; data provider/condition functions must be read-only for safe simulation. Logging is disabled by default. Raw free text logging is separately disabled, and is suppressed entirely when secret topics exist. Optional webhook logging sends data to Discord only after explicit configuration; redaction is not a guarantee of anonymity.

All NUI assets are local; add your own appropriately licensed PNG/WebP/JPG/SVG to `html/assets/images/`. Portrait `headshot` optionally uses the GTA native portrait. Camera is disabled by default. No audio system is implemented.

## Tests and release status

Run `lua5.4 tests/run.lua` from the resource root using a standalone Lua installation. The tests mock FiveM server APIs. Run `node --check html/app.js` for JS syntax. See `TEST_REPORT.md` and `docs/RELEASE_CHECKLIST.md` for verified checks and live-server requirements. This package has not been validated on an actual FiveM server and is not certified production-ready. Review the distribution licence before publishing.

Integration references (official interfaces):
- https://docs.fivem.net/docs/scripting-reference/onesync/
- https://docs.fivem.net/docs/scripting-manual/nui-development/full-screen-nui/
- https://overextended.dev/docs/ox_target/Functions/Client.html
- https://github.com/qbcore-fivem/qb-target

Detailed Hungarian configuration and examples: `README_HU.md`.

## 1.0.2 appearance and animation update

Six editable player-style freemode presets are provided in `config/appearance.lua` and selected by `config/npcs.lua`. These use built-in multiplayer models rather than bundled streamed addon peds. Custom clothing packs may change drawable indices; verify outfits in-game. `zOffset=-1.0` is an adjustable spawn offset; use `0.0` if the coordinate is already at foot level. Scenario tasks are disabled by default (`allowScenario=false`); opted-in scenarios are not interrupted by dialogue gestures. Previously dropped objects are not deleted indiscriminately. The dialogue header shows the native ped portrait (with icon fallback), name and status; Escape closes it. Back up your previous config and merge your own positions and settings into the new configuration instead of replacing the new NPC/animation files.


## Complete general configuration reference

These fields belong to the `BS.Config` table in `config/config.lua`. Keep the units; `true` enables, `false` disables, and `nil` leaves a value unspecified. Restart after editing.

| Setting | Default | Meaning |
|---|---|---|
| `framework` | `auto` | Framework: auto, esx, qb, standalone. |
| `target` | `auto` | Target: auto, ox_target, qb-target. |
| `language` | `en` | UI, target and notification language. |
| `responseLanguage` | `nil` | Response language; nil uses NPC/global UI language. |
| `acceptedLanguages` | `{'hu','en'}` | Languages searched by the matcher. |
| `interactionDistance` | `2.0` | Opening distance in metres. |
| `closeDistance` | `5.0` | Session closes beyond this distance in metres. |
| `streamDistance` | `80.0` | NPC spawn radius in metres. |
| `streamHysteresis` | `12.0` | Extra radius before despawn; avoids repeated streaming. |
| `maxChars` | `250` | Maximum UTF-8 characters per question. |
| `maxBytes` | `1000` | Maximum input bytes, at most 4000. |
| `cooldownMs` | `1500` | Minimum delay between question submissions, ms. |
| `actionCooldownMs` | `400` | Minimum delay between action submissions, ms. |
| `sessionSeconds` | `300` | Session expiry in seconds, refreshed by valid requests. |
| `maxTopics` | `5` | Number of recent topics retained in memory. |
| `maxMessages` | `50` | Maximum displayed chat messages. |
| `maxQuestions` | `3` | Maximum question segments, 1–3. |
| `maxCandidates` | `80` | Candidate search limit, maximum 250. |
| `maxTokens` | `50` | Token limit, maximum 100. |
| `thresholds.high` | `85` | Reserved high-score setting (validated; current matcher uses answer/clarify/margin). |
| `thresholds.answer` | `65` | Minimum score for a regular answer. |
| `thresholds.clarify` | `45` | Minimum score for clarification. |
| `thresholds.margin` | `10` | Required difference between top candidates. |
| `typo` | `true` | Enable bounded typo matching. |
| `randomAnswers` | `true` | Choose response variants randomly. |
| `memory` | `true` | Enable conversation topic memory. |
| `dynamic` | `true` | Enable dynamic data providers. |
| `animations` | `true` | Enable NPC reactions globally. |
| `camera` | `false` | Default per-NPC camera setting. |
| `hours` | `false` | Enable NPC opening hours. |
| `suggestions` | `true` | Display suggested questions. |
| `autoGPS` | `false` | Automatically mark a single eligible location. |
| `distance` | `true` | Show straight-line distance on location cards. |
| `debug` | `false` | Enable ACE-protected diagnostic command. |
| `debugAce` | `blacksector.npcdialogue.debug` | ACE permission for diagnostics. |
| `maxLocations` | `5` | Maximum cards for a location list. |
| `typingMin` | `500` | Minimum simulated typing delay, ms. |
| `typingMax` | `1500` | Maximum simulated typing delay, ms. |
| `maxNPCs` | `250` | NPC configuration/registration limit. |
| `maxTopicsTotal` | `2000` | Topic limit per language. |
| `maxLocationsTotal` | `2000` | Total registered location limit. |
| `maxActions` | `32` | Number of recent issued action IDs retained. |
| `maxSecretAttempts` | `5` | Failed secret-attempt budget per window. |
| `secretWindow` | `60` | Secret-attempt window in seconds. |
| `closeOnInsults` | `false` | Enable insult-triggered session closure. |
| `insultLimit` | `3` | Insult count before closure if enabled. |
| `insults` | `hu/en lists` | Language-specific words checked by insult filter. |

## Developer file map

Normal setup does not require edits to client or server implementation files. Use this map when developing an integration. Edit config, questions, dictionary and locales first.

| File | Responsibility |
|---|---|
| `fxmanifest.lua` | Resource metadata, OneSync, load order and client asset allowlist. |
| `client/main.lua` | Startup, closed NUI state and stop cleanup. |
| `client/framework.lua` | Framework selection and notification dispatch. |
| `client/target.lua` | Registers/removes ox_target or qb-target interactions. |
| `client/npcs.lua` | Local ped spawn, streaming, blips, despawn. |
| `client/appearance.lua` | Applies freemode face, hair, components and props. |
| `client/dialogue.lua` | Session bridge, NUI callbacks, close and timeout handling. |
| `client/gps.lua` | Creates/clears waypoint and notification. |
| `client/camera.lua` | Optional camera and collision check. |
| `client/animations.lua` | Prop-free reaction tasks and cleanup. |
| `client/portraits.lua` | Native headshot generation and release. |
| `client/debug.lua` | Admin NUI client bridge. |
| `client/exports.lua` | Client integration entry points. |
| `server/main.lua` | Session orchestration, answers, allowed action execution and events. |
| `server/framework.lua` | Authoritative character, job, duty, item adapters. |
| `server/normalizer.lua` | UTF-8 normalization, synonyms, typo distance and splitting. |
| `server/matcher.lua` | Index, candidate scoring and matching decisions. |
| `server/memory.lua` | Recent topic history and response variant selection. |
| `server/conditions.lua` | Job, grade, duty, ACE, item, custom conditions and hours. |
| `server/dynamic.lua` | Server data formatting, dynamic provider keys and faction job mapping. |
| `server/locations.lua` | Permission-filtered nearest locations and distance sorting. |
| `server/security.lua` | Distance, bucket, session, rate limits and secret attempt limits. |
| `server/validator.lua` | Configuration validation and duplicate IDs. |
| `server/logger.lua` | Opt-in unknown-question log and retention. |
| `server/debug.lua` | ACE-protected question diagnostics. |
| `server/exports.lua` | Registration exports and owner cleanup. |
| `html/index.html` | Markup for dialogue and admin panel. |
| `html/style.css` | Layout, typography, colours and transparent closed state. |
| `html/app.js` | UI rendering, callbacks and session filtering. |
| `locales/hu.lua, locales/en.lua` | Target, UI, error and notification text. |
| `questions/hu.lua, questions/en.lua` | Topic definitions, answers, unknown-response lists. |
| `dictionary/hu.lua, dictionary/en.lua` | Synonyms, stop words, negation, question starts and conjunctions. |

## First setup and verification

1. Back up your existing resource and configuration. Do not start two copies. Version 1.0.3 preserves the operational configuration of 1.0.2; compare and merge your custom values into the documented files.
2. Verify OneSync and the framework/target startup order. Run `refresh` and `ensure blacksector_npcdialogue` in the server console.
3. For an English ESX server use `framework='esx', target='ox_target', language='en', responseLanguage='en'`. Keep `acceptedLanguages={'hu','en'}` for bilingual input or select only `{'en'}`. For QBCore use `framework='qb'`; for no framework use `framework='standalone'`.
4. Visit the city guide, select Talk using your target, ask where the nearest food store is, click the GPS button and close with Escape. Check the character outfit and height in your map.
5. Set actual prices, rules, service locations and job data. Enable only verified locations. Restart after editing.
6. Test new questions as an ordinary player as well as in the diagnostic panel.

### Default NPCs

| ID | Position (X, Y, Z, heading) | Preset | State |
|---|---|---|---|
| `city_guide` | -268.62, -956.12, 31.22, 205.0 | city | enabled |
| `police_guide` | 441.18, -981.91, 30.69, 90.0 | police | enabled |
| `hospital_guide` | 307.28, -595.36, 43.28, 70.0 | hospital | enabled |
| `mechanic_guide` | -337.13, -136.85, 39.01, 70.0 | mechanic | enabled |
| `shop_guide` | 24.47, -1345.60, 29.50, 270.0 | shop | enabled |
| `street_guide` | 114.10, -1961.20, 21.33, 50.0 | street | disabled |

Use your own admin teleport command if available, for example `/tp -268.62 -956.12 31.22` if it accepts XYZ. This command is not supplied by this resource. The city guide has a red map blip. Verify the example locations against your own map and interiors.

## Detailed NPC fields (`config/npcs.lua`)

| Field | Meaning |
|---|---|
| `id`, `name` | Stable unique ID, at most 64 letters, digits, underscores or hyphens; localized display name or string. |
| `model`, `appearance` | Model name and appearance preset/table. Freemode facial controls apply to freemode models. |
| `coords`, `zOffset` | `vector4(x,y,z,heading)` and spawn offset in metres, within -2 to 2. Default -1.0. Server checks the original configured point. |
| `categories`, `topics`, `excludeTopics` | Allowed categories/topics and denied topic IDs. Missing allowlist permits all; empty allowlist permits none. `{'*'}` permits all subject to other conditions. |
| `locations`, `locationCategories`, `actions` | Allowed location IDs, location categories and action IDs. |
| `suggestions` | Suggested topic IDs; at most six shown, never secret topics. |
| `personality`, `greetings`, `goodbyes`, `unknown` | `friendly`, `formal`, `casual` greeting style; localized response lists override defaults. |
| `language`, `responseLanguage`, `acceptedLanguages` | Per-NPC interface, response and accepted input language settings. |
| `interactionDistance`, `closeDistance`, `streamDistance` | Positive distances in metres, at most 500 each. Keep opening radius below closing radius. |
| `enabled`, `bucket`, `conditions` | Set false to disable; routing bucket defaults to 0; server-authoritative access conditions. |
| `hours` | `from`, `to`, `mode`, `hide`; global `hours=true` required for NPC opening hours. |
| `frozen`, `invincible`, `blockEvents` | Freeze, invulnerability and ambient event blocking, default true. |
| `animations`, `scenario`, `camera` | Reaction gestures, optional scenario and camera; global settings also apply. |
| `portrait`, `theme`, `blip` | Native headshot or local filename, theme overrides, optional blip with sprite/color/scale. |

Example: `categories={'police','chat'}, conditions={job='police',grade=2,duty=true}` restricts access to an on-duty police character with at least grade 2. Conditions are ANDed; a job list is ORed. `conditions={item={name='id_card',count=1}}`, `conditions={ace='my.permission'}`, `conditions={custom='my_check'}` are also supported. Custom checks must return exactly `true` to grant access.

Opening hours: set `hours=true` in the general config and `hours={from='22:00',to='05:00',mode='real',hide=false}` on the NPC. Midnight crossings are supported; identical start/end means all day. `hide=true` removes the NPC from the catalogue while closed. GTA time needs a trusted `gameTime()` adapter; otherwise the NPC is unavailable. Real hours follow server OS time.

## Character appearance and portraits (`config/appearance.lua`)

Choose one of the six presets or define your own. The built-in multiplayer models are `mp_m_freemode_01` and `mp_f_freemode_01`. No separate streamed addon model is bundled. You can use an installed addon model by starting its resource first and specifying its model name.

```lua
BS.AppearancePresets.custom = {
 head={0,21,0,21,0.65,0.55},
 hair={drawable=4,texture=0,color=4,highlight=3},
 eyes=2, features={[0]=-0.15,[13]=0.2},
 overlays={[1]={style=10,opacity=0.65,color=4}},
 components={[3]={4,0},[4]={10,0},[6]={10,0},[8]={31,0},[11]={10,0}},
 props={[0]={-1,0}}
}
```

In the NPC use `appearance=BS.AppearancePresets.custom`. The `head` entries are two shape parent IDs, two skin parent IDs, shape and skin blend ratios (0–1). `features` maps indices 0–19 to values between -1 and 1. `overlays` maps indices 0–12 (e.g. beard 1, eyebrows 2, makeup 4, blush 5) to style, opacity (0–1), color and highlight. `hair` overrides component slot 2; `eyes` accepts values 0–31 subject to the model. Use compatible indices from your installed clothing menu.

| Component | Clothing |
|---|---|
| 0–2 | Head, mask, hair |
| 3 | Torso/arms |
| 4 | Legs |
| 5 | Bag/parachute |
| 6 | Shoes |
| 7 | Accessories |
| 8 | Undershirt |
| 9 | Armour |
| 10 | Decals |
| 11 | Tops/jackets |

`components[index]={drawable,texture,palette}` (palette defaults to 0). `props[index]={drawable,texture}`; slots 0 hat, 1 glasses, 2 ears, 6 watch, 7 bracelet; -1 clears a prop. Invalid drawable indices are skipped and invalid textures fall back to 0. Check torso and clothing combinations in-game, especially with custom clothing packs.

For portraits use `portrait='headshot'` or put `guide_custom.webp` in `html/assets/images/` and use `portrait='guide_custom.webp'`. Native headshots fall back to a local icon on failure. If an NPC floats, adjust `zOffset` in small increments and verify the actual interior floor. Use `0.0` if the coordinate already represents the appropriate spawn height.

## Theme, camera, animation, notification and log reference

| File | Fields/defaults | Effect |
|---|---|---|
| `theme.lua` | `accent='#e13d4c'`, `background='#141419'`, `surface='#222229'` | Accent, panel and message backgrounds. |
| `theme.lua` | `text='#f5f5f6'`, `muted='#a5a5b1'`, `radius=18` | Primary and secondary text, radius in pixels. |
| `animations.lua` | `enabled=true`, `allowScenario=false`, `turn=true`, `duration=1600` | Reactions, scenarios, facing, duration in ms. |
| `animations.lua` | `reactions` | `greeting`, `answer`, `unknown`, `yes`, `no`, `gps`, `goodbye`, each with `dict` and `clip`. |
| `camera.lua` | `enabled=false`, `distance=1.8`, `height=0.65`, `fov=48.0`, `transition=350` | Global camera, metres, degrees, transition in ms. Global camera can override NPC `camera=false`; leave global disabled for per-NPC use. |
| `notify.lua` | `mode='auto'`, `Custom(message,kind)` | Custom notification callback; false or failure uses native fallback. |
| `logging.lua` | `enabled=false`, `console=true`, `file=false`, `webhook=false` | Main switch and log destinations. |
| `logging.lua` | `webhookUrl=''`, `includeText=false`, `maxEntries=200`, `maxLength=120`, `retentionSeconds=86400` | Private webhook, optional input, entry/text limits and retention in seconds. |

Use `html/style.css` `.panel` rules to change panel placement. Preserve transparent root/body styling, `[hidden]` and `data-bs-ui` guards in CSS and HTML. The normal dialogue closes with Escape; the admin panel has its own close button. Avoid prop scenarios: if a scenario is explicitly enabled, dialogue gestures are suppressed so it is not repeatedly interrupted. Existing world props from older releases are not indiscriminately deleted.

For custom notifications, set `mode='custom'` and implement `Custom(message,kind)` using your installed client notification interface. Return true on success and false to use the native fallback. Do not copy guessed event names from another server. The built-in ESX and QB adapters use their framework notifications when available.

## Complete location and question example

Append this after the default example-location disabling loop in `config/locations.lua`:

```lua
BS.Locations[#BS.Locations+1]={
 id='custom_store',category='food',name={hu='Saját üzlet',en='Custom store'},
 description={hu='Étel és ital',en='Food and drinks'},
 coords=vector4(25.7,-1347.3,29.5,0.0),gps=true,distance=true,enabled=true
}
```

Replace coordinates with your actual shop. `enabled=false` hides the location; `gps=false` disables waypoint creation but not information; `distance=false` hides the distance; `image` is a local asset filename; `conditions` restricts access; `secret=true` marks a secret location. Distance is straight-line XYZ, waypoint uses XY. The list is limited by `maxLocations` and filtered by the NPC's lists and permissions.

Append to `questions/en.lua` after the existing tables:

```lua
BS.Questions.en[#BS.Questions.en+1]={
 id='custom_store_topic',category='shops',question='Where is the custom store?',
 phrases={'Where is the custom store?','How do I find the custom store?',
 'Custom store location','Where can I find the custom store?','Show the custom store!'},
 keywords={'custom','store','location'}, required={{'custom'},{'store'}},
 excluded={'bank'},priority=0,
 answers={'Find it here: {location}.','Look for {location}.','Try {location}.'},
 kind='loc',value='custom_store',related={'food_price'},enabled=true
}
```

Use the same topic ID in `questions/hu.lua` with Hungarian text. The city guide already accepts all categories; add `shops` to other NPCs as necessary. To suggest the question add `custom_store_topic` to `suggestions`. `value` references the location ID or category, not its display name. For `data` topics use a `BS.ServerInfo` key; for `provider` a provider ID; for `text` direct answers. `{location}` and `{value}` are replaced by actual location/data values, `{npc}` and `{player}` by available context. `special` is for existing built-in behavior, not arbitrary event names. `costTopic` links to an existing price topic, `related` supports context scoring. Required keyword groups are ANDed; alternatives within each group are ORed. `excluded` rejects unwanted words; `priority` adjusts non-exact scores. Test ambiguous phrasing in the diagnostics before increasing priority.

Set actual prices in `config/serverinfo.lua`, e.g. `BS.ServerInfo.food_price='$25'` (example only). A custom data topic may use `kind='data',value='my_price'` and `{value}` in its answers. Strings, numbers and localized tables are supported. `BS.Guidance` supplies optional general guidance for missing server-specific data. `nil` means missing, not zero. The data key list is documented at the end of `serverinfo.lua`.

In `dictionary/en.lua` and `dictionary/hu.lua`, `synonyms` maps canonical words to alternatives, `stop` removes filler words, `negation` identifies negation, `questionStarts` identifies question starters, `conjunctions` supplies splitting markers. Avoid merging separate concepts. Add locale labels in `locales/`. For more languages, register new locale, dictionary and question files in the manifest in the same order as existing languages, then set `acceptedLanguages`; additional alphabets require normalization and tests. Preserve stable topic IDs across languages. The matcher currently uses `answer`, `clarify` and `margin` to decide; `high` is reserved. The client clamps typing delay to 2000 ms. Increasing thresholds may increase clarification requests; decreasing them can increase false matches.

## Integration contracts and safe examples

All adapters in `config/integrations.lua` run on the server. Use only authoritative data and keep checks and providers read-only and non-blocking. Return nil when information is unavailable.

| Adapter | Contract |
|---|---|
| `player(source)` | Optional table containing `name`, `job`, `jobLabel`, `grade`, `gradeLabel`, `duty`, `salary`, `bank`, `cash`, `raw`; falls back to framework if unavailable. |
| `duty(source,player)` | true / false / nil for unavailable. |
| `item(source,item,count)` | Exactly true if the required count is held, otherwise false. |
| `gameTime()` | Numeric hour and minute from an authoritative game-time source. |
| `restart()` | String, number or localized table. |
| `providers[id](source,lang)` | String, number, boolean, localized value or nil. |

Built-in dynamic provider IDs include `players`, `max_players`, `name`, `job`, `grade`, `job_salary`, `bank`, `cash`, `duty`, `restart`, `game_time`, `police_count`, `ems_count`, `mechanic_count`. Change your faction job mapping in the `jobs` table in `server/dynamic.lua` (defaults: police/sheriff, ambulance/ems, mechanic). Duty counters never assume job membership means on-duty status. An unavailable duty status can cause a missing count rather than a misleading value.

```lua
BS.Integrations.providers.city_help=function(source,lang)
 return lang=='hu' and 'Keresd a városi informátort.' or 'Visit the city guide.'
end
BS.CustomConditions.my_check=function(source,player,context)
 return player.job=='police'
end
BS.Actions.my_info={conditions={job='police'},run=function(source,context)
 return context.data=='fixed_service'
end}
```

The provider is referenced by `kind='provider',value='city_help'`. The custom condition is referenced by `conditions={custom='my_check'}`. The sample action demonstrates the contract only (no external side effect). Add `actions={{id='my_info',label={hu='Információ',en='Information'},data='fixed_service'}}` to an eligible topic. The NPC's optional `actions` list must also allow it. `run(source,context)` must return exactly true to report success; context contains `npc`, `topic`, `data` from server configuration. Never execute arbitrary user commands or events. Keep secrets in server-only configuration and mark secret topics in both languages; passwords are exact and case-sensitive. Secret locations should have `secret=true` and appropriate access conditions.

From another resource, client example: `exports['blacksector_npcdialogue']:OpenDialogue('city_guide')`; server example: `exports['blacksector_npcdialogue']:OpenDialogue(source,'city_guide')`. This does not bypass permission, distance, bucket or local NPC loading checks. Runtime registration is not persistent. To retain an NPC after restart, edit `config/npcs.lua`. Do not expose server-only data by adding it to shared scripts or NUI files.

## Troubleshooting

| Symptom | Check |
|---|---|
| Resource does not start | Server console, OneSync, folder name, manifest and startup order. Fix the file/line reported for Lua syntax errors. |
| NPC missing | `enabled`, routing bucket, conditions, hours, stream radius, model and coordinates; check F8 for model errors. |
| No target | Target running, correct adapter, distance and NPC availability. |
| Floating/sunken NPC | Adjust `coords.z` or `zOffset`; check the correct MLO floor. |
| Incorrect outfit | Male/female model and component/texture indices; match arms and undershirt to top. |
| Missing portrait | Try a local PNG/WebP and check its name and manifest asset list. |
| Black/grey screen | Check whether stopping this resource resolves it; keep the closed NUI guards and transparency styles; inspect F8. Do not restore older CSS. |
| Unknown/wrong answer | Language, NPC categories, topic phrases, required/excluded words, synonym rules, diagnostic scores. |
| Missing price/duty count | Central data, authoritative adapters and actual job names. Missing information is not zero. |
| No GPS | Enabled location, `gps`, NPC restrictions, permissions and current action ID. Ask again if an action has expired or been consumed. |
| Debug not available | Set `debug=true`, grant the ACE permission, verify inheritance, restart. |
| Changes not reflected | Confirm the running folder, restart and avoid duplicate copies. |

When reporting a problem provide resource version, framework/target version, server and F8 errors, NPC ID and reproduction steps. Do not disclose passwords, webhook URLs or player information. Tests are not loaded during ordinary resource startup. Mock tests do not replace live FXServer and FiveM client validation.


## Topic categories

| ID | Topics | Description |
|---|---:|---|
| `general` | 30 | City and general information |
| `jobs` | 30 | Employment |
| `vehicles` | 25 | Vehicles and garages |
| `police` | 20 | Police |
| `ems` | 20 | EMS |
| `locations` | 20 | Places and navigation |
| `shops` | 20 | Shops and commerce |
| `server` | 20 | Server features |
| `bank` | 15 | Banking |
| `property` | 15 | Property |
| `rules` | 15 | Roleplay rules |
| `chat` | 20 | Conversation |
