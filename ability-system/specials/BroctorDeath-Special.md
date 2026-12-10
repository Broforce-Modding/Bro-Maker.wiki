> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Broctor Death
- **Preset for JSON:** `"BroctorDeath"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroctorDeath"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroctorDeath",
    "dashSpeed": 300,
    "dashDuration": 0.4,
    "impaleDamage": 8
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `triggerFrame`, `deactivateGun` and `frameRate`, which have no effect on the dash, and `throwSounds` and `attackSounds`, which it never plays. `blockMovement` only has an effect before the dash starts. These fields are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `dashSpeed` | float | 240 | Horizontal speed during the dash. |
| `dashDuration` | float | 0.5 | How long the dash lasts in seconds. |
| `dashCooldown` | float | 0.55 | Minimum seconds from the start of one dash to the start of the next. |
| `specialSoundVolume` | float | 0.7 | Volume of the sound played when the dash starts. |
| `deflectRange` | float | 16 | Radius within which incoming projectiles are deflected during the dash. |
| `terrainDamage` | int | 3 | Damage dealt to terrain per dash tick. |
| `impaleDamage` | float | 5 | Damage dealt to each impaled unit when the dash ends and lets it go. |
| `sliceVolume` | float | 0.7 | Volume of `special2Sounds` when the dash ends with at least one unit impaled. The sound plays at twice this value. |
| `special2Sounds` | string[] | sourced from bro | Sound played when the dash ends with at least one unit impaled. |
| `chimneyFlipFrames` | int | 11 | Number of frames in the chimney flip that ends the dash. |
| `dashGunColumn` | int | 11 | Gun sprite sheet column the gun uses during the dash. |
| `dashGunRow` | int | 0 | Gun sprite sheet row the gun uses during the dash. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 1 |
| `animationColumn` | 23 |
| `animationFrameCount` | 2 |
