# Changelog

## 1.0.3 – Source cleanup and configuration documentation

- Removed non-configuration source comments; retained configuration explanations.
- Expanded English and Hungarian installation, configuration, integration and troubleshooting guides.
- No changes to dialogue behavior, NPCs, default values or NUI features.

## 1.0.2 – NPC presentation and prop hotfix

- Six configurable male/female freemode character presets; per-NPC spawn Z offset.
- Removed clipboard scenario and repeated task clears; prop-free secondary gestures only, optional scenarios protected from interruption.
- Default native NPC headshot with native fallback and session-safe handle cleanup.
- Removed dialogue X and brand label; Escape retained. Wrapped suggested questions.
- Preserved transparent startup and existing dialogue engine.

## 1.0.1 – transparent NUI hotfix

- Removed the root dark color scheme that can produce an opaque CEF canvas.
- Added critical inline transparency and an independent closed-state display guard before CSS/JS load.
- Explicitly release NUI focus and send a close message at client startup when no dialogue/debug session exists.
- Kept the original panel theme, dialogue engine and configuration unchanged.

## 1.0.0 – development package

- Server-side bilingual rule-based question recognition, 250 shared topics, synonyms and spelling correction.
- NPC configuration, framework/target adapters, vector4 location cards, session-scoped GPS actions and conversation context.
- Dynamic data and condition adapters, secret topics, admin diagnostics, opt-in logs and runtime exports.
- Local red/black NUI, optional camera and animation/portrait features, notifications and cleanup paths.
- Lua mock tests and browser DOM smoke tests; live FiveM compatibility and performance verification remain pending.
- No audio or mandatory external service.
