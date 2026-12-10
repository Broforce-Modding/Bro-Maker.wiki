> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Indiana Brones
- **Preset for JSON:** `"IndianaBrones"`

## JSON

Minimum configuration, everything at its default:

```json
{
  "special": {
    "preset": "IndianaBrones"
  }
}
```

With a few override values set:

```json
{
  "special": {
    "preset": "IndianaBrones",
    "projectile": {
      "speed": 1000
    },
    "recoilY": 80,
    "shakeAmount": 0.6
  }
}
```

## Fields

All [[common ability options|Common-Ability-Options]] apply except `animationRow`, `animationColumn`, `animationFrameCount`, `frameRate`, `triggerFrame`, `instantUse`, `blockMovement` and `deactivateGun`. None of those do anything, since the special fires as soon as you press it and doesn't play an animation. The preset never plays `throwSounds` or `specialAttackSounds` either. The fields unique to this preset are below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Shot fired during the special. |
| `fireSpeedYVariance` | int | 10 | Range of the random vertical speed given to each shot. The speed is a whole number from `-fireSpeedYVariance` up to `fireSpeedYVariance - 1`, so 0 gives no variance. |
| `shootingGunFrame` | int | 3 | Gun sprite frame shown while the revolver fires. After the shot the gun lowers from it one frame at a time. |
| `shootingGunRow` | int | 1 | Gun sprite row shown while the revolver fires. The gun always lowers on the first gun row after the shot, whatever this is set to. |
| `attackSoundVolume` | float | 0.55 | Volume of the revolver shot. |
| `recoilY` | float | 50 | Vertical recoil applied to the bro on firing. |
| `recoilX` | float | 50 | Horizontal recoil applied to the bro on firing. |
| `shakeAmount` | float | 0.4 | Camera shake magnitude on firing. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.name` | `"IndianaBrones"` |
| `projectile.speed` | 800 |
| `projectile.offsetX` | 14 |
| `projectile.offsetY` | 9 |

Each shot gets a random vertical speed from `fireSpeedYVariance`, so `projectile.speedY` does nothing on this preset.

## Animation defaults

This preset has no animation defaults, since none of the animation fields apply to it.
