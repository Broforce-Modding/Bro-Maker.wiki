> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Broffy
- **Preset for JSON:** `"Broffy"`

## JSON

The minimum configuration, which leaves every field at its default:

```json
{
  "special": {
    "preset": "Broffy"
  }
}
```

With some overrides:

```json
{
  "special": {
    "preset": "Broffy",
    "grenade": {
      "throwForceX": 220,
      "throwForceY": 160
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. The preset itself adds nothing more.

### Preset defaults

| Field | Default |
|-------|-------|
| `grenade.name` | `"HolyWater"` |
| `triggerSpecialEvent` | `false` |

Every other [[grenade field|Grenade-Config#fields]] keeps the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
