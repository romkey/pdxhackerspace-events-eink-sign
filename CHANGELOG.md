# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- reTerminal E1004 (13.3") example using ESPHome's native `Seeed-reTerminal-E1004` display.
- `packages/battery.yaml`, shared by the reTerminals and the EE04.
- Docker Compose services (`validate`, `build`, `lint`, `dashboard`), pre-commit
  checks, CI, Lint and Release workflows, Renovate, and project docs following
  [esphome-ai-coding-rules](https://github.com/romkey/esphome-ai-coding-rules).
- Safe-mode button, esphome-lib restart button, and ESPHome project version.
- Docs: the Home Assistant template sensor that supplies the 5-day forecast.

### Changed

- **Breaking:** repository layout. Device configs moved from `src/` to
  `examples/`, `src/lib/events-display*.yaml` became `packages/events.yaml`
  (logic) plus `packages/events-ui-800x480.yaml` / `events-ui-1600x1200.yaml`
  (LVGL UI). Secrets now live in `examples/secrets.yaml`, using
  `api_encryption_key` and `fallback_ap_password`.
- **Breaking:** entity names no longer repeat the device name ("reTerminal
  Temperature" is now "Temperature", and so on), so Home Assistant entity ids
  and history for those entities change.
- **Breaking:** OTA uses encryption with the API key instead of a password.
- The 7.3" devices now use the same change detection and 15-minute refresh
  limit as the 13.3" ones, and no device redraws the panel at boot (that
  wiped the retained image when the content hadn't changed).
- The EE02 uses ESPHome's own `epaper_spi` (model `t133a01`) instead of a
  fork of it, which picks up Seeed's current power settings for the panel.
- The examples need ESPHome 2026.9.0 or later, for encrypted OTA and a fix for
  a hang while updating the 13.3" panels.
- esphome-lib packages are pinned to v0.2.0 instead of `main`.
- Images use the `platform: file` form ESPHome now requires.
- The EE04 no longer defines an unused buzzer output.
- The 13.3" panel datasheet is Seeed's current revision, with its source recorded.
- The OpenSCAD workflow no longer pushes STLs to `main`. It generates them
  with a pinned OpenSCAD image (also `docker compose run --rm stl`), uploads
  them as an artifact and fails pull requests whose committed STLs are stale.
  STLs were regenerated with that image.
- Battery voltage reports device/state class and is smoothed with a
  moving average.

### Removed

- `components/epaper_spi`, the fork of ESPHome's component. Its
  `Seeed-ee02-color-13.3` model is replaced by the settings in
  `examples/seeed-spectra6-13.yaml`.

### Security

- API keys, OTA passwords and Wi-Fi credentials are no longer hardcoded in
  configs. Keys that were committed before should be rotated.
