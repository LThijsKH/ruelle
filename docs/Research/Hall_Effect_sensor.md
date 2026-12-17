# Speed Sensing (Hall Effect vs BLE Wheel Sensor)

## Why not GPS alone?
GPS speed works well in open sky (like the F1 track or the estacade), but drops out or gets noisy under Canal bridges, trees, and downtown buildings. It also drifts at 0 km/h when stopped at lights and adds small errors over twisty rides.

## Two ways to measure wheel speed
1. **Wired Hall-effect sensor + spoke magnet:**
   - Sensor mounts on the fork, magnet on a spoke, wire runs up to the head unit.
   - Simple, direct pulse timing (`speed = circumference / dt`), and zero wireless overhead.
   - Downside is routing a cable up the bike and needing an extra sealed connector on the case.
2. **BLE wheel speed/cadence sensor (e.g. Magene S3+):**
   - Uses an internal magnetic/motion sensor and broadcasts standard BLE Cycling Speed & Cadence (`0x1816`).
   - No wire up the fork, and doubles as a great test for the BLE peripheral stack I already need for heart rate and power meters.

## Current plan
- Test with a **BLE speed/cadence sensor** first (and optionally log a basic Hall sensor on the bench/Stage 1 logger).
- Log GPS speed and wheel speed at the same time along the Lachine Canal to compare them under bridges and try auto-calibrating wheel circumference from clean open-sky GPS stretches (useful since tire width/pressure changes circumference).

## Still to check
- Update lag at very low speeds with a single pulse per revolution.
- Exact BLE notification rate and reconnection behaviour if the sensor sleeps at a stop.
