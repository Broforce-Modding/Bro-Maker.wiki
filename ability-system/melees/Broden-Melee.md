> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Broden
- **Preset for JSON:** `"Broden"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Broden"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Broden",
    "damage": 10,
    "knockbackY": 800
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `jumpingAnimationRow`, `jumpingAnimationColumn`, `attackOnFollowUpFrames`, `meleeHitSounds`, `missSounds` and `meleeHitTerrainSounds`, which this preset never reads. `terrainDamage` has no effect either, because its terrain check only runs after the same check with `uppercutTerrainDamage` has missed. The `hitFrameCounterDelay` pause happens on `hitEndFrame`, and `knockbackX` and `knockbackY` are added to the bro's own speed. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeMissSounds` | string[] | sourced from bro | Played once per swing, from frame 2, while the uppercut hasn't hit anything yet. |
| `hitEndFrame` | int | 7 | Hit detection runs from `hitFrame` up to, but not including, this frame. |
| `uppercutTerrainDamage` | int | 10 | Terrain damage dealt when the uppercut hits a wall instead of a unit. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `animationColumn` | 22 |
| `animationFrameCount` | 10 |
| `frameRate` | 0.033 |
| `hitFrame` | 5 |
| `hitFrameCounterDelay` | 0.066 |
| `restartFrame` | 4 |
| `endFrame` | 9 |
| `damage` | 8 |
| `damageType` | `"Melee"` |
| `hitRangeX` | 9 |
| `hitRangeY` | 9 |
| `hitOffsetX` | 8 |
| `hitOffsetY` | 16 |
| `knockbackX` | 80 |
| `knockbackY` | 700 |
