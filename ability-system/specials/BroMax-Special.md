> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Max
- **Preset for JSON:** `"BroMax"`

## JSON

Minimum configuration, with all the defaults:

```json
{
  "special": {
    "preset": "BroMax"
  }
}
```

And with a few overrides:

```json
{
  "special": {
    "preset": "BroMax",
    "projectile": {
      "speed": 300,
      "speedY": 20
    },
    "catchFrameRate": 0.035
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `attackSounds` and `specialAttackSounds`, which this preset never plays. The catch has its own animation fields below and always hides the gun, so `animationRow`, `animationColumn`, `animationFrameCount`, `frameRate`, `triggerFrame` and `deactivateGun` only affect the throw. These fields are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Boomerang thrown by the special. |
| `catchFrameRate` | float | 0.045 | Frame rate of the catch animation when the boomerang returns. |
| `catchAnimationRow` | int | 5 | Sprite sheet row of the catch animation. |
| `catchAnimationColumn` | int | 17 | Leftmost sprite sheet column of the catch animation, which plays right to left and ends on it. |
| `catchAnimationFrameCount` | int | 4 | Number of frames in the catch animation. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.name` | `"Boomerang"` |
| `projectile.speed` | 240 |
| `projectile.speedY` | 0 |
| `projectile.offsetX` | 6 |
| `projectile.offsetY` | 15 |

Each use throws a single boomerang, because catching it refunds a special ammo. That means `projectile.count` and `projectile.spread` do nothing on this preset.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
