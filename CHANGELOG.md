# Changelog

## Initial Release

FujiTrigger - standalone Fujifilm BLE remote for M5StickS3, derived from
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
