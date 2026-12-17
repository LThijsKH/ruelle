# Barometric Pressure Sensor

## Why I want one
- Raw GPS altitude is noisy and tends to over-report climbing on flat rides.
- A barometer tracks relative elevation changes and grade much more smoothly over a ride.

## Options I'm looking at
- **Bosch BMP390** (e.g. Adafruit breakout) or **BMP581** (SparkFun breakout).
- Both talk over **I²C**, draw well under 1 mA, and have high enough resolution to catch small climbs and bridges cleanly.
- Skipping cheap BME280 clones on AliExpress since many are actually BMP280s and accuracy varies.

## Known trade-offs
- Barometric pressure drifts as the weather changes over a multi-hour ride, so absolute altitude needs a calibration point (either manual or anchored to GPS at ride start).
- The enclosure needs a small waterproof breathable vent (like a Gore-Tex membrane) so air pressure reaches the sensor without letting rain or road salt in.

## Still to check
- Exact pressure noise / filtering needed so grade % doesn't jump around while riding.
- Writing the I²C driver directly from the datasheet in ESP-IDF as practice instead of dropping in a prebuilt library.
