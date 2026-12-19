# Changelog

All notable changes to `homebridge-panamax-43xx` are documented in this file.

## [1.0.16] - 2026-12-19

- **Startup Outlet State Query:** `PanamaxClient.start()` now connects once at startup (after accessory listeners are attached in `Panamax43xxPlatform.discoverDevices()`) to query `?OUTLETSTAT`, so HomeKit immediately reflects actual outlet states after a Homebridge restart without waiting for a command.

## [1.0.15] - 2026-12-13

- **Homebridge Verified Readiness:** Added a post-`removeAllListeners()` no-op socket `'error'` listener in `PanamaxClient.disconnect()`, removed the premature Verified badge from `README.md`, aligned `README.md` required fields with `config.schema.json`, updated `LICENSE` and `MAINTAINING.md`, and expanded CI testing to Node `22`, `24`, and `26`.

## [1.0.14] - 2026-12-09

- **TCP Connection & Teardown Hardening:** Tracked `connectTimeoutTimer` on `PanamaxClient` so `stop()`/`disconnect()` always cancels pending connect timeouts, enabled `setNoDelay(true)` on connect, added `isConnecting`/`writable` guards to `writeDirectly()`, and flushed writable sockets gracefully via `sock.end()` + `.unref()`'d 150ms force-destroy.

## [1.0.13] - 2026-12-08

- **Collapsible Per-Unit Configuration UI:** Added a custom Homebridge Config UI X interface (`homebridge-ui/public/index.html`, `"customUi": true`) where each Panamax unit starts collapsed as a compact summary row (`#N · Name · IP:Port · Mode`) so managing 10+ units requires minimal scrolling.
- Added **Expand All**, **Collapse All**, unit reordering (`↑`/`↓`), delete confirmation, live name/IP search filtering (shown automatically at 4+ units), and a nested collapsible **Outlets 1–8** grid.
- Enabled fallback `"expandable": true` / `"expanded": false` schema hints, `strictValidation`, and `fixArrays` in `config.schema.json`.
- Added automated Custom UI validation checks to `test-panamax.mjs` and automated GitHub Release notes generation in `.github/workflows/bump-version.yml`.

## [1.0.12] - 2026-12-08

- **Node.js 26.14 & Homebridge 2.5.1 Support:** Updated `engines` (`node: ^22.12.0 || ^24.0.0 || ^26.0.0`, `homebridge: ^1.8.0 || ^2.0.0`), added `"supports-hap"` keyword, and upgraded devDependencies (`@types/node@^26.6.11`, `homebridge@^2.5.1`, `typescript@^6.0.3`) with `ES2024` / `NodeNext`.
- Converted `'homebridge'` imports to `import type` so zero runtime `require('homebridge')` calls are emitted against ESM-only Homebridge 2.x.
- Added Homebridge 2.5+ `api.isHapEnabled()` and `api.isHapExternalsOnly()` bridge guards and compatibility tests.

## [1.0.11] - 2026-11-23

- Documented npm OIDC Trusted Publishing setup in `MAINTAINING.md`.

## [1.0.10] - 2026-11-23

- Checked exact `npm view` version output before skipping publish in CI.

## [1.0.9] - 2026-11-23

- Enabled npm OIDC Trusted Publishing on Node 24 in release workflow.

## [1.0.7] - 2026-11-23

- Prepared project per `MAINTAINING.md` and automated npm publish on push.
