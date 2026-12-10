> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brommando
- **Preset for JSON:** `"Brommando"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Brommando"
  }
}
```

An example with overrides:

```json
{
  "special": {
    "preset": "Brommando",
    "barageCount": 6,
    "projectile": {
      "speed": 200
    },
    "barageInterval": 0.1
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] work with this preset except `throwSounds` and `specialAttackSounds`, which it never plays. The ones unique to it are below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Rocket fired by each shot of the barrage. |
| `barageCount` | int | 4 | Number of follow-up shots after the first, one every `barageInterval` seconds, so the barrage fires `barageCount` + 1 shots. |
| `barageInterval` | float | 0.1333 | Time in seconds between successive rockets in a barrage. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.name` | `"DrunkRocket"` |
| `projectile.speed` | 150 |
| `projectile.speedY` | 0 |
| `projectile.offsetX` | 16 |
| `projectile.offsetY` | 6.5 |

- **`barageCount`** sets how many shots the barrage fires in sequence after the first one.
- **`projectile.count`** sets the number of rockets spawned per shot.

The two multiply, so the barrage fires (`barageCount` + 1) times `projectile.count` rockets in total.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
