> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Mr. Anderbro
- **Preset for JSON:** `"MrAnderbro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "MrAnderbro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "MrAnderbro",
    "invulnerableOnUse": 0.4
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds`, `attackSounds` and `specialAttackSounds`, which this preset never plays. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `invulnerableOnUse` | float | 0.2 | Seconds of invulnerability granted on each use. |
| `zoneGunColumn` | int | 0 | Sprite sheet column for the gun sprite while the return zone is active and the gun is idle. |
| `zoneGunRow` | int | 3 | Gun sprite row shown while the return zone is active and the gun is idle. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 1 |
| `animationColumn` | 16 |
| `animationFrameCount` | 5 |
| `triggerFrame` | 2 |
| `frameRate` | 0.0334 |
