# Discovery: M5StickS3 Power Off Behavior

## Problem

The "Off" menu option turns the screen off briefly but the device restarts immediately after.

## Root Cause

The M5StickS3 uses a **`pmic_m5pm1`** power management IC, which is distinct from the AXP192 (StickC) or AXP2101 (CoreS3) PMICs used by other M5Stack devices.

### Current Code Path

`src/FurbleUI.cpp:848-853`:
```cpp
lv_obj_add_event_cb(
    off.button,
    [](lv_event_t *e) {
#if defined(FURBLE_M5STACK_CORE)
        esp_sleep_disable_wakeup_source(ESP_SLEEP_WAKEUP_TIMER);
#endif
        M5.Power.powerOff();
    },
    LV_EVENT_CLICKED, NULL);
```

### What `M5.Power.powerOff()` does

1. Calls `M5.Display.sleep()` and `M5.Display.waitDisplay()` to turn off the screen
2. Calls `_powerOff(false)` which for `pmic_m5pm1` writes register `0x0C` bits `01` to the PMIC over I2C - signaling a power off

Source: `.pio/libdeps/m5stick-s3/M5Unified/src/utility/Power_Class.cpp:969-977`:
```cpp
case pmic_t::pmic_m5pm1:
    {
        uint8_t reg_val = M5.In_I2C.readRegister8(m5pm1_i2c_addr, 0x0C, i2c_freq);
        reg_val &= ~0x03;  // Clear bits 1:0
        reg_val |= 0x01;   // Set to 01 (power off)
        M5.In_I2C.writeRegister8(m5pm1_i2c_addr, 0x0C, reg_val, i2c_freq);
    }
    break;
```

### Why it doesn't stay off

The PMIC powers off the system, but the ESP32-S3 has default wakeup sources enabled (e.g., timer, GPIO). When power cycles, the ESP32-S3 boots fresh from flash - effectively a restart, not a sustained power off.

The `esp_sleep_disable_wakeup_source(ESP_SLEEP_WAKEUP_TIMER)` guard is only compiled for `FURBLE_M5STACK_CORE`, so it's a no-op on M5StickS3.

## M5Unified `deepSleep()` Alternative

M5Unified also provides `Power_Class::deepSleep()` which enters ESP32 deep sleep mode:
- Puts the ESP32-S3 into ultra-low-power state
- Can optionally disable all wakeup sources (`micro_seconds = 0` means sleep indefinitely)
- On the M5StickS3, physical button press should still wake the device

Source: `.pio/libdeps/m5stick-s3/M5Unified/src/utility/Power_Class.hpp:142`:
```cpp
void deepSleep(std::uint64_t micro_seconds = 0, bool touch_wakeup = true);
```

## Plan

Modify the power off handler to disable all wakeup sources before calling `powerOff()`:

```cpp
lv_obj_add_event_cb(
    off.button,
    [](lv_event_t *e) {
        esp_sleep_disable_wakeup_source(ESP_SLEEP_WAKEUP_ALL);
        M5.Power.powerOff();
    },
    LV_EVENT_CLICKED, NULL);
```

If the PMIC power-off still doesn't hold, fall back to deep sleep:

```cpp
lv_obj_add_event_cb(
    off.button,
    [](lv_event_t *e) {
        M5.Display.sleep();
        M5.Display.waitDisplay();
        esp_sleep_disable_wakeup_source(ESP_SLEEP_WAKEUP_ALL);
        M5.Power.deepSleep(0, false);
    },
    LV_EVENT_CLICKED, NULL);
```

The `deepSleep(0, false)` call means: sleep indefinitely, no touch wakeup. The physical power button should still wake the device via the PMIC interrupt line.

## References

- `Power_Class.cpp` lines 960-990: `_powerOff()` implementation for `pmic_m5pm1`
- `Power_Class.cpp` lines 1202-1207: `powerOff()` wrapper
- `Power_Class.hpp` line 142: `deepSleep()` declaration
- ESP-IDF docs: [Sleep Modes](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/system/sleep_modes.html)
