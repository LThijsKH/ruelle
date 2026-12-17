# Ruelle - A DIY Cycling Computer

I'm building my own open-source cycling computer from scratch for any sort of biking (from touring to racing)

I love analyzing my cycling data and want full control and access to all of it without paying a subscription or getting locked into one company's ecosystem. On top of that, a lot of commercial units die quickly in the cold or rely on touchscreens that don't work well in rain and winter gloves or are craazy expensive. The goal with Ruelle is something clean, button-only, repairable, able to last 12+ hours in the cold, and able to keep all my raw ride data locally while uploading straight over Wi-Fi.

Right now this is an early-stage project. I'm starting with dev boards and component research before moving to a custom PCB and a 3D-printed enclosure.

## Current plan

1. **Stage 1** *(In progress)*: Requirements, component selection, and basic ESP32-S3 bring-up with ESP-IDF (logging GPS and sensor data to microSD).
2. **Stage 2:** Display, physical buttons, barometer/IMU, battery gauge + cold-weather power testing, and Wi-Fi ride uploads.
3. **Stage 3:** Custom PCB in Altium Designer using the same ICs from the dev-board phase.
4. **Stage 4:** Gasketed 3D-printed case, replaceable Garmin quarter-turn mount tab, and real cold-weather testing.

## Repo layout

```text
ruelle/
├── docs/
│   ├── requirements.md    # System requirements
│   └── Research/          # Component research notes
├── Firmware/              # ESP-IDF / PCB firmware
├── Hardware/              # Altium schematics and PCB layout
└── Experiments/           # Small standalone tests
```



