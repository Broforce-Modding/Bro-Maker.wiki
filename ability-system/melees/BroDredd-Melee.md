> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Dredd
- **Preset for JSON:** `"BroDredd"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "BroDredd"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "BroDredd",
    "damage": 2,
    "shockLoopCount": 8
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `animationFrameCount`, `jumpingAnimationColumn`, `attackOnFollowUpFrames`, `meleeHitSounds`, `missSounds` and `meleeHitTerrainSounds`, which this preset never reads. The taser shocks on every odd frame from `hitFrame` on. Reaching `endFrame` doesn't end the melee, it loops the animation back to `shockLoopFrame`. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `counterDelayEndFrame` | int | 5 | The `hitFrameCounterDelay` pause applies from `hitFrame` up to, but not including, this frame. |
| `shockLoopFrame` | int | 5 | Frame the animation loops back to each time it reaches `endFrame`. |
| `shockLoopCount` | int | 5 | The melee ends once it has looped back to `shockLoopFrame` more than this many times. |
| `dashRowSwitchFrame` | int | 5 | Frame after which a dashing taser melee switches from `jumpingAnimationRow` back to `animationRow`. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 25 |
| `frameRate` | 0.025 |
| `jumpingAnimationRow` | 10 |
| `damage` | 1 |
| `damageType` | `"Shock"` |
| `hitRangeX` | 13 |
| `hitRangeY` | 24 |
| `hitOffsetX` | 4 |
| `hitOffsetY` | 8 |
| `knockbackX` | 0 |
| `knockbackY` | 0 |
| `hitFrame` | 3 |
| `restartFrame` | 2 |
| `endFrame` | 7 |
| `hitFrameCounterDelay` | 0.033 |
