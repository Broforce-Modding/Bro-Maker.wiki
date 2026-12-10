> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brobocop
- **Preset for JSON:** `"Brobocop"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Brobocop"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Brobocop",
    "damage": 6,
    "kickDoorRange": 32
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `knockbackX`, `knockbackY`, `hitRangeY`, `jumpingAnimationColumn`, `attackOnFollowUpFrames`, `meleeHitSounds` and `meleeHitTerrainSounds`, which this preset never reads. A hit pushes the target with the bro's own velocity. The stab hits the first unit within `hitRangeX`, horizontally and vertically, of a point `hitRangeX` plus `hitOffsetX` ahead of the bro, so raising `hitRangeX` also moves that point forward. `jumpingAnimationRow` is only used for a jumping melee. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `doodadDamage` | int | 3 | Damage dealt to doodads by the punch. |
| `doodadRange` | float | 6 | Reach of the punch's doodad damage from its center, horizontally and vertically. |
| `kickDoorRange` | float | 24 | Range within which the punch kicks doors open. |
| `counterDelayFrame` | int | 3 | Frame on which `hitFrameCounterDelay` is subtracted from the frame counter. |
| `hitSoundVolume` | float | 0.5 | Volume of the hit sound. |
| `missSoundVolume` | float | 0.3 | Volume of the miss sound. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 25 |
| `animationFrameCount` | 9 |
| `jumpingAnimationRow` | 10 |
| `hitFrame` | 4 |
| `restartFrame` | 4 |
| `endFrame` | 7 |
| `hitFrameCounterDelay` | 0.0334 |
| `damage` | 4 |
| `damageType` | `"SilencedBullet"` |
| `hitRangeX` | 6 |
| `hitOffsetX` | 7 |
| `hitOffsetY` | 8 |
