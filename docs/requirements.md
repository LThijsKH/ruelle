# What I want out of a cycle computer

- ## Location & Heading

    [GPS Module](./Research/GPS_Module.md)
    - Magnetometer / 9-axis IMU so the map doesn't spin when stopped and auto-pause doesn't misfire

- ## Altitude

    [Barometric Pressure Sensor](./Research/Barometric_Pressure_Sensor.md)
    - Smoother elevation gain than raw GPS altitude

- ## Speed

    [GPS Module](./Research/GPS_Module.md) & [Hall Effect Sensor](./Research/Hall_Effect_sensor.md)
    - Compare GPS speed against wheel speed (wired Hall effect or BLE speed/cadence sensor) for sensor fusion under bridges and trees

- ## External measurement support
    Ability to connect and read data from BLE sensors (no ANT+, since certification ended):
    - Heart Rate Monitor
    - Cadence
    - Power
    - Speed

    Bluetooth connectivity on [Board](./Research/Board.md#bluetooth)

- ## [Display](./Research/Display.md) & Controls
    - Speed Indicator
    - Heart Rate (Zones)
    - Offline maps / GPX course following (return to course, not recompute to finish)
    - Power
    - **No colour LCD:** reflective monochrome MIP display (Sharp Memory LCD) for sunlight readability and low power, with a front light for dark commutes
    - **No touchscreen:** physical glove-friendly side buttons that still work in rain and winter cold

- ## Battery & Cold Weather
    - At least ~12 hours of runtime in Montreal winter cold (−20 °C) while staying very slim
    - Coulomb-counting fuel gauge (avoids voltage-sag)
    - Brown-out detection to flush the active ride file before power drops
    - User-replaceable battery (and option to run an external pocket battery in deep cold)

- ## Storage & Strava Uploads
    - Local microSD card as the source of truth (crash-safe continuous FIT recording + GPX fallback, so rides aren't lost)
    - Direct Wi-Fi uploads on [Board](./Research/Board.md#wifi)
    - No subscriptions: DIY builders bring their own Strava API key; sold units upload through a lightweight Ruelle server
    - Keep upload targets swappable (e.g. intervals.icu + direct USB/SD access)

- ## Case & Mount
    - 3D printed case (ASA/PETG, not PLA)
    - Waterproof / gasketed, minimal exposed ports
    - Handles hot summers and −20 °C Montreal winters
    - Garmin quarter-turn mount with a separate screw-on, 3D-printable tab
    - Buzzer / LED for turn cues that are still noticeable in wind
