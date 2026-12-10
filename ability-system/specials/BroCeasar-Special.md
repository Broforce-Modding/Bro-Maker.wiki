> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Caesar
- **Preset for JSON:** `"BroCeasar"`

## JSON

Minimum configuration, every field left at default:

```json
{
  "special": {
    "preset": "BroCeasar"
  }
}
```

An example with some values overridden:

```json
{
  "special": {
    "preset": "BroCeasar",
    "shockwaveFireRate": 0.05,
    "shockwaveRange": 120,
    "createWavesInAir": true
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported, along with [[the shockwave shared fields|Common-Ability-Options#shockwave-shared-fields]]. Of those, `instantUse`, `deactivateGun`, `frameRate`, `blockMovement`, `throwSounds`, `specialAttackSounds`, `jumpForceDashing`, `blastForceDashing` and `pressSpecialSoundVolume` have no effect here. The press always uses `jumpForceNormal` and `blastForceNormal`, dashing or not, and plays no sound. The fields unique to this preset are in the table below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `shockwaveProjectile` | Projectile | sourced from bro | Projectile fired backward during the shockwave dash. Its recoil thrusts the bro forward. |
| `shockwaveFireRate` | float | 0.033 | Seconds between consecutive shockwave bullets. On a bro whose `characterPreset` is `"BroCeasar"`, the minigun's own `fireRate` times them instead. |
| `shockwaveAttackSoundVolume` | float | 0.3 | Volume of the attack sound played for each bullet. |
| `shockwaveBoostDuration` | float | 0.4 | Seconds the shockwave dash keeps firing after the special is pressed. |
| `shockwaveProjectileSpeed` | float | 400 | Base speed of each shockwave bullet. The bullet flies backward at 0.75 times this value and downward at 0.75 times that, so 400 gives 300 back and 225 down. |
| `shockwaveProjectileOffsetX` | float | -16 | Horizontal spawn offset of each shockwave bullet, applied along the bro's facing direction. |
| `shockwaveProjectileOffsetY` | float | 10 | Vertical spawn offset of each shockwave bullet. |
| `spinGunColumn` | int | 3 | First of the `spinGunFrameCount` gun sprite columns the minigun spin cycles through while the shockwave dash fires. The special hides the gun on each of its animation frames, as Bro Caesar's does, so you only see a spin column when other code, such as your bro's own, brings the gun out during the dash, and only until the special's next animation frame. The last spin column also shows for a moment when the special ends before the recoil after the dash reaches its first column. |
| `spinGunFrameCount` | int | 4 | Number of gun sprite columns in the minigun spin, seen as the `spinGunColumn` row describes. |
| `spinGunFrameRate` | float | 0.0334 | Seconds each minigun spin column is held. The wind-down continues the spin's counters, so this also decides which wind-down column shows first and when. |
| `windDownGunColumn` | int | 7 | First of the `windDownGunFrameCount` gun sprite columns the minigun wind-down cycles through from the end of the recoil after the shockwave dash. They show after the special ends, between your bro's own gun draws. |
| `windDownGunFrameCount` | int | 2 | Number of gun sprite columns in the minigun wind-down. |
| `windDownGunFrameRate` | float | 0.0667 | Time each minigun wind-down column is shown. The column timer counts seconds multiplied by the wind-down seconds left, so the columns change more slowly as the wind-down runs out. |
| `windDownDuration` | float | 1.5 | Seconds the minigun wind-down lasts, counted from the end of the recoil after the shockwave dash, if the bro doesn't fire after the special. |
| `shockwaveGunRow` | int | 0 | Gun sprite row of the minigun spin, recoil and wind-down columns. |

On a bro whose `characterPreset` isn't `"BroCeasar"`, the bro's own fire pauses during the special, and the special draws the gun itself from row `shockwaveGunRow` of your bro's gun sprite sheet. While the shockwave dash fires, it loops through the `spinGunFrameCount` columns starting at `spinGunColumn` and holds each one for `spinGunFrameRate` seconds. Right after the dash it draws the recoil, which is always columns 2, 1 and 0 of that row.

The special hides the gun on each of its animation frames until it ends, as Bro Caesar's does, and the dash stops firing when the special ends. So during the dash you only see the spin when other code, such as your bro's own, brings the gun out, and only until the special's next animation frame hides it again. The recoil gets drawn whether the special is still running or not, and the spin's last column stays drawn until the recoil's first column. So if the special ends before the recoil is over, the rest of the recoil shows. If it ends before the recoil's first column, the spin's last column shows for a moment first. With the default values the special always outlasts the recoil, but raising `shockwaveBoostDuration` past the special's length shows the spin's last column for a moment and then the recoil. Values that shorten the special, such as a lower `endFrame`, can do the same. A bro whose `characterPreset` is `"SnakeBroskin"` and ends a glide during the dash shows a moment of the spin and no recoil, and so does one whose `characterPreset` is `"Broden"` and whose teleport ends during the dash.

Then, as the barrel spins down, the special draws the `windDownGunFrameCount` columns starting at `windDownGunColumn` one after another, at the pace `windDownGunFrameRate` sets, for up to `windDownDuration` seconds from the end of the recoil. The wind-down ends early if the bro fires. Outside the cases above, these wind-down columns are all a player sees of the minigun, after the special ends and between your bro's own gun draws. The wind-down continues the spin's counters, so `spinGunFrameRate` also decides which wind-down column shows first and when.

By default the gun follows Bro Caesar's minigun layout, columns 3 to 6 of the first row while the dash fires, then columns 7 and 8 for up to 1.5 seconds as the barrel spins down. If your bro's `characterPreset` is `"BroCeasar"`, the game animates the minigun itself, so the spin, wind-down and `shockwaveGunRow` fields have no effect.

### Preset defaults

| Field | Default |
|-------|-------|
| `createWavesInAir` | `false` |
| `jumpForceNormal` | 230 |
| `blastForceNormal` | 140 |
| `slowFrame` | 3 |

## Animation defaults

This preset uses [[the shockwave animation defaults|Common-Ability-Options#shockwave-animation-defaults]].
