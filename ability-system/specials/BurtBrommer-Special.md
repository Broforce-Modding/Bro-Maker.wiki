> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Burt Brommer
- **Preset for JSON:** `"BurtBrommer"`

## JSON

Minimum configuration, with everything at default:

```json
{
  "special": {
    "preset": "BurtBrommer"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BurtBrommer",
    "targetingDuration": 3.0,
    "projectile": {
      "speed": 1000
    },
    "recoilForce": 150
  }
}
```

## Fields

All [[common ability options|Common-Ability-Options]] apply except `animationFrameCount`, `frameRate`, `triggerFrame`, `instantUse`, `blockMovement` and `deactivateGun`, which have no effect because the special acts on press without playing an animation. The preset never plays `throwSounds` either. The fields below are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `targetingDuration` | float | 5 | How long the targeting cursor stays active before auto-firing. |
| `scanningRange` | float | 10 | Radius used when scanning for the next target to lock onto. The scan measures from the targeting cursor, in the direction it travels. |
| `specialCooldownDelay` | float | 0.13 | Minimum time between successive special uses. |
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Guided sniper round fired at the locked targets. |
| `recoilForce` | float | 110 | Horizontal impulse applied backward on the bro when the shot fires. |
| `extraFireDelay` | float | 0.3 | Delay applied to the bro's next shot when you fire the round with the fire button, or when the bro dies while targeting. A round fired by a second special press or by the targeting timer running out adds no delay. |
| `targetingGunFrame` | int | 12 | Gun sprite frame shown while the targeting system is active. After the shot the gun lowers from it one frame at a time. |
| `targetingGunRow` | int | 0 | Gun sprite row shown while the targeting system is active. After the shot the gun lowers on the first gun row whatever this is set to. |
| `special2Sounds` | string[] | sourced from bro | Sound played when the targeting system activates. |
| `special3Sounds` | string[] | sourced from bro | Heartbeat sound played once when targeting starts, and cut off when the shot fires. |
| `special4Sounds` | string[] | sourced from bro | Sound played when the shot fires. |

When targeting starts, the special-ammo icons hide and the HUD face plays the 64-pixel-wide frames at 128, 192, 256, 320, 384 and 448 pixels from the left of your bro's avatar image. Your avatar needs the vanilla Burt Brommer's layout for those faces to show, otherwise the HUD shows whatever the image has at those positions, which can be an empty or wrong face. The icons hide either way. A bro whose `characterPreset` is `"BurtBrommer"` does the same with the game's own special.

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.speed` | 800 |
| `projectile.speedY` | 0 |
| `projectile.offsetX` | 6 |
| `projectile.offsetY` | 11 |

`projectile.name` is unset, so the round uses Burt Brommer's own sniper bullet prefab. You can set it to any value from [[Projectile Names]] to fire something else, but only a round whose prefab has the game's `BulletGuidedRobrocop` component (Burt Brommer's own does) follows the locked targets. Any other projectile is launched at `projectile.speed` and `projectile.speedY` and flies as its prefab does, ignoring the targets.

Each use fires one round, because the round paths itself to each locked target in turn, so `projectile.count` and `projectile.spread` do nothing on this preset. `projectile.speed` and `projectile.speedY` set the round's straight flight until it finds a path to a target, and along a path it flies at its own prefab's speed. A round with no target locked flies straight the whole way and is removed half a second after it's fired.

## Animation defaults

`animationRow` and `animationColumn` set the frame held while targeting.

| Field | Default |
|-------|---------|
| `animationRow` | 10 |
| `animationColumn` | 0 |
