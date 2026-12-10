> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Dirty Brory
- **Preset for JSON:** `"DirtyBrory"`

This preset is [[PunchMelee|PunchMelee-Melee]] with Dirty Brory as its source bro, so it plays Dirty Brory's own hit and miss clips instead of Bro Max's.

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "DirtyBrory"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "DirtyBrory",
    "damage": 6,
    "knockbackX": 300
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and the [[fields of PunchMelee|PunchMelee-Melee#fields]] apply to this preset as that page describes, and this preset adds no fields of its own.

## Animation defaults

This preset uses [[PunchMelee's animation defaults|PunchMelee-Melee#animation-defaults]] unchanged.
