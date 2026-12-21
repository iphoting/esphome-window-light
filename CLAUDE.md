# ESPHome Window Light Sensors

ESPHome configurations for window illuminance sensors built on M5Stack AtomS3 Lite + Unit DLight (BH1750), each also acting as a Home Assistant Bluetooth proxy. They replace the old ESPresense nodes in the same windows, so the proxy keeps their BLE coverage (Bermuda / HA Bluetooth).

## Hardware

- **MCU:** M5Stack AtomS3 Lite (ESP32-S3, 8 MB flash, **no PSRAM**, esp-idf framework)
- **Light sensor:** M5Stack Unit DLight (BH1750, I²C address `0x23`)
- **Status LED:** WS2812 on GPIO35 · **User button:** GPIO41 (active low)

### Wiring (Grove HY2.0-4P → Unit DLight)

| Grove pin | Signal | GPIO |
|-----------|--------|------|
| Yellow | SDA | GPIO2 |
| White  | SCL | GPIO1 |
| Red    | 5 V | — |
| Black  | GND | — |

I²C runs at 50 kHz for margin on Grove cables up to ~1 m.

## Layout

Thin per-device files plus one shared package:

- `<room>-window-light.yaml`: one-line comment, `substitutions:` (`name`, `friendly_name`, `room`), and `packages: window_light: !include common/atoms3-window-light.yaml`.
- `common/atoms3-window-light.yaml`: everything else. Its header lists the expected substitutions and the secrets it uses. Change behaviour here, not in the per-device files.

## Room-to-file mapping

| File | Device name | Location |
|------|-------------|----------|
| `lr-window-light.yaml` | lr-window-light | Living Room window |
| `mb-window-light.yaml` | mb-window-light | Master Bedroom window |

## Illuminance filtering

The BH1750 is read every 15 s and published through a `median` filter (window 4, send every 2, first at 1), so HA gets a value about every 30 s. That smooths passing shadows without hiding a real change in sun. Downstream consumers (curtain shading, auto lights) should still apply their own hysteresis.

## Secrets setup

```bash
cp secrets.yaml.example secrets.yaml
# Edit secrets.yaml with your real values
# Generate a fresh encryption_key:
esphome generate-key
```

`secrets.yaml` is excluded from git. Never commit it. See `secrets.yaml.example` for required keys.

## Common ESPHome commands

```bash
# Validate config only
esphome config lr-window-light.yaml

# Compile only
esphome compile lr-window-light.yaml

# Compile and flash over USB (first time)
esphome upload lr-window-light.yaml

# Flash over WiFi (OTA)
esphome upload --device <ip-or-hostname> lr-window-light.yaml

# Stream logs
esphome logs lr-window-light.yaml

# Flash all units (OTA)
for f in *-window-light.yaml; do esphome upload "$f"; done
```

CI (`.github/workflows/esphome-config.yml`) runs `esphome config` on every `*-window-light.yaml` with a dummy `secrets.yaml`.

## Adding a new window sensor

1. Copy an existing device file: `cp lr-window-light.yaml br2-window-light.yaml`
2. Change the substitutions at the top:
   ```yaml
   substitutions:
     name: br2-window-light
     friendly_name: BR2 Window Light
     room: BR2
   ```
3. Each device should have its own `encryption_key` if you split secrets per device.
