# Components, APIs, and Where to Modify

## 1. LVGL (v9.4.0) - UI Framework

**Docs:** https://docs.lvgl.io/9.4/

Drives the entire UI. The key file is **`src/FurbleUI.cpp`** which builds all menus, handles input, and manages the display.

### Widgets Used

| Widget | Docs | Purpose |
|--------|------|---------|
| `lv_win` | [Window](https://docs.lvgl.io/9.4/widgets/win.html) | Root window with header/content |
| `lv_menu` | [Menu](https://docs.lvgl.io/9.4/widgets/menu.html) | All navigation menus |
| `lv_label` | [Label](https://docs.lvgl.io/9.4/widgets/label.html) | Text everywhere |
| `lv_image` | [Image](https://docs.lvgl.io/9.4/widgets/image.html) | Icons in menus/header |
| `lv_switch` | [Switch](https://docs.lvgl.io/9.4/widgets/switch.html) | Settings toggles |
| `lv_slider` | [Slider](https://docs.lvgl.io/9.4/widgets/slider.html) | Brightness control |
| `lv_roller` | [Roller](https://docs.lvgl.io/9.4/widgets/roller.html) | Intervalometer spinners |
| `lv_bar` | [Bar](https://docs.lvgl.io/9.4/widgets/bar.html) | Connection progress |
| `lv_button` | [Button](https://docs.lvgl.io/9.4/widgets/button.html) | Menu items |
| `lv_checkbox` | [Checkbox](https://docs.lvgl.io/9.4/widgets/checkbox.html) | Multi-connect selection |
| `lv_msgbox` | [Message Box](https://docs.lvgl.io/9.4/widgets/msgbox.html) | Connect dialog, lock screen |
| `lv_line` | [Line](https://docs.lvgl.io/9.4/widgets/line.html) | Decorative elements |

### Core Systems

- [Display](https://docs.lvgl.io/9.4/porting/display.html) - `lv_display_create`
- [Input device](https://docs.lvgl.io/9.4/porting/indev.html) - `lv_indev_create` (buttons + touch)
- [Groups](https://docs.lvgl.io/9.4/overview/group.html) - `lv_group_create` (keyboard/button navigation)
- [Timer](https://docs.lvgl.io/9.4/overview/timer.html) - `lv_timer_create` (periodic updates)
- [Flex layout](https://docs.lvgl.io/9.4/layouts/flex.html) - Row/column layouts
- [Grid layout](https://docs.lvgl.io/9.4/layouts/grid.html) - Main menu grid
- [Themes](https://docs.lvgl.io/9.4/overview/style.html) - `setTheme()` in FurbleUI.cpp

### Files to Modify

- `src/FurbleUI.cpp` - All menu construction and event handlers
- `src/FurbleUIIntervalometer.cpp` - Intervalometer UI logic
- `include/FurbleUI.h` - UI class definition, string constants, layout sizes
- `components/icons/` - Icon assets (LVGL image descriptors)

---

## 2. esp-nimble-cpp (v2.3.4) - Bluetooth Low Energy

**Docs:** https://h2zero.github.io/esp-nimble-cpp/

Handles all BLE communication with cameras.

| Class | Purpose | Where used |
|-------|---------|------------|
| `NimBLEDevice` | BLE stack init, security config | `lib/furble/Device.cpp` |
| `NimBLEScan` | Discover cameras | `lib/furble/Scan.cpp` |
| `NimBLEAdvertisedDevice` | Parse advertisement data | `lib/furble/FujifilmBasic.cpp`, `FujifilmSecure.cpp` |
| `NimBLEClient` | Connect to camera | `lib/furble/Camera.cpp` |
| `NimBLERemoteService` | Discover BLE services | `lib/furble/Fujifilm.cpp`, `FujifilmBasic.cpp` |
| `NimBLERemoteCharacteristic` | Read/write/subscribe to characteristics | `lib/furble/Fujifilm.cpp` |
| `NimBLEAddress` | MAC address handling | Throughout `lib/furble/` |
| `NimBLEUUID` | Service/characteristic UUIDs | `lib/furble/Fujifilm.h`, `FujifilmSecure.h` |

### Files to Modify

- `lib/furble/Fujifilm.cpp` - Shutter/focus commands, notifications
- `lib/furble/FujifilmBasic.cpp` - Token pairing, connection flow
- `lib/furble/FujifilmSecure.cpp` - Encrypted connection flow
- `lib/furble/CameraList.cpp` - Camera discovery matching, NVS persistence
- `lib/furble/Scan.cpp` - BLE scanning control

---

## 3. M5Unified (v0.2.13) - Hardware Abstraction

**Docs:** https://github.com/m5stack/M5Unified

| API | Purpose | Where used |
|-----|---------|------------|
| `M5.begin()` | Initialize hardware | `src/main.cpp` |
| `M5.Display` | LCD display control | `src/FurbleUI.cpp` |
| `M5.BtnA/B/C/PWR` | Physical buttons | `src/FurbleUI.cpp` (input callbacks) |
| `M5.Touch` | Touchscreen input | `src/FurbleUI.cpp` |
| `M5.Power` | Battery level, power off | `src/FurbleUI.cpp` |
| `M5.update()` | Poll hardware state | `src/FurbleUI.cpp` (main loop) |

### Files to Modify

- `src/main.cpp` - Device initialization, task creation
- `src/FurbleUI.cpp` - Button/touch input callbacks, display flush

---

## 4. M5GFX (v0.2.19) - Display Driver

**Docs:** https://github.com/m5stack/M5GFX

Used internally by M5Unified for display rendering. LVGL writes pixels, M5GFX pushes them to the LCD via `pushImageDMA()` in `FurbleUI.cpp:displayFlush()`.

---

## 5. ESP-IDF (v5.4.2) - Base Framework

**Docs:** https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/

| API | Docs | Where used |
|-----|------|------------|
| NVS Flash | [NVS](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/storage/nvs_flash.html) | `lib/preferences/Preferences.cpp` |
| FreeRTOS | [FreeRTOS](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/system/freertos.html) | `src/FurbleControl.cpp`, `src/main.cpp` |
| BLE Power | [Controller](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/bluetooth/controller_vhci.html) | `lib/furble/Device.cpp` |
| Sleep | [Sleep Modes](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/system/sleep_modes.html) | `src/FurbleUI.cpp` |

### Files to Modify

- `lib/preferences/Preferences.cpp` - NVS wrapper
- `src/FurbleSettings.cpp` - Settings definitions and defaults
- `include/FurbleSettings.h` - Settings enum

---

## 6. PlatformIO - Build System

**Docs:** https://docs.platformio.org/en/latest/

| Config File | Purpose |
|-------------|---------|
| `platformio.ini` | Board, dependencies, build flags |
| `sdkconfig.m5stick-s3` | ESP-IDF Kconfig (BLE, flash, memory, partitions) |
| `src/idf_component.yml` | ESP-IDF component manager deps (NimBLE, LVGL) |
| `src/CMakeLists.txt` | Source file registration |
| `components/icons/CMakeLists.txt` | Icon component registration |

---

## Quick Reference: "I want to change X, where do I look?"

| Goal | File(s) |
|------|---------|
| Add/change a menu item | `src/FurbleUI.cpp` |
| Change menu strings | `include/FurbleUI.h` (string constants) |
| Change icon sizes | `include/FurbleUI.h` (`ICON_MENU_SIZE`) |
| Change a setting default | `src/FurbleSettings.cpp` (`init()`) |
| Add a new setting | `include/FurbleSettings.h` + `src/FurbleSettings.cpp` |
| Modify shutter behavior | `lib/furble/Fujifilm.cpp` |
| Change connection flow | `lib/furble/FujifilmBasic.cpp` or `FujifilmSecure.cpp` |
| Adjust intervalometer | `src/FurbleUIIntervalometer.cpp` + `include/interval.h` |
| Change button mappings | `src/FurbleUI.cpp` (`initInputDevices()`, button read callbacks) |
| Modify display brightness | `src/FurbleUI.cpp` (`addDisplayMenu()`) |
| Change BLE scan behavior | `lib/furble/Scan.cpp` |
| Add a new camera type | `lib/furble/CameraList.cpp` (`match()` + `load()`) |
