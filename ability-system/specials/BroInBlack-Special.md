> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro In Black
- **Preset for JSON:** `"BroInBlack"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroInBlack"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroInBlack",
    "specialSoundVolume": 0.5
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds` and `attackSounds`, which this preset never plays. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `specialSoundVolume` | float | 0.3 | Volume of the neuralizer activation sound. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
