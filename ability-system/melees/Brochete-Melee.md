> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brochete
- **Preset for JSON:** `"Brochete"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Brochete"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Brochete",
    "damage": 6
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `hitRangeX`, `hitRangeY`, `hitOffsetX`, `hitOffsetY`, `knockbackX`, `knockbackY`, `hitFrameCounterDelay`, `jumpingAnimationRow`, `jumpingAnimationColumn`, `attackOnFollowUpFrames`, `meleeHitSounds` and `meleeHitTerrainSounds`, which this preset never reads. The only unit it damages is the one the game picked when you pressed melee, and the hit doesn't knock it back. `damage` and `damageType` only apply to a target that can be disemboweled. Any other target takes 4 `Melee` damage on each frame from `hitFrame` through `endFrame` while it stays picked. The block in front of your bro takes `terrainDamage` on each of those frames, whether a unit is picked or not. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeHitSounds2` | string[] | sourced from bro | Played with the viscera effect when the target can be disemboweled. It plays on `hitFrame`, or on frame 4 if `hitFrame` is below 4. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 25 |
| `animationRow` | 9 |
| `animationFrameCount` | 8 |
| `hitFrame` | 4 |
| `restartFrame` | 4 |
| `endFrame` | 7 |
| `damage` | 25 |
| `damageType` | `"Disembowel"` |
| `terrainDamage` | 2 |
