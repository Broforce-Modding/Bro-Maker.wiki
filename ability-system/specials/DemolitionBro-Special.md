> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Demolition Bro
- **Preset for JSON:** `"DemolitionBro"`

## JSON

Minimum configuration, with every value left at its default:

```json
{
  "special": {
    "preset": "DemolitionBro"
  }
}
```

The same special with a couple of overrides:

```json
{
  "special": {
    "preset": "DemolitionBro",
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
| `grenade.name` | `"Freeze"` |

Every other [[grenade field|Grenade-Config#fields]] keeps the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
