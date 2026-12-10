> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Xebro
- **Preset for JSON:** `"Xebro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Xebro"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Xebro",
    "flipJumpYI": 180,
    "flipKickDamage": 7,
    "flipKickRange": 22
  }
}
```

## Fields

Of the [[common ability options|Common-Ability-Options]], this preset only reads `animationRow`, `animationColumn`, `animationFrameCount`, `frameRate` and `damageType`, which sets the flip kick's damage type. `animationColumn` only sets the grounded frames, and `animationFrameCount` only sets how many flip columns repeat. The flip kick is this preset's only attack that deals damage, and it uses `flipKickDamage`. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `flipJumpYI` | float | 160 | Upward speed given when a melee starts a flip. A grounded swing that turns into a flip, or a chained flip, gets 1.2 times this. |
| `flipGravityM` | float | 0.7 | Gravity multiplier while flipping. Lower values make the flip float longer. |
| `warCryVolume` | float | 0.1 | Volume of the looping war cry during the melee and the flip. 0 mutes it. |
| `flipKickColumn` | int | 19 | Starting column of the flip-kick animation, which cycles through `animationFrameCount` columns on `animationRow`. |
| `flipKickHitFrame` | int | 4 | A flip makes its one hit check on its first frame at or past this melee frame. |
| `flipKickDamage` | int | 5 | Damage dealt by the flip kick hit. |
| `flipKickRange` | float | 19 | Reach of the flip kick's square hit box from its center, horizontally and vertically. |
| `flipKickAttackVolume` | float | 0.6 | Volume of the flip kick attack sound effect. |
| `lateFrameRate` | float | 0.033 | Seconds per frame for the later frames of the grounded melee animation. |
| `flipFrameRate` | float | 0.025 | Seconds per frame for the flip animation. |
| `warCrySound` | string | sourced from bro | Looping war cry played during the melee and the flip. |
| `flipKickAttackSounds` | string[] | sourced from bro | Sounds played on the flip kick's hit frame, whether or not it hits anything. |

On a bro whose `characterPreset` is `"Xebro"`, the melee button stays Xebro's own punch, and this preset only runs the flip attack Xebro starts by firing while running. The game's own Xebro code handles the flip kick hit, the war cry and the flip gravity on that bro, so `flipKickHitFrame`, `flipKickDamage`, `damageType`, `flipKickRange`, `flipKickAttackVolume`, `flipKickAttackSounds`, `warCrySound`, `warCryVolume` and `flipGravityM` have no effect on it.

On any other bro, the melee button starts the flip kick, and pressing or holding fire during the melee doesn't fire your bro's own weapon. An attack your bro started before the melee press can still go off during it though, like the cooked grenade of a `"ColonelJamesBroddock"` bro or the charged swing of a `"Bronan"` bro when you let go of the fire button. A fire press with a direction held just before the flip lands works the same as it does for Xebro. If an enemy is next to your bro, that press starts another flip. If not, it drops your bro back to the grounded frames, which start another flip if your bro has landed by then.

On a bro whose `characterPreset` isn't `"Xebro"`, each melee press makes your bro ignore hits for half a second, and the war cry stops when your bro boards a mech or reaches the helicopter or the exit portal.

## Animation defaults

`frameRate` times the grounded melee until frame 8, and `lateFrameRate` times it from frame 8 on. The flip uses `flipFrameRate`.

| Field | Default |
|-------|---------|
| `animationRow` | 11 |
| `animationColumn` | 0 |
| `animationFrameCount` | 12 |
| `frameRate` | 0.022 |
| `damageType` | `"Melee"` |
