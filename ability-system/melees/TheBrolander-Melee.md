> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brolander
- **Preset for JSON:** `"TheBrolander"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "TheBrolander"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "TheBrolander",
    "electricPunchChargeRate": 1.5,
    "electricPunchDamage": 2,
    "chargedDamage": 20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and the [[fields of PunchMelee|PunchMelee-Melee#fields]] apply to this preset as that page describes. When your bro has 2 or more special ammo, the punch uses `chargedDamage`, `chargedKnockbackX`, `chargedKnockbackY` and the `Plasma` damage type in place of `damage`, `knockbackX`, `knockbackY` and `damageType`. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `electricPunchChargeRate` | float | 1 | Charge built up per second toward the electric punch threshold. It's multiplied by 1 plus 0.2 per point on the kill count described below this table, so 5 points double it. |
| `electricPunchChargeThreshold` | float | 1.5 | Charge needed for a punch to set off the electric burst. |
| `electricPunchDamage` | int | 1 | Damage dealt by the electric burst to each unit hit. |
| `electricPunchRangeX` | float | 22 | Horizontal range of the electric burst hit detection. |
| `electricPunchRangeY` | float | 14 | Vertical range of the electric burst hit detection. |
| `chargedDamage` | int | 15 | Damage dealt by the punch when special ammo is 2 or more (charged state). |
| `chargedKnockbackX` | float | 250 | Horizontal knockback the punch gives the target when special ammo is 2 or more. |
| `chargedKnockbackY` | float | 250 | Vertical knockback the punch gives the target when special ammo is 2 or more. |
| `burstOffsetX` | float | 8 | Forward offset from the bro where the doodad damage, electric burst, and zap originate. |

A bro whose `characterPreset` is `"TheBrolander"` uses its own kill count, the one the game keeps. On another bro that also has The Brolander's [[special|TheBrolander-Special]], the punch reads the special's kill count instead, so each point of special ammo the Quickening spends takes kills off it, same as on The Brolander. Without that special, the melee keeps its own count, weighing each kill the way the special's page gives for a bro that isn't The Brolander. Kills don't count toward it while your bro is dead, using a special or doing a melee, and neither do kills of bros or the death of a mook your bro threw. Nothing takes kills off this count.

## Animation defaults

| Field | Default |
|-------|---------|
| `damage` | 5 |
| `knockbackX` | 120 |
| `knockbackY` | 100 |
| `hitRangeX` | 14 |
| `hitRangeY` | 16 |
| `hitOffsetY` | 0 |

Its other animation defaults are [[PunchMelee's|PunchMelee-Melee#animation-defaults]].
