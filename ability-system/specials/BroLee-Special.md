> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Lee
- **Preset for JSON:** `"BroLee"`

## JSON

This is the minimum configuration, and it uses all of the defaults:

```json
{
  "special": {
    "preset": "BroLee"
  }
}
```

With some of the fields overridden:

```json
{
  "special": {
    "preset": "BroLee",
    "maxHits": 10,
    "enemySwordDamage": 7,
    "targetRange": 80
  }
}
```

## Fields

Of the [[common ability options|Common-Ability-Options]], only `blockMovement`, `attackSounds` and `specialAttackSounds` do anything on this preset, and the strikes always hide the gun. `blockMovement` stops the strikes' own jumps, but it doesn't stop the forward strike's lunge or the homing toward the target. The fields below are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `maxHits` | int | 15 | Maximum number of strikes the combo chains before the special ends. The combo also ends on the first strike that doesn't hit a unit, even if that strike hits terrain or deflects a projectile. |
| `enemySwordDamage` | int | 5 | Damage each strike of the chain deals to a unit it hits. |
| `groundSwordDamage` | int | 5 | Damage each strike deals to the terrain block it hits. |
| `specialSoundVolume` | float | 0.7 | Volume of the special activation sound. |
| `special4SoundVolume` | float | 0.5 | Volume of the special intro vocal sound. |
| `attackSoundVolume` | float | 0.6 | Volume of the per-swing sword sounds and of `attack3Sounds`. |
| `sliceVolume` | float | -1 | Volume of the slice impact sound. A negative value takes BroLee's prefab value. |
| `wallHitVolume` | float | -1 | Volume of the terrain hit sound. A negative value takes BroLee's prefab value. |
| `special4Sounds` | string[] | sourced from bro | Intro vocal sound played when the special activates. |
| `special2Sounds` | string[] | sourced from bro | Slice impact sound played on a successful hit. |
| `attack2Sounds` | string[] | sourced from bro | Sound played when a strike hits terrain or deflects a projectile. |
| `attack3Sounds` | string[] | sourced from bro | Bruce Lee vocal played when launching each attack. |
| `attackForwardsStrikeFrame` | int | 2 | First frame of the forward strike's damage window, which runs to frame 5, so a value above 5 never damages units. |
| `attackUpwardsStrikeFrame` | int | 2 | First frame of the upward strike's damage window, which runs to frame 5, so a value above 5 never damages units. |
| `attackDownwardsStrikeFrame` | int | 3 | First frame of the downward strike's damage window, which runs to frame 6, so a value above 6 never damages units. |
| `attackForwardsRow` | int | 8 | Sprite sheet row of the forward strike, which alternates between this row and the next one. |
| `attackUpwardsRow` | int | 10 | Sprite sheet row of the upward strike. |
| `attackDownwardsRow` | int | 11 | Sprite sheet row of the downward strike. |
| `attackColumn` | int | 24 | Sprite sheet column of the first strike frame outside the special and of every downward strike. |
| `specialAttackColumn` | int | 0 | Sprite sheet column of the first forward or upward strike frame during the special. The ninth and tenth frames of an upward strike that ends the combo count from `attackColumn` instead, so by default both show row 10, column 31. |
| `attackFrameCount` | int | 8 | Number of sprite sheet columns each strike steps through. It holds the last one for the rest of the strike, which lasts at most 8 frames forward, 10 upward and 9 downward. |
| `attackFrameRate` | float | 0.045 | Seconds per frame of each strike outside its wind-up and the downward strike's recovery. |
| `attackWindUpFrameRate` | float | 0.0667 | Seconds per frame before an upward or downward strike lands. |
| `attackDownwardsRecoverFrameRate` | float | 0.066 | Seconds per frame of the downward strike's recovery. |
| `targetRange` | float | 64 | Radius of the search for the enemy to home toward, centered that far ahead in the held direction, or the facing direction when none is held. |

Each strike of the combo shows one of the HUD face frames at 160, 192 and 224 pixels from the left of your bro's avatar image, picked at random. Your avatar needs the vanilla Bro Lee's layout for those faces to show, otherwise the HUD shows whatever the image has at those positions, which can be an empty or wrong face. A bro whose `characterPreset` is `"BroLee"` does the same with its own strikes.

## Animation defaults

None of the common animation fields apply to this preset, so it has no animation defaults. The strikes get their animation from the row, column, frame count and frame rate fields in the table above.
