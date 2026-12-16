# Changelog

All notable changes to **Antigravity-i18n** (formerly `Antigravity-ZH`) are documented here.

## [2.0.3] — 2026-12-15

### Antigravity v2.41.1+ Compatibility & macOS Installer Fixes
- **Fixed P0 cache-busted stylesheet detection (`src/host/browser-cdp.mjs`, `src/runtime/dom-engine.js`)**: Antigravity `v2.41.1` appended `?v=<hash>` query strings to core stylesheets (`/jetbox.css?v=...`, `/compiled_tailwind.css?v=...`, `/hive.css?v=...`), breaking exact `href=` selectors during cold launch. Switched all stylesheet checks to prefix selectors (`href^=`) so both main workbench injection and hive subframe capsule suppression work reliably across versioned assets.
- **Fixed cold-boot injection race & PID file persistence (`src/host/browser-cdp.mjs`)**: Added `Page.domContentEventFired` / `Page.loadEventFired` listeners, URL-change resets on `Target.targetInfoChanged`, and bounded retry (`retryUninjected()`, max 5 attempts per navigation) so sessions attached before React hydration always self-heal once the UI finishes loading. Also restores `agzh-watcher.pid` during watcher reconciliation if macOS temp cleanup removes it.
- **Fixed macOS Bash 3.2 `install.sh` error (`unbound variable`)**: Avoided expanding an empty `"${EXTRA_ARGS[@]}"` array under `set -u` when running `./install.sh` or `./install.sh <lang>` with 0–1 arguments on stock macOS `/bin/bash`.
- **Automatic legacy macOS LaunchAgent cleanup (`src/host/platform.mjs`)**: `registerAutostart()` now boots out and removes legacy v1 `me.bulegefeng.agzh.plist` when installing/uninstalling v2 `io.github.rogueai2077.agzh`, preventing duplicate background watchers.
- **Added regression test coverage (`test/engine.test.mjs`)**: Verified `ANTIGRAVITY_UI_CHECK_EXPR` and `dom-engine.js` against `?v=<hash>` stylesheets (8/8 tests passing).

## [2.0.2] — 2026-12-13

### Windows Reliability & Custom Install Path Fixes
- **Fixed P0 Windows Startup VBScript quote escaping bug (`buildWindowsWatcherVbs`)**: Extracted a testable VBScript builder in `src/host/platform.mjs` that escapes all double quotes inside `sh.Run` (producing valid triple-quoted outer paths), fixing silent `wscript.exe` compilation crashes that prevented the background watcher from starting on Windows.
- **Fixed P1 custom Windows install path discovery (`locateInstallations`)**: Added tiered Windows executable discovery when `Antigravity.exe` is installed outside the 8 default C-drive folders — supporting `AGZH_APP_PATH` / `config/preferences.json` (`detectedAppPaths`), running process lookup (`Win32_Process`), Desktop/Start Menu/TaskBar `.lnk` targets, and Registry (`Uninstall` + `App Paths`), with in-process caching, 60-second miss cooldown (zero CPU jitter during 3.5s watcher polling), and strict cross-platform test isolation.
- **Included Windows Pinned TaskBar shortcuts in patching & uninstall**: `buildDesktopLaunchers()` and `clearDesktopLaunchers()` now also patch and clean up `%APPDATA%\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar`.
- **Fixed Windows `npm test` compatibility (`test/engine.test.mjs`)**: Replaced hardcoded `/tmp` with `os.tmpdir()` and added real regression tests covering VBScript quote escaping with CJK/space paths, `AGZH_APP_PATH` / `detectedAppPaths`, discovery cache & cooldown, and TaskBar shortcut directories.

## [2.0.1] — 2026-12-01

### Discoverability, Documentation & Community Health
- Renamed repository in-place from `Antigravity-ZH` to **`Antigravity-i18n`** (GitHub automatically redirects legacy URLs; CLI retains both `aglang` and `agzh` commands).
- Promoted English `README.md` as the global entry point with dedicated localized README guides for all **21 supported languages** (`docs/README.<locale>.md`).
- Added real Chrome showcase previews for Japanese + Searchable 22-Language Capsule (`preview-ja-capsule.png`) and Arabic RTL + LTR Code Isolation (`preview-ar-rtl.png`).
- Added cross-platform GitHub Actions CI (`.github/workflows/ci.yml` on macOS, Windows, and Ubuntu), `CONTRIBUTING.md`, structured GitHub Issue Templates, and `llms.txt` for AI search indexing.

## [2.0.0] — 2026-12-01

### Global 21-Language Expansion & RTL Engine
- Expanded from 2 Chinese locales to **21 global languages** (+ instant lossless English restore = 22 display modes), totaling **55,713 validated UI entries** (`2,653` entries + 80+ dynamic templates per language):
  - `zh-CN`, `zh-TW`, `ja`, `ko`, `es`, `pt-BR`, `fr`, `de`, `ru`, `it`, `pl`, `nl`, `uk`, `tr`, `ar` (RTL), `fa` (RTL), `hi`, `id`, `vi`, `th`, `ms`.
- Replaced monolithic full-pack injection with **lean single-locale startup (~268 KB)** + **on-demand CDP pack streaming (`Runtime.addBinding`)** (~5ms live switch + automatic disk preference sync).
- Added native **RTL layout support** for Arabic (`ar`) and Persian (`fa`) with strict `ltr` isolation for `.monaco-editor`, `.xterm`, code blocks, file trees, breadcrumbs, and Git branch pills.
- Upgraded Appearance Settings control to a clean **22-language native `<select>` dropdown + one-click `EN` restore button**.
- Upgraded bottom-right Shadow DOM Floating Capsule with a **real-time searchable 22-language popover**.
- Added OS system locale auto-detection (`--lang auto` default in `install.sh` / `install.ps1`), global 21-locale `glossary.json`, and `scripts/validate-locales.mjs`.

## [1.0.0] — 2026-11-28

### Initial Release (`Antigravity-ZH`)
- Non-invasive runtime DOM localization suite for Google Antigravity `v2.36.0` / `v2.x` on macOS & Windows.
- Simplified Chinese (`zh-CN`) and Traditional Chinese (`zh-TW`) modular dictionaries (2,653 entries each), dual-WeakMap lossless restoration, developer terminology toggle, and single-connection Browser-level CDP multiplexer.
