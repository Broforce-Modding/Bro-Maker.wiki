> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Lee Broxmas
- **Preset for JSON:** `"LeeBroxmas"`

This preset is [[KnifeMelee|KnifeMelee-Melee]] with Lee Broxmas as its source bro, so it plays Lee Broxmas's own hit clips instead of Rambro's.

## JSON

The minimum configuration, with everything left at its default:

```json
{
  "melee": {
    "preset": "LeeBroxmas"
  }
}
```

With a couple of overrides:

```json
{
  "melee": {
    "preset": "LeeBroxmas",
    "damage": 3,
    "hitRangeX": 10
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] apply to this preset except the one [[KnifeMelee never reads|KnifeMelee-Melee#fields]], and this preset has no fields of its own.

## Animation defaults

Neither this preset nor `KnifeMelee` sets any animation fields, so they all keep their defaults from [[common ability options|Common-Ability-Options]].
