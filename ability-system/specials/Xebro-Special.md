> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Xebro
- **Preset for JSON:** `"Xebro"`

## JSON

Minimum configuration, no fields set:

```json
{
  "special": {
    "preset": "Xebro"
  }
}
```

An example with a few override values:

```json
{
  "special": {
    "preset": "Xebro",
    "throwSoundVolume": 0.7,
    "projectile": {
      "offsetX": 8,
      "offsetY": 8,
      "damage": 10
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] apply to this preset except `attackSounds` and `specialAttackSounds`, which it never plays. The fields below are its own.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Projectile thrown by the special. |
| `throwSoundVolume` | float | 0.5 | Playback volume for the throw sound. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.offsetX` | 6.5 |
| `projectile.offsetY` | 6.5 |
| `projectile.speed` | 240 |

Every other [[projectile field|Projectile-Config#fields]] keeps the standard projectile default.

`projectile.name` is unset by default, so the special throws Xebro's own chakram prefab. Set it to any value from [[Projectile Names]] to throw a different projectile.

The chakram has its own flight speed, so `projectile.speed` and `projectile.speedY` only apply to a projectile that isn't a chakram. A caught chakram refunds a special ammo, and no other projectile does.

Only one projectile goes out per use, so `projectile.count` and `projectile.spread` do nothing here.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
