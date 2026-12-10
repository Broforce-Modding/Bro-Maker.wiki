> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Broney Ross
- **Preset for JSON:** `"BroneyRoss"`

## JSON

Minimum configuration, with everything at default:

```json
{
  "special": {
    "preset": "BroneyRoss"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroneyRoss",
    "grenade": {
      "name": "Grenade",
      "damage": 25
    },
    "grenadeCount": 5
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `deactivateGun`, since the special always hides the gun, and `attackSounds` and `specialAttackSounds`, which it never plays. The fields below are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `grenade` | [[GrenadeConfig\|Grenade-Config]] | see below | Grenade thrown during the special. |
| `grenadeCount` | int | 3 | Number of grenades thrown per special activation, ignored when `instantUse` is set. |

### Grenade defaults

| Field | Default |
|-------|---------|
| `grenade.name` | `"Sticky"` |
| `grenade.offsetX` | 8 |
| `grenade.offsetY` | 8 |

The special throws one grenade per animation cycle, at three escalating speeds that are hardcoded. Only `grenade.name`, `grenade.damage`, `grenade.sprite`, `grenade.offsetX` and `grenade.offsetY` apply. The throw force fields, the duck fields, `grenade.count` and `grenade.spread` do nothing, so use `grenadeCount` to change how many grenades a single activation throws.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
