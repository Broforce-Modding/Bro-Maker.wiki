> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Dirty Brory
- **Preset for JSON:** `"DirtyBrory"`

## JSON

Minimum configuration, everything at its default:

```json
{
  "special": {
    "preset": "DirtyBrory"
  }
}
```

An example with overrides:

```json
{
  "special": {
    "preset": "DirtyBrory",
    "grenade": {
      "throwForceX": 250,
      "throwForceY": 180
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. It has no fields of its own.

### Preset defaults

| Field | Default |
|-------|---------|
| `grenade.name` | `"Molotove"` |

Every other [[grenade field|Grenade-Config#fields]] keeps the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
