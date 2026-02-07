# Changelog

## Unreleased

### Changed
- **M5StickS3: Implemented 2-button navigation system**
  - Removed power button from UI navigation to prevent accidental power-off/reset
  - BtnA (front button): Selection/confirmation (ENTER)
  - BtnB (side button): Cycle through menus and options (RIGHT with wrap-around)
  - Added `lv_group_set_wrap()` for circular menu navigation
  - Sliders (brightness, TX power) wrap from max to min values
  - Shutter mode: BtnA triggers shutter, BtnB short-press for focus, long-press to go back
  - Left navigation button hidden in all control modes on M5StickS3
  - Other M5 devices (M5StickCPlus2, M5Stack) retain 3-button navigation

### Ported from furble PR #250 (`vTEST-245g`)
- Extract power management into `powermgmt.h`/`powermgmt.cpp` module
- Replace inline `esp_pm_configure()` in `main.cpp` with `powermgmt_sleep(true)`
- Add `PRIV_REQUIRES esp_pm` to CMakeLists.txt
- Clean up commented-out icon sources from CMakeLists.txt

### Not ported (GPS-specific, not applicable)
- Dynamic light sleep toggle in `FurbleGPS.cpp` (disables light sleep when
  GPS UART is active on M5StickS3) - GPS has been removed from this project

### Added
- Battery percentage label displayed next to battery icon in header
- Working power off via `deepSleep(0)` for M5StickS3

### Fixed
- Power off menu option now stays off (uses `deepSleep` instead of `powerOff`)

## Initial Release

Standalone Fujifilm BLE remote for M5StickS3, derived from
[furble](https://github.com/gkoh/furble).

### Added
- Fujifilm Basic camera support (token-based pairing, older firmware)
- Fujifilm Secure camera support (encrypted BLE, firmware July 2025+)
- Remote shutter and focus control
- Intervalometer (count, delay, shutter, wait)
- Multi-camera simultaneous connection
- Infinite reconnect
- LVGL UI with theme support
- NVS-backed persistent settings and camera pairings
- M5StickS3 build target (ESP32-S3)

### Removed (from furble)
- Canon EOS, Nikon, and Sony camera support
- GPS/geotag functionality and TinyGPS++ dependency
- Non-M5StickS3 board targets (M5StickC, M5StickC Plus, M5Stack Core/Core2)
- FauxNY test device
