> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Lee
- **Preset for JSON:** `"BroLee"`

## JSON

The minimum configuration, with everything left at its default:

```json
{
  "melee": {
    "preset": "BroLee"
  }
}
```

With a couple of overrides:

```json
{
  "melee": {
    "preset": "BroLee",
    "damage": 3,
    "hitRangeX": 10
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] apply to this preset except the one [[KnifeMelee never reads|KnifeMelee-Melee#fields]]. There are no fields unique to this preset.

## Animation defaults

This preset doesn't set any animation fields, so they all keep their defaults from [[common ability options|Common-Ability-Options]].
