# roomsense-iq — a personal fork

This is a working fork of the [RoomSense IQ](https://github.com/roomsense/roomsense-iq)
firmware. The hardware is an ESP32-S3 board with an LD2410 24 GHz presence radar, plus an
optional ClimateSense daughterboard carrying SCD40 (CO2), SGP40 (VOC), MPM10 (particulate),
TGS5141 (CO) and a temperature/humidity sensor.

**It is now quite different from the published firmware.** It carries our own fixes, different
publish cadences, extra diagnostics, per-room radar tuning, and a companion visualiser. If you
are looking for the vendor's code, use the upstream repository — this fork exists to run four
units in one house.

- Based on upstream `main` at `f273791` (2025-08-25), plus the merges listed below.
- Not rebased onto later upstream work: everything upstream has added since is licence files
  (`41def0f`, `d8db429`, 2026-12-02), and those files have been taken in as-is.
- Built with ESP-IDF v4.4.8, target `esp32s3`, and flashed over each unit's own `/OTAupdate`
  endpoint — no serial, no opening the enclosure.

## What is different

### Merged here (open upstream as #13, #14 and #15)

- **The web UI's Access Point switch actually works.** It used to flip the toggle without
  touching the radio, so the SoftAP stayed up; the panel now really disables it, and the
  setting survives a reboot.
- **One Home Assistant device per unit.** All four units used to collapse into a single device,
  which loses per-unit identity and history.
- **Friendly entity names.** Plain labels ("Office Light") instead of the vendor's encoded ones.

### Running on our units, open upstream as #16–#19

- **Climate state every 60 s, not every 300 s** (#16). The sensor task refreshes its own
  snapshot every second, the SCD41 converts about every six seconds, and the web socket serves
  those values at 1 s — so the five-minute MQTT publish was discarding almost everything the
  unit had. Ten minutes of open windows reached Home Assistant as two points on the 5-minute
  marks, while the unit's own dashboard showed the whole curve.
- **Light level every 60 s, not every 2 s** (#19). Home Assistant records a row per change and
  the raw ADC reading moves constantly: one unit was writing roughly 36,000 recorder rows a
  day, five times the entire climate load.
- **The light discovery payload is built by its own serializer** (#17). It was going through
  the generic sensor serializer, which reads `device_class` and `state_class` past the end of
  the light struct. The payload stays valid JSON but carries garbage class names, Home
  Assistant rejects the config, and the Light entity sits *unavailable* while the unit
  publishes perfectly normally — which looks like a dead sensor and is not.
- **CO published once per cycle, not twice** (#18). A duplicated block; identical payload to
  the same retained topic, so the second message was pure waste.

### Local to this fork, not sent upstream

- `device_class`/`state_class` on the climate sensors, so Home Assistant's area cards group
  and graph them.
- **CO diagnostics**: the raw ADC count, the per-batch maximum and the maximum held since boot
  are published, so the CO question below can be investigated from Home Assistant instead of a
  serial console.
- **Per-room LD2410 presence tuning.** The radar's gate thresholds live in the module, not in
  this image, and the OTA handler factory-resets them — so the tuning is snapshotted to JSON
  and re-applied after every flash. If you have tuned your gates, a firmware update silently
  wipes that work.
- **A 60 s publish cadence on both clocks** (climate and light), so a room's whole snapshot
  lands in one cycle instead of drifting apart.

## The CO sensors do not work

Both ClimateSense-equipped units have reported nothing but **0** for CO, ever, and we have not
been able to make them report anything else. What we can say:

- `adc2_get_raw()` returns `ESP_OK`, but every conversion is exactly **0 counts** — including
  the maximum over ~450 reads within a batch, and the maximum held since boot, which covers the
  window *before* `esp_wifi_start()`. So it is not the familiar ADC2/Wi-Fi arbitration failure
  (that returns an error), and it is not a transient.
- Everything else on the same boards is sane. SCD40 CO2, SGP40 VOC and MPM10 particulate all
  report plausible values, and PM2.5 goes from 2 to 52 µg/m³ within a minute of a woodstove in
  the room being reloaded — while CO stays at exactly 0 through the same event.
- [brendanhoran/roomsense-iq-esphome](https://github.com/brendanhoran/roomsense-iq-esphome)
  deliberately does not implement CO at all, noting that it is "wired to ADC2/GPIO20, unreadable
  while Wi-Fi is on for the ESP32-S3". Our zeros predate Wi-Fi coming up, so that may not be the
  whole story, but it points the same way.
- The vendor publishes no measurement range or accuracy for CO, unlike CO2, VOC and PM. The
  firmware maps counts to ppm against a hardcoded 30-count baseline and only alarms above
  20 ppm, while the vendor's own "too high" guideline is 9 ppm — so even a working cell would
  read 0 until roughly 19 ppm, which is inside the band the vendor calls unhealthy.

**Treat CO as unavailable on this hardware as shipped.** If you need CO protection, use a
dedicated CO alarm. Do not rely on this sensor, or on this firmware's CO entity, for safety.

## Visualising the radar

[**roomsense-viz**](https://gitlab.com/gabeguz/roomsense-viz) — a companion Go binary (Go 1.26,
one file, no configuration) that finds the units on the LAN by itself and serves a browser view
of what the LD2410 is actually seeing: a scrolling waterfall of its one-dimensional range
profile, nine 0.75 m gates with moving and static energy drawn separately, the current profile,
and the nearest reported target.

It exists because the vendor's dashboard throws the radar's data away and keeps its threshold
arrays in a cache that reads zero until somebody drags a slider. `roomsense-viz` samples each
unit at 1 s straight from its websocket and also exposes the same data as JSON and
server-sent events, which is how the occupancy behaviour here gets tuned and checked.

## Licence

The RoomSense IQ firmware, enclosure, schematic and Home Assistant dashboard files in this
repository are dedicated to the public domain under [CC0 1.0 Universal](LICENSE).

Third-party code keeps its own licence:

- `home assistant dashboard source code/custom_components/pyscript/` is a copy of
  [pyscript](https://github.com/custom-components/pyscript), licensed under the Apache License
  2.0.
- `firmware/components/scd4x`, `sht30`, `sgp40` and `mpm10` are sensor drivers adapted from
  [esp-idf-lib](https://github.com/UncleRus/esp-idf-lib) and Sensirion, licensed under the BSD
  3-Clause License; each folder includes its LICENSE file.
- `firmware/esp-idf-lib` is a git submodule of
  [esp-idf-lib](https://github.com/UncleRus/esp-idf-lib); each component there carries its own
  licence.
