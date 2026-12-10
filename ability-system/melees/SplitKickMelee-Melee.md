> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Time Bro
- **Preset for JSON:** `"SplitKickMelee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "SplitKickMelee"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "SplitKickMelee",
    "splitKickRow": 10,
    "jumpingFallingRow": 11
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `animationFrameCount`, `jumpingAnimationRow`, `jumpingAnimationColumn`, `meleeHitSounds`, `missSounds` and `meleeHitTerrainSounds`, which this preset never reads. `hitFrameCounterDelay` only applies on `hitFrame` of a jumping melee while the bro is in the air. The kick pushes with `knockbackX` plus the bro's horizontal speed. On a jumping kick made while falling that isn't a split kick, `knockbackY` pushes the target down instead of up. If your bro's `characterPreset` is `"TimeBro"`, `"BroniversalSoldier"` or `"VanDammeBro"`, the game works out the kick force itself and `knockbackX` has no effect. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `splitKickRow` | int | 10 | Sprite sheet row used during the split kick. That's the kick done while nearly standing still (horizontal speed under 30), and it also hits behind the bro. |
| `jumpingFallingRow` | int | 11 | Sprite sheet row used during a jumping kick that isn't a split kick, once the bro starts falling (`yI` of 0 or less). |
| `splitKickHitOffsetX` | float | 11 | X offset from the owner for the backward hit of the split kick. |
| `alternateMeleeMissSounds` | string[] | sourced from bro | Sounds played once per swing when the kick hits nothing. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 24 |
| `frameRate` | 0.025 |
| `hitFrame` | 5 |
| `restartFrame` | 5 |
| `endFrame` | 8 |
| `hitFrameCounterDelay` | 0.066 |
| `attackOnFollowUpFrames` | true |
| `damage` | 5 |
| `damageType` | `"Melee"` |
| `hitRangeX` | 3 |
| `hitRangeY` | 9 |
| `hitOffsetX` | 7 |
| `hitOffsetY` | 0 |
| `knockbackX` | 350 |
| `knockbackY` | 250 |
