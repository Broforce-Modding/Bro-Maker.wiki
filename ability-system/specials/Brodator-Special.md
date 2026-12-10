> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brodator
- **Preset for JSON:** `"Brodator"`

## JSON

Minimum configuration, with every field left at its default:

```json
{
  "special": {
    "preset": "Brodator"
  }
}
```

With a few of the fields overridden:

```json
{
  "special": {
    "preset": "Brodator",
    "projectile": {
      "speed": 900,
      "damage": 8
    },
    "lockOnSpeed": 10
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds`, `attackSounds` and `specialAttackSounds`, which this preset never plays. Stealth hides the gun from the frame it starts until the animation ends, so `deactivateGun` only matters before that. The fields unique to this preset are in the table below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `scanRange` | float | 250 | Radius of the pulse scan that detects enemies, in world units. |
| `maxPulseTime` | float | 3.3 | Longest the scan runs before the stealth ends. The scan timer runs at 0.9 times game time, so this is about 3.7 seconds at the default. |
| `emptyPulseTime` | float | 1.3 | Scan time after which the stealth ends once there's no target in sight that hasn't been fired at. The scan timer runs at 0.9 times game time, so this is about 1.44 seconds at the default. |
| `fireCoolDownDuration` | float | 0.5 | Longest the shoulder cannon stays on one target, counted from acquiring it. It moves on sooner once its bullet is gone. The cannon never fires if `lockOnSpeed` is too low to finish the lock in this time, which at the default means below 2. |
| `lockOnSpeed` | float | 6 | Lock-ons per second the shoulder cannon completes, so below one over `fireCoolDownDuration` it never fires. |
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Bullet fired by the shoulder cannon. |
| `cloakingSoundVolume` | float | 0.3 | Volume of the cloaking sound. |
| `cannonSoundVolume` | float | 1 | Volume of the shoulder cannon's firing sound. |
| `glitchFrameRate` | float | 0.025 | Seconds between the random tint flickers of the cloaked bro's sprite and gun while scanning. Each gap is a random length between this and twice this. |
| `selfDestructSound` | string | sourced from bro | Warning beep played on each tick of the self-destruct countdown after the bro dies. On a bro whose `characterPreset` is `"Brodator"`, the game runs its own countdown with its own beep, so this field has no effect there. |
| `cloakingSound` | string | sourced from bro | Sound played when the cloak engages, and again when the scan pulse ends. |
| `lazerCannonSound` | string | sourced from bro | Sound played on each shoulder cannon shot, at `cannonSoundVolume`. |
| `stealthMaterial` | Material | sourced from bro | Body sheet used in place of your bro's own while your bro is in stealth. It uses the same frame layout as your `Sprite` sheet. |
| `stealthGunMaterial` | Material | sourced from bro | Gun sheet used in place of your bro's own while your bro is in stealth. It uses the same frame layout as the base bro's gun sheet. |
| `stealthOutlineMaterial` | Material | sourced from bro | Image of the outline drawn around your bro while it's in stealth. It uses the same frame layout as your `Sprite` sheet, with each frame at the same pixel position. |

If you leave out `stealthMaterial` and `stealthGunMaterial`, your bro uses the vanilla Brodator's stealth sheets even when it has its own `Sprite` and `GunSprite`, and the outline drawn in stealth is the vanilla Brodator's unless you set `stealthOutlineMaterial`. The HUD countdown sheets, cannon, search ring, laser sights and target markers come from the vanilla Brodator and can't be set.

The game doesn't draw `stealthMaterial` and `stealthGunMaterial` as pictures. While your bro is cloaked, the game uses them to distort the scene behind your bro. The scene shifts wherever the current frame has opaque pixels, and their colors set how far. Bright flat colors come out as a blocky jumble of scene pixels, so I'd start from copies of the vanilla Brodator's stealth sheets, `Predabro_Stealth_anim` and `Predabro_Stealth_gun_anim`, which you can [extract from the game](https://github.com/alexneargarder/BroforceMods/wiki/Extracting-Sprites-and-Sounds), and reshape them to fit your bro.

On a bro whose `characterPreset` is `"MrAnderbro"` or `"IndianaBrones"`, [[the game switches the bro back to its own body sheet|Specials-&-Melees#character-preset]]. So the stealth body sheet never shows on a `"MrAnderbro"` bro, though its gun still uses the stealth gun sheet. On an `"IndianaBrones"` bro the stealth body sheet stays off from the first switch back until the stealth ends.

On a bro whose `characterPreset` isn't `"Brodator"`, the bro's own gun ignores the fire button while the bro is dead, and a fire press after the countdown's second beep sets off the self-destruct early. Even a bro that can't gib respawns after it.

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.speed` | 700 |

`projectile.name` is unset, so the cannon fires The Brodator's own bullet prefab. Set it to any value from [[Projectile Names]] to fire a different projectile.

The bullet spawns at the shoulder cannon and flies at the locked target at `projectile.speed`, so `projectile.offsetX`, `projectile.offsetY`, and `projectile.speedY` have no effect on this preset.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
