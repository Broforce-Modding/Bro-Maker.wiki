> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Rambro
- **Preset for JSON:** `"KnifeMelee"`

## JSON

The minimum configuration, with everything left at its default:

```json
{
  "melee": {
    "preset": "KnifeMelee"
  }
}
```

With a couple of overrides:

```json
{
  "melee": {
    "preset": "KnifeMelee",
    "damage": 3,
    "hitRangeX": 10
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `alternateMeleeHitSounds`, which this preset never reads. It has no fields of its own.

## Animation defaults

This preset doesn't set any animation fields, so they all keep their defaults from [[common ability options|Common-Ability-Options]].
