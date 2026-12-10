> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** B.A. Broracus
- **Preset for JSON:** `"BaBroracus"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "BaBroracus"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "BaBroracus",
    "damage": 8,
    "knockbackX": 300
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `jumpingAnimationColumn`, `attackOnFollowUpFrames`, `meleeHitSounds` and `meleeHitTerrainSounds`, which this preset never reads. `terrainDamage` has no effect either, since a terrain hit always deals 5 damage. `jumpingAnimationRow` is only used for a jumping melee. If your bro's `characterPreset` is `"BaBroracus"`, a thrown mook flies at B.A. Broracus's own speed, so `thrownMookXMultiplier` and `thrownMookYMultiplier` do nothing. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `doodadRange` | float | 6 | Reach of the headbutt's doodad damage from its center, horizontally and vertically. |
| `kickDoorRange` | float | 25 | Door kick range for the punch. |
| `hitSoundVolume` | float | 0.5 | Volume of the alternate melee hit sound. |
| `missSoundVolume` | float | 0.15 | Volume of the miss sound. |
| `thrownMookXMultiplier` | float | 1.5 | Multiplier applied to a thrown mook's horizontal velocity while not performance enhanced. |
| `thrownMookYMultiplier` | float | 1.2 | Multiplier applied to a thrown mook's vertical velocity while not performance enhanced. |

## Animation defaults

| Field | Default |
|-------|---------|
| `restartFrame` | 12 |
| `animationColumn` | 25 |
| `animationRow` | 9 |
| `animationFrameCount` | 9 |
| `hitFrame` | 4 |
| `endFrame` | 7 |
| `hitFrameCounterDelay` | 0.0668 |
| `jumpingAnimationRow` | 10 |
| `damage` | 6 |
| `knockbackX` | 250 |
| `knockbackY` | 250 |
| `hitRangeX` | 19 |
| `hitRangeY` | 12 |
| `hitOffsetX` | 7 |
| `hitOffsetY` | 12 |
| `damageType` | `"Melee"` |
