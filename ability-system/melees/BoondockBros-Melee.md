> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Boondock Bros
- **Preset for JSON:** `"BoondockBros"`

This preset is [[PistolWhipMelee|PistolWhipMelee-Melee]] with Boondock Bros as its source bro, so it plays Boondock Bros' own hit clips instead of Bro Hard's.

## JSON

The minimum configuration, with everything left at its default:

```json
{
  "melee": {
    "preset": "BoondockBros"
  }
}
```

With a couple of overrides:

```json
{
  "melee": {
    "preset": "BoondockBros",
    "damage": 6,
    "knockbackX": 200
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] apply to this preset except those [[PistolWhipMelee never reads|PistolWhipMelee-Melee#fields]]. There are no fields unique to this preset.

## Animation defaults

This preset uses [[PistolWhipMelee's animation defaults|PistolWhipMelee-Melee#animation-defaults]] unchanged.
