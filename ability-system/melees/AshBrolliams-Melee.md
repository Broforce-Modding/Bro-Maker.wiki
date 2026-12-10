> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Ash Brolliams
- **Preset for JSON:** `"AshBrolliams"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "AshBrolliams"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "AshBrolliams",
    "chainsawSpin": "sounds/my_chainsaw_spin.wav",
    "chainsawWindDown": "sounds/my_chainsaw_wind.wav"
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `animationFrameCount`, `jumpingAnimationColumn`, `restartFrame`, `attackOnFollowUpFrames`, `meleeHitSounds`, `missSounds` and `meleeHitTerrainSounds`, which this preset never reads. `jumpingAnimationRow` is only used for a jumping chainsaw. `hitFrameCounterDelay` only pauses the chainsaw on the ground, and it pauses it on both `loopStartFrame` and `hitFrame`. `knockbackX` and `knockbackY` only apply to the extra jumping hit, which always deals `Melee` damage. Only the chainsaw's own hit on `hitFrame`, standing or jumping, uses `damageType`, `hitRangeX`, `hitRangeY`, `hitOffsetX` and `hitOffsetY`, and that hit doesn't push anything. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `chainsawSpin` | string | sourced from bro | Looping chainsaw sound that plays while the melee runs. |
| `chainsawWindDown` | string | sourced from bro | Played once when the chainsaw melee ends or is canceled, or when the bro gets in a vehicle. |
| `doodadDamage` | int | 3 | Damage dealt to doodads by each chainsaw tick. |
| `terrainReachOffset` | int | 8 | Extra reach added to the terrain raycast on each chainsaw damage tick. |
| `kickDoorRange` | float | 25 | Door kick range while the chainsaw is running. |
| `hitSoundVolume` | float | 0.5 | Volume of `alternateMeleeHitSounds` when the extra jumping hit strikes a unit. Terrain hits play them at 0.3. |
| `loopStartFrame` | int | 4 | First frame of the chainsaw hold loop, which runs through `hitFrame`. A jumping chainsaw also tries its extra hit from this frame on until it connects or lands. |
| `maxLoopCount` | int | 4 | The animation loops back to `loopStartFrame` one more time than this after the last melee press, then continues from the frame before `endFrame`. |
| `jumpingHitFrameCounterDelay` | float | 0.166 | Extra time subtracted from the frame counter on `hitFrame` during a jumping melee. |
| `jumpingHitRange` | float | 12 | Horizontal reach of the jumping chainsaw's hit box, which reaches twice as far vertically and is centered this far ahead of the bro. |
| `jumpingHitOffsetY` | float | -4 | Vertical offset from the bro to the center of the jumping hit box. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 24 |
| `animationRow` | 9 |
| `jumpingAnimationRow` | 10 |
| `hitFrame` | 5 |
| `endFrame` | 8 |
| `hitFrameCounterDelay` | 0.0334 |
| `damage` | 4 |
| `damageType` | `"ChainsawImpale"` |
| `hitRangeX` | 22 |
| `hitRangeY` | 16 |
| `hitOffsetX` | 8 |
| `hitOffsetY` | 0 |
| `knockbackX` | 250 |
| `knockbackY` | 250 |
