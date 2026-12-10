> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brodell Walker
- **Preset for JSON:** `"BrodellWalker"`

## JSON

Minimum configuration, all fields left at their defaults:

```json
{
  "special": {
    "preset": "BrodellWalker"
  }
}
```

An example that overrides the throw forces:

```json
{
  "special": {
    "preset": "BrodellWalker",
    "grenade": {
      "throwForceX": 250,
      "throwForceY": 180
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. It adds no fields of its own on top of those.

### Preset defaults

| Field | Default |
|-------|-------|
| `grenade.name` | `"AirStrike"` |

Every other [[grenade field|Grenade-Config#fields]] uses the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
