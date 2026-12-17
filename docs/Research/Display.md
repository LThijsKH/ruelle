# Display

## What I need from it
- Readable in direct sunlight without killing the battery.
- Fast enough refresh rate for live speed, even in Montreal winter cold.
- Fits a slim case and keeps the whole unit above ~12 hours of runtime in cold weather.
- No touchscreen (rain, sweat, and winter gloves break touch; sticking to physical side buttons).

## Options compared
- **Backlit colour TFT/IPS LCD:** Looks nice indoors, but the backlight draws roughly 20-60 mA and washes out in sun. That would roughly double the battery size needed.
- **E-paper:** Uses almost no power, but refreshes slowly and gets even slower in freezing temperatures.
- **Reflective monochrome MIP (Memory-in-Pixel):** Gets easier to read in sunlight, updates fast enough for live numbers, and draws under 1 mA (~0.05 mA typical for a Sharp Memory LCD).

## Current pick
- **Adafruit Sharp Memory Display 2.7" (400x240, monochrome, #4694)** for the dev-board stage over SPI.
- Because it has no built-in backlight, I'll add a small front/side light for dark winter commutes and look into a matte cover to cut glare.

## Still to check
- Real refresh behaviour and contrast in freezing temperatures (plan to freezer-test at -20 C).
- Graphics library choice on ESP-IDF (e.g. LVGL vs writing a lightweight framebuffer driver).
