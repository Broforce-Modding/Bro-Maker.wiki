> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Casey Broback
- **Preset for JSON:** `"CaseyBroback"`

This melee does no damage to units by default. On `hitFrame` it deals `terrainDamage` to the block in front of your bro. It launches whatever it hits, and the launch direction flips after every hit check, hit or miss.

## JSON

Minimum config, with every field left at its default:

```json
{
  "melee": {
    "preset": "CaseyBroback"
  }
}
```

With a couple of fields overridden:

```json
{
  "melee": {
    "preset": "CaseyBroback",
    "startFrame": 2,
    "hitSoundPitch": 1.2
  }
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `alternateMeleeHitSounds`, which it never reads. Fields unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `startFrame` | int | 1 | Frame the swing is set to on each melee press, after a new swing has drawn frame 0, so the swing skips frames 1 to `startFrame`. |
| `fallSoundVolume` | float | 0.3 | Volume of the fall sound played on a mook the swing hits. |
| `hitSoundPitch` | float | 1.5 | Pitch of the melee hit sound. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 1 |
| `animationColumn` | 25 |
| `animationFrameCount` | 7 |
| `frameRate` | 0.025 |
| `jumpingAnimationRow` | 6 |
| `jumpingAnimationColumn` | 17 |
| `damage` | 0 |
| `damageType` | `"Melee"` |
| `hitRangeX` | 14 |
| `hitRangeY` | 24 |
| `hitOffsetX` | 8 |
| `hitOffsetY` | 8 |
| `knockbackX` | 150 |
| `knockbackY` | 750 |
| `hitFrame` | 3 |
| `restartFrame` | 3 |
| `endFrame` | 6 |
| `hitFrameCounterDelay` | 0.066 |
| `terrainDamage` | 2 |
