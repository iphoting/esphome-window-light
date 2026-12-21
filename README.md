# ESPHome Window Light Sensors

Window illuminance sensors for Home Assistant, built on an M5Stack AtomS3 Lite with a Unit DLight (BH1750) on the Grove port. Each node also runs an ESPHome Bluetooth proxy.

| Device | Location |
|--------|----------|
| `lr-window-light.yaml` | Living Room window |
| `mb-window-light.yaml` | Master Bedroom window |

Shared configuration lives in `common/atoms3-window-light.yaml`; per-device files only set substitutions.

## Quick start

```bash
pip install -r requirements.txt
cp secrets.yaml.example secrets.yaml   # fill in real values
esphome run lr-window-light.yaml
```

See [CLAUDE.md](CLAUDE.md) for wiring, layout and conventions.
