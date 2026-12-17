# Microcontroller & Connectivity

## Main options I looked at

- **ESP32-S3 (current pick for v1):** Built-in Wi-Fi and BLE on one chip, plenty of flash/PSRAM (looking at `N16R8` dev boards with 16 MB flash and 8 MB PSRAM for display buffers and TLS), and ESP-IDF lets me work with FreeRTOS and write my own sensor drivers instead of relying on Arduino libraries.
- **STM32 (e.g. STM32WB):** Better low-power idle draw and great industry experience, plus proper debugging. The main catch is no built-in Wi-Fi, so I'd need a second chip (like an ESP32-C3) just to handle HTTPS uploads.
- **Nordic nRF52:** Very strong for BLE and low power, same Wi-Fi issue as STM32.

For v1 I'm starting on an **ESP32-S3** so I can get a working ride logger and Wi-Fi upload path faster, then measure real current draw. If BLE ends up eating too much battery, a later revision could split the work (low-power main MCU + small Wi-Fi co-processor that stays asleep until upload).

## Connectivity

### Bluetooth
- Used for connecting external cycling sensors (heart rate, cadence, power, speed) over standard BLE GATT profiles.
- Skipping ANT+ since ESP32 has no ANT radio and Garmin ended ANT+ certification in 2025.

### Wifi
- Used only after a ride to upload FIT/GPX files directly (Strava and/or a fallback like intervals.icu) without needing a phone app in the middle.
- Kept off during rides to save battery.

## Still to figure out
- Exact GPIO / bus pinout (`UART` for GPS, `SPI`/`SDIO` for display and microSD, `I²C` for barometer, IMU, and fuel gauge).
- Actual light-sleep current draw with BLE active (note: standard DevKitC boards have extra LEDs/regulators that throw off sleep measurements, so I'll need a bare/low-power board or my own PCB to measure real runtime).
