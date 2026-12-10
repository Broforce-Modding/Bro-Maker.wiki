> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Trent Broser
- **Preset for JSON:** `"TrentBroser"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "TrentBroser"
  }
}
```

The same thing with a couple of overrides:

```json
{
  "special": {
    "preset": "TrentBroser",
    "grenade": {
      "throwForceX": 250,
      "throwForceY": 180
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. The preset adds nothing beyond those.

### Preset defaults

| Field | Default |
|-------|---------|
| `grenade.name` | `"AirStrike"` |

Every other [[grenade field|Grenade-Config#fields]] uses the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
