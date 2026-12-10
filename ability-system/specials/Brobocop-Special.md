> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brobocop
- **Preset for JSON:** `"Brobocop"`

## JSON

Minimum configuration, with everything at default:

```json
{
  "special": {
    "preset": "Brobocop"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "Brobocop",
    "targetingDuration": 3.0,
    "projectile": {
      "speed": 500,
      "count": 2,
      "spread": 15
    },
    "scanningRange": 15
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds` and `specialAttackSounds`, which this preset never plays. The fields below are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `targetingDuration` | float | 5 | How long the targeting cursor stays active before the missiles fire on their own. |
| `scanningRange` | float | 10 | Radius used when scanning for the next target to lock onto. The scan measures from the targeting cursor, in the direction it travels. |
| `specialCooldownDelay` | float | 0.13 | Minimum time between successive special uses. |
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Guided Auto 9 shot fired at each locked target. |
| `missileFireInterval` | float | 0.12 | Seconds between missiles fired at the locked targets. |
| `targetingGunColumn` | int | 3 | Gun sprite column shown while firing missiles. After each shot the gun lowers from it one frame at a time. |
| `targetingGunRow` | int | 0 | Gun sprite row shown while firing missiles. After each shot the gun lowers on the first gun row, whatever this is set to. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.speed` | 400 |
| `projectile.speedY` | 0 |
| `projectile.offsetX` | 0 |
| `projectile.offsetY` | 6.5 |

`projectile.name` is unset, so the shot uses Brobocop's `remoteProjectile` prefab. You can set `projectile.name` to any value from [[Projectile Names]] to fire something else, but only a shot whose prefab has the game's `BulletGuidedRobrocop` component follows its target, as Brobocop's `remoteProjectile` does. Any other projectile gets launched at `projectile.speed`, `projectile.speedY` and `projectile.spread`, then flies the way its prefab does and ignores the target.

`projectile.speed`, `projectile.speedY` and `projectile.spread` set each shot's straight flight until it finds a path to its target. Once it's on that path it flies at its own prefab's speed.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
