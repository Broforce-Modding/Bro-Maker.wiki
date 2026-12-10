> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Tank Bro
- **Preset for JSON:** `"TankBro"`

## JSON

The minimum config, with all the fields at their defaults:

```json
{
  "special": {
    "preset": "TankBro"
  }
}
```

Overriding a couple of the grenade fields:

```json
{
  "special": {
    "preset": "TankBro",
    "grenade": {
      "throwForceX": 250,
      "throwForceY": 200
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. The only effect sound the game plays on the throw frame is the whistle, so neither `throwSounds` nor the bro's own throw grunt plays and `throwSoundVolume` does nothing. One field is unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `whistle` | string | sourced from bro | Sound played just before the grenade is thrown, at volume 1 and a random pitch from 1.35 to 1.65. |

### Preset defaults

| Field | Default |
|-------|---------|
| `grenade.name` | `"SummonTank"` |

Every other [[grenade field|Grenade-Config#fields]] keeps the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
