> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Hard
- **Preset for JSON:** `"BroHard"`

## JSON

Minimum configuration, everything left at the defaults:

```json
{
  "special": {
    "preset": "BroHard"
  }
}
```

Here's an example with overrides:

```json
{
  "special": {
    "preset": "BroHard",
    "grenade": {
      "throwForceX": 220,
      "throwForceY": 160
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. It has no fields of its own.

### Preset defaults

| Field | Default |
|-------|-------|
| `grenade.name` | `"FlashBang"` |

Every other [[grenade field|Grenade-Config#fields]] is left at the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
