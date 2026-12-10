> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Burt Brommer
- **Preset for JSON:** `"BurtBrommer"`

## JSON

Minimum configuration, with everything at default:

```json
{
  "melee": {
    "preset": "BurtBrommer"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "BurtBrommer",
    "damage": 6,
    "kickRange": 35,
    "hangFrame": 6,
    "projectile": {
      "damage": 12
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and the [[fields of PunchMelee|PunchMelee-Melee#fields]] apply to this preset as that page describes. When a punch sticks a satchel pack, the punch itself doesn't happen, so `damage`, the other hit fields and `kickRange` only apply to a punch within 0.5 seconds of the last satchel, or one with no enemy or wall in reach. This field is unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Satchel pack stuck to enemies and walls by the punch. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.speed` | 10 |
| `projectile.speedY` | 10 |
| `projectile.offsetX` | 6 |
| `projectile.offsetY` | 10 |

`projectile.name` is unset, so the punch uses Burt Brommer's own satchel pack prefab. Set it to any value from [[Projectile Names]] to stick something else.

The speeds and offsets, along with `projectile.count` and `projectile.spread`, only apply to the throw that sticks a satchel to a wall. A satchel stuck to an enemy, or thrown onto a grabbed mook, spawns on that target instead. If your bro's `characterPreset` is `"BurtBrommer"`, a thrown mook carries the bro's own satchel pack, so `projectile` only sets the packs from punches.

## Animation defaults

This preset uses [[PunchMelee's animation defaults|PunchMelee-Melee#animation-defaults]] unchanged.
