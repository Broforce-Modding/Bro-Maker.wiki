> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Rambro
- **Preset for JSON:** `"Rambro"`

## JSON

Minimum configuration, with all the defaults:

```json
{
  "special": {
    "preset": "Rambro"
  }
}
```

An example with a few fields overridden:

```json
{
  "special": {
    "preset": "Rambro",
    "grenade": {
      "throwForceX": 250,
      "throwForceY": 180
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. There are no other fields to set.

### Preset defaults

| Field | Default |
|-------|---------|
| `grenade.name` | `"Grenade"` |

Every other [[grenade field|Grenade-Config#fields]] uses the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
