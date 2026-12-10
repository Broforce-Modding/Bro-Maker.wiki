> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Tank Bro
- **Preset for JSON:** `"TankBro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "TankBro"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "TankBro",
    "upperCutYI": 700,
    "smashExplodeRange": 60,
    "smashGroundWaveSize": 100
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the smash shared fields|Common-Ability-Options#smash-shared-fields]] apply to this preset as that section describes. One field is unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeHitSounds2` | string[] | sourced from bro | Sounds played when the uppercut hits a unit. |

### Preset defaults

| Field | Default |
|-------|---------|
| `upperCutXI` | 50 |
| `upperCutYI` | 550 |
| `smashExplodeRange` | 48 |
| `smashExplodeKillRange` | 12 |
| `smashGroundWaveSize` | 128 |

## Animation defaults

This preset uses [[the smash animation defaults|Common-Ability-Options#smash-animation-defaults]] unchanged.
