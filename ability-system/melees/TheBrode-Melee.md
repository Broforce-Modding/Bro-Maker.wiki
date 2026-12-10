> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brode
- **Preset for JSON:** `"TheBrode"`

## JSON

Minimum configuration, with everything left at its default:

```json
{
  "melee": {
    "preset": "TheBrode"
  }
}
```

The same melee with a few overrides:

```json
{
  "melee": {
    "preset": "TheBrode",
    "attackSounds": ["path/to/sound.wav"],
    "animationColumn": 20,
    "projectile": {
      "count": 3,
      "spread": 20
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and the [[fields of KnifeThrowMelee|KnifeThrowMelee-Melee#fields]] apply to this preset as that page describes, and this preset adds no fields of its own.

### Preset defaults

| Field | Default |
|-------|---------|
| `resetValuesOnFollowUp` | `false` |

### Projectile defaults

The projectile uses [[KnifeThrowMelee's projectile defaults|KnifeThrowMelee-Melee#projectile-defaults]], except that the throw uses The Brode's own knife while `projectile.name` is unset.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 9 |

Its other animation defaults are [[KnifeThrowMelee's|KnifeThrowMelee-Melee#animation-defaults]].
