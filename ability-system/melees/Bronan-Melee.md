> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bronan the Brobarian
- **Preset for JSON:** `"Bronan"`

## JSON

Minimum configuration, with all fields left at their defaults:

```json
{
  "melee": {
    "preset": "Bronan"
  }
}
```

An example with a few overrides:

```json
{
  "melee": {
    "preset": "Bronan",
    "upperCutDamage": 6,
    "smashExplodeRange": 80,
    "smashAnimationRow": 11
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the smash shared fields|Common-Ability-Options#smash-shared-fields]] apply to this preset as that section describes. There are no fields unique to this preset.

## Animation defaults

This preset uses [[the smash animation defaults|Common-Ability-Options#smash-animation-defaults]] unchanged.
