> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Dredd
- **Preset for JSON:** `"BroDredd"`

## JSON

Minimum configuration, with everything at default:

```json
{
  "special": {
    "preset": "BroDredd"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroDredd",
    "projectile": {
      "speed": 120,
      "offsetX": 8
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds`, `attackSounds` and `specialAttackSounds`, which this preset never plays. Only your bro's own client fires the rocket, and on that client, firing it ends the animation on `triggerFrame`. Other players see the whole animation of a press that fires. A press without special ammo ends it on `triggerFrame` for everyone. So `animationFrameCount` only matters up to `triggerFrame`, except for what other players see of a press that fires. This preset has one field of its own:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Remote-controlled rocket fired by the special. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.speed` | 120 |
| `projectile.speedY` | 0 |
| `projectile.offsetX` | 6 |
| `projectile.offsetY` | 11 |

`projectile.name` is unset, so the special uses Bro Dredd's own remote rocket prefab. Set it to any value from [[Projectile Names]] to fire something else.

The bro steers the rocket, so only one goes out per use, and `projectile.count` and `projectile.spread` do nothing on this preset.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
