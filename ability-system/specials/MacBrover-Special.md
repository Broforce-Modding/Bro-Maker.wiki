> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** MacBrover
- **Preset for JSON:** `"MacBrover"`

## JSON

Minimum configuration, with everything at default:

```json
{
  "special": {
    "preset": "MacBrover"
  }
}
```

The same thing with some fields overridden:

```json
{
  "special": {
    "preset": "MacBrover",
    "standingSpeedX": 150,
    "standingSpeedY": 120,
    "momentumX": 0.9,
    "projectile": {
      "damage": 20
    }
  }
}
```

## Fields

All [[common ability options|Common-Ability-Options]] apply except `animationRow`, `animationColumn`, `animationFrameCount`, `frameRate`, `triggerFrame`, `instantUse`, `blockMovement` and `deactivateGun`. None of them do anything, since the special throws as soon as you press it, with no animation. The preset never plays `throwSounds` or `attackSounds` either. These fields are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Turkey bomb thrown by the special. |
| `specialSoundVolume` | float | 0.5 | Volume of the `specialAttackSounds` clip played on the throw. |
| `throwGunFrame` | int | 3 | Gun sprite frame shown at each special press that throws or detonates the turkey. Afterward the gun lowers from it one frame at a time. |
| `throwGunRow` | int | 0 | Gun sprite row shown at each special press that throws or detonates the turkey. Afterward the gun lowers on the first gun row whatever this is set to. |
| `standingSpeedX` | float | 100 | Horizontal launch speed when standing. |
| `standingSpeedY` | float | 100 | Vertical launch speed when standing. |
| `duckingSpeedX` | float | 35 | Horizontal launch speed when ducking. |
| `duckingSpeedY` | float | 70 | Vertical launch speed when ducking. |
| `momentumX` | float | 0.7 | Fraction of the bro's horizontal velocity added to the turkey's launch speed when standing. |
| `momentumY` | float | 0.5 | Fraction of the bro's upward velocity added to the turkey's launch speed when standing. |
| `duckingMomentumX` | float | 0.3 | Fraction of the bro's horizontal velocity added to the turkey's launch speed when ducking. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.offsetX` | 6 |
| `projectile.offsetY` | 6.5 |

`projectile.name` is unset by default, and as long as it stays unset the special throws MacBrover's own turkey prefab. Set it to any value from [[Projectile Names]] to throw something else.

Throw speed comes from the standing and ducking speed fields above, so `projectile.speed` and `projectile.speedY` do nothing on this preset. Pressing special again detonates the turkey, so you only get one per use and `projectile.count` and `projectile.spread` do nothing either.

## Animation defaults

This preset has no animation defaults, since none of the animation fields apply to it.
