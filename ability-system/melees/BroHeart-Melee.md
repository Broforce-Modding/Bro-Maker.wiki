> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Heart
- **Preset for JSON:** `"BroHeart"`

Pressing melee while your bro has the sword throws it, and the bro stays disarmed until it comes back. While disarmed, melee is a punch that uses [[PunchMelee|PunchMelee-Melee]]'s fields.

## JSON

Minimum configuration, with everything at default:

```json
{
  "melee": {
    "preset": "BroHeart"
  }
}
```

The same thing with some fields overridden:

```json
{
  "melee": {
    "preset": "BroHeart",
    "throwSpeed": 300,
    "throwFrame": 3,
    "projectile": {
      "offsetY": 12
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `attackOnFollowUpFrames`, `meleeHitSounds` and `meleeHitTerrainSounds`, which this preset never reads, and `restartFrame`, which does nothing because melee presses are ignored during a melee. Other than `jumpingAnimationRow` and `jumpingAnimationColumn`, the common fields only apply to the punch used while disarmed, and a `projectile` that isn't a sword never leads to that punch. That punch also uses the [[fields of PunchMelee|PunchMelee-Melee#fields]], with the same defaults, and the sword throw uses this preset's own fields:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Projectile thrown by the melee, which disarms the bro only when it's a sword. |
| `throwAnimationRow` | int | 1 | Sprite sheet row of the sword-throw animation, drawn only after an earlier melee ended without clearing its standing state. |
| `throwAnimationColumn` | int | 25 | Starting column of the sword-throw animation, drawn only after an earlier melee ended without clearing its standing state. |
| `throwAnimationFrameCount` | int | 7 | Number of body sprite sheet columns the sword throw steps through. It holds the last one until `throwEndFrame` ends the throw. |
| `throwFrameRate` | float | 0.025 | Seconds per frame of the sword-throw animation. |
| `throwRestartFrame` | int | 3 | A throw starts at frame 0 if the frame left over from the bro's previous animation is above this, and from that leftover frame otherwise. |
| `throwEndFrame` | int | 6 | Frame the throw ends on, which disarms the bro if it threw a sword. |
| `throwGunColumn` | int | 9 | Gun sheet column the sword-throw hand frames start at. |
| `throwGunRow` | int | 0 | Gun sheet row of the sword-throw hand frames. |
| `throwFrame` | int | 4 | Frame the sword is released on. |
| `throwSpeed` | float | 270 | Horizontal speed the sword is thrown at. |
| `throwSpeedDown` | float | 50 | Horizontal speed the sword is thrown at while aiming down. |
| `throwSpeedDownY` | float | -25 | Vertical speed the sword is thrown at while aiming down. |
| `disarmedGunMaterial` | Material | sourced from bro | Gun sprite material shown while disarmed. |
| `disarmedGunSpriteSize` | float | 32 | Pixel size the gun sprite is resized to while disarmed. |
| `disarmedGunSpriteOffset` | Vector2 | (3, 0) | Offset the gun sprite is positioned at while disarmed. You can set it in any [[Vector2 form\|Creating-a-Bro-Via-a-JSON-File#handled-types]]. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.offsetX` | 6 |
| `projectile.offsetY` | 15 |

`projectile.name` is unset by default, and while it's unset the melee uses Bro Heart's own sword prefab. Set it to any value from [[Projectile Names]] if you want to throw something else. Only a sword disarms the bro. Anything else leaves it armed and able to throw again. If your bro's `characterPreset` is `"BroHeart"`, the game's own throw runs instead. The bro then always throws the sword and gets disarmed, and this page's `projectile`, `throw`, `disarmedGun` and `jumpingAnimation` fields do nothing.

Throw speed depends on whether the bro is aiming down, so `projectile.speed` and `projectile.speedY` do nothing on this preset. Each throw sends out one projectile, so `projectile.count` and `projectile.spread` do nothing either.

## Animation defaults

The sword throw uses `throwFrameRate` instead of `frameRate`, and the disarmed punch uses `frameRate`.

A sword throw started on the ground keeps the body's last cell. One started in the air reuses `jumpingAnimationRow` and `jumpingAnimationColumn` for its frames until the bro lands:

| Field | Default |
|-------|---------|
| `jumpingAnimationRow` | 6 |
| `jumpingAnimationColumn` | 17 |

The punch used while disarmed uses [[PunchMelee|PunchMelee-Melee]]'s animation defaults unchanged.
