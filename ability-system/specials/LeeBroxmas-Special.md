> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Lee Broxmas
- **Preset for JSON:** `"LeeBroxmas"`

## JSON

The minimum configuration, with nothing overridden:

```json
{
  "special": {
    "preset": "LeeBroxmas"
  }
}
```

An example with some override values set:

```json
{
  "special": {
    "preset": "LeeBroxmas",
    "projectile": {
      "count": 6,
      "speed": 500
    },
    "sprayAngleOffset": -20
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] work with this preset except `throwSounds` and `specialAttackSounds`. Movement is always locked while the spray runs with ammo left, and each knife plays `attackSounds` at `throwSoundVolume`. A press with no special ammo still plays the animation but throws nothing, and it only locks movement if you set `blockMovement`. With `instantUse` set, each press skips the spray and throws one knife for one special ammo. The fields specific to this preset are below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Knife thrown by the spray. |
| `throwSoundVolume` | float | 0.44 | Volume of the `attackSounds` clip played for each knife thrown. |
| `sprayAngleOffset` | float | -18.25 | Base angle offset applied to the spray direction, in degrees. |
| `sprayAngleStep1` | float | 9.5 | Per-knife angle step applied based on fire index mod 3, in degrees. |
| `sprayAngleStep2` | float | 4.5 | Per-knife angle step applied based on fire index mod 6, in degrees. |
| `xSpeedVarianceMin` | float | 0.95 | Minimum random multiplier for each knife's horizontal speed. |
| `xSpeedVarianceMax` | float | 1.125 | Maximum random multiplier for each knife's horizontal speed. |
| `ySpeedVarianceMin` | float | 0.9 | Minimum random multiplier for each knife's vertical speed. |
| `ySpeedVarianceMax` | float | 1.125 | Maximum random multiplier for each knife's vertical speed. |
| `upDiagonalColumn` | int | 4 | Starting sprite column of the spray animation. The spray frames always use this column, whatever angle the knives fly at. |
| `secondTriggerFrame` | int | 2 | Second animation frame that throws a knife, after `triggerFrame`. |
| `thirdTriggerFrame` | int | 3 | Third animation frame that throws a knife. |
| `loopFrame` | int | 4 | Frame at which the animation restarts for another spray cycle. |
| `endFrame` | int | 5 | Frame at which the spray ends. |
| `loopFrameRate` | float | 0.02 | Seconds the first frame of each repeated spray cycle is held. The rest of the cycle uses `frameRate`. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.name` | `"KnifeSpray"` |
| `projectile.speed` | 420 |
| `projectile.count` | 4 |
| `projectile.offsetX` | 10 |
| `projectile.offsetY` | 8 |

`projectile.count` sets how many extra spray cycles run after the first one. It doesn't change how many knives go out at once, and 0 is valid and gives you a single spray pass.

The throw angles come from the spray angle fields above, so `projectile.spread` has no effect on this preset. `projectile.speed` sets both the horizontal and vertical throw speed here, and `projectile.speedY` has no effect.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `animationColumn` | 0 |
| `animationFrameCount` | 4 |
| `frameRate` | 0.0334 |
| `triggerFrame` | 1 |

A spray's frames always start at `upDiagonalColumn` and the spray ends on `endFrame`. So `animationColumn` only matters for a press without special ammo that comes before any press with ammo, and `animationFrameCount` just caps the frame shown.
