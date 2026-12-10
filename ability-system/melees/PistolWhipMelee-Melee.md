> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Hard
- **Preset for JSON:** `"PistolWhipMelee"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "PistolWhipMelee"
  }
}
```

Overriding damage and knockback:

```json
{
  "melee": {
    "preset": "PistolWhipMelee",
    "damage": 6,
    "knockbackX": 200
  }
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `hitFrameCounterDelay`, `attackOnFollowUpFrames`, `jumpingAnimationRow`, `jumpingAnimationColumn`, `meleeHitSounds` and `meleeHitTerrainSounds`, which it never reads. It adds no fields beyond them.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 27 |
| `animationFrameCount` | 7 |
| `frameRate` | 0.025 |
| `damage` | 4 |
| `damageType` | `"Melee"` |
| `hitRangeX` | 8 |
| `hitRangeY` | 16 |
| `hitOffsetX` | 11 |
| `hitOffsetY` | 8 |
| `knockbackX` | 150 |
| `knockbackY` | 0 |
| `hitFrame` | 3 |
| `restartFrame` | 4 |
| `endFrame` | 4 |
| `terrainDamage` | 2 |
