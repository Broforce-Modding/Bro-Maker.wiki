> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brocketeer
- **Preset for JSON:** `"Brocketeer"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Brocketeer"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Brocketeer",
    "jetpackThrustForce": 250,
    "jetpackHitYBoost": 100,
    "damage": 12
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `jumpingAnimationRow`, `jumpingAnimationColumn`, `attackOnFollowUpFrames`, `meleeHitSounds` and `meleeHitTerrainSounds`, which this preset never reads. Follow-up hits always run on frames 4 and 5. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `jetpackThrustForce` | float | 200 | Horizontal blast force applied each frame while the jetpack punch is in flight. |
| `kickDoorRange` | float | 50 | Door kick range for the jetpack punch. |
| `jetpackHitYBoost` | float | 80 | Y velocity added to the bro on a jetpack punch hit or terrain hit. |
| `jetpackHitXBlast` | float | -90 | Horizontal blast speed set on the bro on a jetpack punch hit or terrain hit. A positive value pushes it forward and a negative one pushes it back. |
| `hangFrame` | int | 5 | Frame the punch animation hangs on for extra time. |
| `hangFrameCounterDelay` | float | 0.1002 | Extra time subtracted from the frame counter on `hangFrame`. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 25 |
| `animationFrameCount` | 9 |
| `hitFrame` | 3 |
| `hitFrameCounterDelay` | 0.0334 |
| `restartFrame` | 4 |
| `endFrame` | 7 |
| `damageType` | `"Melee"` |
| `damage` | 10 |
| `knockbackX` | 600 |
| `knockbackY` | 250 |
| `hitRangeX` | 6 |
| `hitRangeY` | 12 |
| `hitOffsetX` | 13 |
| `hitOffsetY` | 8 |
| `terrainDamage` | 10 |
