> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Snake Broskin
- **Preset for JSON:** `"SnakeBroskin"`

## JSON

Minimum configuration, with everything at default:

```json
{
  "special": {
    "preset": "SnakeBroskin"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "SnakeBroskin",
    "fadeToHoloDuration": 0.5,
    "teleportExplosionDamage": 30,
    "teleportExplosionRange": 24,
    "grenade": {
      "throwForceX": 260,
      "throwForceY": 180
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `deactivateGun`, which has no effect because the special always hides the gun. The preset never plays `attackSounds` or `specialAttackSounds` either. When the bro teleports, the flip it does before appearing at the hologram uses the preset's `flip` fields. So `animationRow`, `animationColumn` and `frameRate` only drive a press that doesn't teleport, and the frames after `triggerFrame` once the bro is at the hologram. The fields below are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `grenade` | [[GrenadeConfig\|Grenade-Config]] | see below | Grenade used as the hologram decoy. |
| `throwSoundVolume` | float | 0.4 | Playback volume for the hologram throw sound. |
| `teleportSoundVolume` | float | 0.4 | Playback volume for the teleport arrival sound. |
| `fadeToHoloDuration` | float | 0.75 | Seconds the bro stays hidden before it appears at the hologram. |
| `teleportExplosionDamage` | int | 20 | Damage dealt to nearby enemies on teleport arrival. |
| `teleportExplosionRange` | float | 16 | Radius of the teleport arrival explosion, in world units. |
| `flipAnimationRow` | int | 11 | Sprite sheet row for the flip-off animation. |
| `flipAnimationColumn` | int | 25 | Starting sprite sheet column for the flip-off animation. |
| `flipAnimationFrameCount` | int | 5 | Number of sprite sheet columns the flip-off steps through. It holds the last one until the animation ends. |
| `flipFrameRate` | float | 0.075 | Duration of each flip-off animation frame, in seconds. |
| `holoTrailRow` | int | 11 | Row of the `hologramMaterial` sheet the teleport after-image is cut from. |
| `holoTrailColumn` | int | 28 | Column of the `hologramMaterial` sheet the teleport after-image is cut from. |
| `holoTrailFadeM` | float | 1.5 | Opacity multiplier of the teleport after-image, which fades from this value to 0 over `holoTrailMaxLife`. |
| `holoTrailMaxLife` | float | 1 | Lifetime of the teleport after-image, in seconds. |
| `special2Sounds` | string[] | sourced from bro | Sound played on teleport arrival. |
| `hologramMaterial` | Material | sourced from bro | Material the fading after-image is drawn with while teleporting. |

### Grenade defaults

| Field | Default |
|-------|---------|
| `grenade.name` | `"Hologram"` |

Every other [[grenade field|Grenade-Config#fields]] keeps the standard grenade default. The bro teleports to the hologram, so the special always throws exactly one and `grenade.count` and `grenade.spread` do nothing on this preset. The `"Hologram"` grenade never explodes, so `grenade.damage` does nothing unless `grenade.name` names another grenade. If `grenade.name` names a grenade that isn't a hologram, it's thrown and no teleport follows.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `frameRate` | 0.0334 |
| `triggerFrame` | 4 |
