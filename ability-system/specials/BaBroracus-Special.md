> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** B.A. Broracus
- **Preset for JSON:** `"BaBroracus"`

## JSON

Just the preset name, which leaves every field at its default:

```json
{
  "special": {
    "preset": "BaBroracus"
  }
}
```

And an example with a couple of overrides:

```json
{
  "special": {
    "preset": "BaBroracus",
    "grenade": {
      "throwForceX": 250,
      "throwForceY": 180
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the grenade-throw shared fields|Common-Ability-Options#grenade-throw-shared-fields]] apply to this preset as that section describes. This preset doesn't add any fields of its own.

### Preset defaults

| Field | Default |
|-------|-------|
| `grenade.name` | `"FlameWave"` |

Every other [[grenade field|Grenade-Config#fields]] stays at the standard grenade default.

## Animation defaults

This preset uses [[the grenade-throw animation defaults|Common-Ability-Options#grenade-throw-animation-defaults]].
