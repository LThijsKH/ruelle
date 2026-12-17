# GPS Module

## What I need from it
- Reliable position and track logging for rides around Montreal (F1 track, Lachine Canal, downtown, and touring).
- Low continuous current draw so it fits inside a 12+ hour cold-weather battery budget.
- Available as a breakout now and as a bare module I can put on my own Altium PCB later.

## Current pick
- **u-blox MAX-M10S** (starting with the SparkFun `GPS-18037` breakout + external SMA antenna for breadboarding, then moving to the bare `MAX-M10S` + ceramic patch antenna on the PCB).
- Talks over **UART** (also supports I²C), draws roughly ~8 mA continuous tracking (under 25 mW in datasheet, lower in power-save mode), and is widely used in recent DIY bike computers.
- Avoiding cheap AliExpress "u-blox M10" boards since clones are common; ordering from DigiKey/Mouser.

## Known limits & notes
- GPS gives velocity via Doppler shift, which is accurate in open sky, but degrades under bridges, heavy trees, and tall buildings (why I also want wheel-speed data).
- GPS can't give heading when stopped, so I'm planning to pair it with a magnetometer / 9-axis IMU on the board.
- GPS altitude is noisy and inflates elevation gain on flat roads, so elevation will come from the barometer.

## Still to check
- Cold start vs warm start time-to-fix with a small patch antenna.
- Whether UBX binary protocol is worth using over NMEA for cleaner parsing and lower overhead on ESP-IDF.
