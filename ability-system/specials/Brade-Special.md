> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brade
- **Preset for JSON:** `"Brade"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brade"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brade",
    "dashSpeed": 300,
    "dashDuration": 0.4
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `triggerFrame` and `deactivateGun`, which have no effect on the dash, and `throwSounds`, which it never plays. `blockMovement` only has an effect before the dash starts. These fields are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `dashSpeed` | float | 240 | Horizontal speed during the dash. |
| `dashDuration` | float | 0.5 | How long the dash lasts in seconds. |
| `dashCooldown` | float | 0.55 | Minimum seconds from the start of one dash to the start of the next. |
| `specialSoundVolume` | float | 0.7 | Volume of the sound played when the dash starts. |
| `dashDamage` | int | 5 | Melee damage dealt to units hit during the dash. |
| `deflectRange` | float | 16 | Radius within which incoming projectiles are deflected during the dash. |
| `hitRange` | float | 10 | Radius of the check for units hit on each dash tick. |
| `terrainDamageRange` | float | 24 | Diameter of the terrain damaged each dash tick, in world units. |
| `terrainDamage` | int | 3 | Damage dealt to terrain per dash tick. |
| `dashGunColumn` | int | 11 | First of the `dashGunFrameCount` gun sprite sheet columns the gun cycles through during the dash. |
| `dashGunRow` | int | 0 | Gun sprite sheet row the gun uses during the dash. |
| `dashGunFrameCount` | int | 8 | Number of frames in the gun sprite's dash cycle. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 1 |
| `animationColumn` | 23 |
| `animationFrameCount` | 2 |
| `frameRate` | 0.025 |
