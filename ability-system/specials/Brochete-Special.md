> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brochete
- **Preset for JSON:** `"Brochete"`

## JSON

Minimum configuration, with every field at its default:

```json
{
  "special": {
    "preset": "Brochete"
  }
}
```

With some overrides set:

```json
{
  "special": {
    "preset": "Brochete",
    "projectile": {
      "count": 8,
      "speed": 480,
      "damage": 6
    },
    "sprayAngleOffset": -10
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds` and `specialAttackSounds`, which have no effect. Movement is always locked while the flurry runs with ammo left, and each machete plays `attackSounds`. A press with no ammo left still runs the animation without throwing anything, and that's the only time `blockMovement` has an effect. Each aim direction has its own starting column and the flurry ends on `endFrame`, so `animationColumn` only sets the column for a sideways aim and `animationFrameCount` only caps the frame shown. With `instantUse` set, each press throws a single machete for one special ammo and there's no flurry. These fields are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Machete thrown by the flurry. |
| `throwSoundVolume` | float | 0.44 | Volume of the `attackSounds` clip played for each machete thrown. |
| `sprayAngleOffset` | float | -13.25 | Angular offset applied to the base spray direction. |
| `sprayAngleStep1` | float | 7.5 | Per-machete angle step applied based on fire index mod 3, in degrees. |
| `sprayAngleStep2` | float | 2.5 | Per-machete angle step applied based on fire index mod 6, in degrees. |
| `angleLerpSpeed` | float | 0.33 | Lerp speed that smooths the spray angle toward the target direction on each shot. |
| `upDiagonalColumn` | int | 4 | Starting sprite column while the aim is about 14° to 52° above horizontal. |
| `upColumn` | int | 8 | Starting sprite column while the aim is more than about 52° above horizontal. |
| `downDiagonalColumn` | int | 12 | Starting sprite column while the aim is about 14° to 52° below horizontal. |
| `downColumn` | int | 16 | Starting sprite column while the aim is more than about 52° below horizontal. |
| `secondTriggerFrame` | int | 3 | Second animation frame that throws a machete, after `triggerFrame`. |
| `loopFrame` | int | 4 | Frame at which the animation restarts for another spray cycle. |
| `endFrame` | int | 5 | Frame at which the spray ends. |
| `loopFrameRate` | float | 0.02 | Seconds the first frame of each repeated spray cycle is held. The rest of the cycle runs at `frameRate`. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.name` | `"MacheteSpray"` |
| `projectile.speed` | 400 |
| `projectile.count` | 6 |
| `projectile.offsetX` | 10 |
| `projectile.offsetY` | 8 |

`projectile.count` is the number of extra spray cycles the flurry runs after the first, so the default 6 gives 7 cycles. It doesn't set how many machetes get thrown at once. 0 is valid and gives you a single spray pass with no extra cycles.

Throw angles come from the spray angle fields above, so `projectile.spread` has no effect on this preset. `projectile.speed` sets the horizontal and vertical throw speed together, and `projectile.speedY` does nothing.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `animationColumn` | 0 |
| `animationFrameCount` | 4 |
| `frameRate` | 0.0334 |
| `triggerFrame` | 1 |
