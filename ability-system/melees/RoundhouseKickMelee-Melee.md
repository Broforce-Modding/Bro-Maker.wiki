> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brodell Walker
- **Preset for JSON:** `"RoundhouseKickMelee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "RoundhouseKickMelee"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "RoundhouseKickMelee",
    "alternateMeleeMissSounds": ["path/to/miss.wav"],
    "animationColumn": 24
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `animationFrameCount`, `jumpingAnimationColumn`, `attackOnFollowUpFrames`, `meleeHitSounds`, `missSounds` and `meleeHitTerrainSounds`, which this preset never reads. `hitFrameCounterDelay` only applies on frame 6 of a jumping melee while the bro is in the air. The kick pushes with `knockbackX` plus the bro's rightward speed, so a kick while moving left is weaker. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeMissSounds` | string[] | sourced from bro | Sounds played once per swing when the kick hits nothing. |
| `hitEndFrame` | int | 4 | Exclusive end of the grounded hit-detection window that starts at `hitFrame`. |
| `jumpingHitFrame` | int | 4 | First hit-detection frame of a jumping melee. |
| `jumpingHitEndFrame` | int | 6 | Exclusive end of the jumping hit-detection window. |
| `pauseFrameRate` | float | 0.125 | Seconds per frame during the wind-up pause. |
| `kickFrameRate` | float | 0.05 | Seconds per frame while the kick extends. |
| `recoveryFrameRate` | float | 0.075 | Seconds per frame on frame 5, after the kick. Later frames run at `frameRate`. |

## Animation defaults

Frames 0 to 2 also run at `frameRate`.

| Field | Default |
|-------|---------|
| `animationRow` | 10 |
| `jumpingAnimationRow` | 9 |
| `animationColumn` | 24 |
| `frameRate` | 0.025 |
| `hitFrame` | 2 |
| `hitFrameCounterDelay` | 0.066 |
| `restartFrame` | 6 |
| `endFrame` | 8 |
| `damage` | 5 |
| `damageType` | `"Melee"` |
| `hitRangeX` | 3 |
| `hitRangeY` | 9 |
| `hitOffsetX` | 6 |
| `hitOffsetY` | 0 |
| `knockbackX` | 350 |
| `knockbackY` | 460 |
