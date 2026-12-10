> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Max
- **Preset for JSON:** `"PunchMelee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "PunchMelee"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "PunchMelee",
    "damage": 6,
    "kickRange": 35,
    "hangFrame": 6
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `attackOnFollowUpFrames`, `jumpingAnimationRow`, `jumpingAnimationColumn`, `meleeHitSounds` and `meleeHitTerrainSounds`, which this preset never reads. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `kickRange` | float | 25 | Range of the door kick on each punch. |
| `hangFrame` | int | 5 | Frame the punch animation hangs on for extra time. |
| `hangFrameCounterDelay` | float | 0.1002 | Extra time subtracted from the frame counter on `hangFrame`. |
| `hitSoundVolume` | float | 0.5 | Volume of the alternate melee hit sound. |
| `missSoundVolume` | float | 0.15 | Volume of the miss sound. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationFrameCount` | 9 |
| `hitFrame` | 3 |
| `hitFrameCounterDelay` | 0.0334 |
| `restartFrame` | 4 |
| `endFrame` | 7 |
| `damage` | 4 |
| `damageType` | `"Melee"` |
| `knockbackX` | 250 |
| `knockbackY` | 250 |
| `hitRangeX` | 6 |
| `hitRangeY` | 12 |
| `hitOffsetX` | 13 |
| `hitOffsetY` | 8 |
| `terrainDamage` | 2 |
