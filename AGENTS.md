# Instructions for AI assistants

Follow https://github.com/romkey/esphome-ai-coding-rules/blob/main/RULES.md.
With Claude Code, the `esphome-rules` plugin loads them for you.

Read docs/overview.md first. `main` is protected: work on a branch and
open a pull request; CI and Lint must pass before it can merge.

<!-- Project-specific notes go below. -->

- App, not a library; no published firmware. Examples are the four real
  ESP32-S3 devices, not the generic esp32/C3/S3 set: the LVGL UI needs
  PSRAM and a specific panel.
- All four devices use ESPHome's own `epaper_spi`; don't add a fork of it.
  Fix display problems upstream.
- Panels are Spectra6: only black, white, red, yellow, blue, orange, green.
- `cases/` is OpenSCAD. After editing a .scad, run
  `docker compose run --rm stl` and commit the STLs; CI fails if they're stale.
