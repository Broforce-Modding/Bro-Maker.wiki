> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brode
- **Preset for JSON:** `"TheBrode"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "TheBrode"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "TheBrode",
    "palmDamage": 5,
    "dashSpeed": 400,
    "maxHoldFrames": 15
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `instantUse` and `deactivateGun`, which have no effect because the special always plays its animation with the gun hidden. The preset never plays `throwSounds` or `attackSounds` either. The strike draws one column fewer than `animationFrameCount`. `blockMovement` doesn't stop the strike's lunge, because `blockMovement` zeroes the bro's speed first and the special then sets it from `dashSpeed`. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `palmDamage` | int | 3 | Damage dealt per palm strike hit. |
| `palmXRange` | float | 8 | Horizontal hit radius of the palm strike, in world units. The strike hits one enemy. |
| `palmYRange` | float | 8 | Vertical hit radius of the palm strike, in world units. The strike hits one enemy. |
| `palmXOffset` | float | 8 | Horizontal offset from the bro's position to the palm strike origin. |
| `palmYOffset` | float | 13 | Vertical offset from the bro's position to the palm strike origin. |
| `palmXI` | float | 480 | Horizontal knockback impulse applied to struck enemies. |
| `palmYI` | float | 220 | Vertical knockback impulse applied to struck enemies. |
| `specialSoundVolume` | float | 0.7 | Playback volume of the `specialAttackSounds` played on the press and the `special3Sounds` played on a hit. |
| `hitShakeAmount` | float | 0.6 | Camera shake magnitude on a successful palm hit. |
| `hitShakeSpeed` | float | 3 | Speed of the camera shake on a successful palm hit. How long the shake lasts depends on `hitShakeAmount`. |
| `dashSpeed` | float | 300 | Horizontal speed applied to the bro during the dash frames of the strike. |
| `failCooldown` | float | 1.5 | Cooldown in seconds after a failed strike before the special can be used again. |
| `maxHoldFrames` | int | 10 | While the palm waits to connect, the hold adds up to `maxHoldFrames - 1` frames to the animation. If it still misses, `failCooldown` starts. |
| `cooldownSpeedMultiplier` | float | 0.5 | Movement speed multiplier applied to the bro during the post-miss cooldown. |
| `special3Sounds` | string[] | sourced from bro | Sound played on a successful palm hit. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 7 |
| `animationColumn` | 25 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 3 |
