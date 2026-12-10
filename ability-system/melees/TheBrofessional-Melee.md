> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brofessional
- **Preset for JSON:** `"TheBrofessional"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "TheBrofessional"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "TheBrofessional",
    "teleportRow": 7,
    "teleportInColumn": 23,
    "teleportOutColumn": 27,
    "maxTeleportHoldFrames": 20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `restartFrame`, `hitFrameCounterDelay`, `attackOnFollowUpFrames`, `jumpingAnimationRow`, `jumpingAnimationColumn` and `meleeHitTerrainSounds`, which this preset never reads. The stab doesn't apply knockback, so `knockbackX` and `knockbackY` only set the speed it gives a unit, and most units only move from that when the stab kills them. When a mook that can be assassinated is killed on the ground with `"SilencedBullet"` damage, it drops in place and `knockbackX` only sets which way it faces. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `teleportRow` | int | 7 | Sprite sheet row of the teleport-in and teleport-out animations. |
| `teleportInColumn` | int | 23 | Starting column of the teleport-in animation. |
| `teleportOutColumn` | int | 27 | Column the teleport-out animation starts at and counts down from, one column left per frame. |
| `maxTeleportHoldFrames` | int | 30 | Maximum number of frames that holding melee can delay the teleport on its last wind-up frame. |
| `teleportInFrameCount` | int | 9 | Caps the teleport-in animation's column offset at this value minus 1. The teleport always happens on frame 9, so values of 9 or more have no effect. |
| `teleportOutFrameCount` | int | 7 | Caps the teleport-out animation's column offset at this value minus 1. The teleport-out lasts 4 frames, so values of 4 or more have no effect. |
| `jumpingHitFrame` | int | 1 | Frame the stab lands on while airborne, replacing `hitFrame`. |
| `teleportOutFrameRate` | float | 0.033 | Seconds per frame of the teleport-out animation and of the first stab frame after a teleport to an enemy. |
| `knifeEarlyFrameRate` | float | 0.025 | Seconds per frame for the opening frames of the stab animation. |
| `knifeLateFrameRate` | float | 0.033 | Seconds per frame for the remaining frames of the stab animation. |
| `attack2Sounds` | string[] | sourced from bro | Sounds played when the teleport starts. |
| `attack3Sounds` | string[] | sourced from bro | Sounds played when the bro reappears after teleporting. |

## Animation defaults

`frameRate` times the teleport-in. The stab itself uses `knifeEarlyFrameRate` and `knifeLateFrameRate`, and the teleport-out uses `teleportOutFrameRate`.

| Field | Default |
|-------|---------|
| `animationRow` | 1 |
| `animationColumn` | 21 |
| `animationFrameCount` | 11 |
| `frameRate` | 0.025 |
| `damage` | 8 |
| `damageType` | `"SilencedBullet"` |
| `hitRangeX` | 24 |
| `hitRangeY` | 24 |
| `hitOffsetX` | 8 |
| `hitOffsetY` | 8 |
| `knockbackX` | 200 |
| `knockbackY` | 0 |
| `terrainDamage` | 2 |
| `hitFrame` | 4 |
| `restartFrame` | 3 |
| `endFrame` | 10 |
