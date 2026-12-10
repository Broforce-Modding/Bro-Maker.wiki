> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Toll Broad
- **Preset for JSON:** `"TollBroad"`

## JSON

Minimum configuration, no overrides:

```json
{
  "special": {
    "preset": "TollBroad"
  }
}
```

An example with a couple of the throw forces changed:

```json
{
  "special": {
    "preset": "TollBroad",
    "grenade": {
      "throwForceX": 250,
      "throwForceY": 180
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. It doesn't add any fields of its own.

### Preset defaults

| Field | Default |
|-------|---------|
| `grenade.name` | `"GrenadeTollBroad"` |

Every other [[grenade field|Grenade-Config#fields]] keeps the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
