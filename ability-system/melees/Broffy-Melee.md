> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Broffy
- **Preset for JSON:** `"Broffy"`

## JSON

Just the preset name, so every field takes its default:

```json
{
  "melee": {
    "preset": "Broffy"
  }
}
```

With a few fields overridden:

```json
{
  "melee": {
    "preset": "Broffy",
    "damage": 6,
    "jumpingAnimationRow": 10,
    "jumpingAnimationColumn": 18
  }
}
```

## Fields

You can set [[all common ability options|Common-Ability-Options]] on this preset except `knockbackX`, `knockbackY` and `alternateMeleeHitSounds`, which have no effect. A standing or jumping hit doesn't push anything. A dashing hit uses `dashLaunchX` and `dashLaunchY` instead, and it always deals `Melee` damage whatever `damageType` is set to. A dashing melee uses `dashHitFrame` and `dashEndFrame` in place of `hitFrame` and `endFrame`. `animationFrameCount` only applies to a standing melee. Fields unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `jumpingAnimationFrameCount` | int | 10 | Number of sprite sheet columns the jumping and dashing melee step through from `jumpingAnimationColumn`. They hold the last one until `endFrame` or `dashEndFrame` ends the melee. |
| `dashHitFrame` | int | 5 | Frame on which hit detection fires during a dashing melee. |
| `dashEndFrame` | int | 9 | Frame on which the dashing melee animation ends. |
| `dashLaunchX` | float | 300 | Horizontal launch force applied to units hit by the dashing melee. |
| `dashLaunchY` | float | 240 | Vertical launch force applied to units hit by the dashing melee. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 1 |
| `animationColumn` | 25 |
| `animationFrameCount` | 7 |
| `jumpingAnimationRow` | 6 |
| `jumpingAnimationColumn` | 17 |
| `hitFrame` | 3 |
| `endFrame` | 6 |
| `hitFrameCounterDelay` | 0.066 |
| `damage` | 4 |
| `damageType` | `"SilencedBullet"` |
| `hitRangeX` | 14 |
| `hitRangeY` | 24 |
| `hitOffsetX` | 8 |
| `hitOffsetY` | 8 |
