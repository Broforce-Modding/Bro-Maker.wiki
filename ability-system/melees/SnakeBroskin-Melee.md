> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Snake Broskin
- **Preset for JSON:** `"SnakeBroskin"`

## JSON

Just the preset name, with every field at its default:

```json
{
  "melee": {
    "preset": "SnakeBroskin"
  }
}
```

With damage and knockback overridden:

```json
{
  "melee": {
    "preset": "SnakeBroskin",
    "damage": 7,
    "knockbackX": 500
  }
}
```

## Fields

You can set [[all common ability options|Common-Ability-Options]] on this preset except `hitFrameCounterDelay`, `attackOnFollowUpFrames`, `jumpingAnimationRow`, `jumpingAnimationColumn`, `meleeHitSounds` and `meleeHitTerrainSounds`, which it never reads, and it adds no fields of its own.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 24 |
| `animationRow` | 10 |
| `animationFrameCount` | 9 |
| `frameRate` | 0.025 |
| `hitFrame` | 3 |
| `restartFrame` | 4 |
| `endFrame` | 8 |
| `damage` | 5 |
| `damageType` | `"Melee"` |
| `hitRangeX` | 12 |
| `hitRangeY` | 16 |
| `hitOffsetX` | 15 |
| `hitOffsetY` | 10 |
| `knockbackX` | 450 |
| `knockbackY` | 220 |
| `terrainDamage` | 2 |
