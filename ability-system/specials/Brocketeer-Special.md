> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brocketeer
- **Preset for JSON:** `"Brocketeer"`

## JSON

Minimum configuration, everything at its default:

```json
{
  "special": {
    "preset": "Brocketeer"
  }
}
```

An example that overrides a few of the dive values:

```json
{
  "special": {
    "preset": "Brocketeer",
    "blastDamage": 35,
    "blastRange": 100,
    "suspendedAirdashDelayTime": 0.3
  }
}
```

## Fields

All [[common ability options|Common-Ability-Options]] apply except `animationRow`, `animationColumn`, `animationFrameCount`, `frameRate`, `triggerFrame`, `instantUse`, `blockMovement` and `deactivateGun`, which have no effect because the special dives as soon as you press it, without the standard special animation. It plays `specialAttackSounds` when the dive commits and never plays `throwSounds` or `attackSounds`. The fields unique to this preset are below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `downSlamInvulnerabilityTime` | float | 0.33 | Seconds the bro stays invulnerable after the dive lands on the ground. |
| `blastDamage` | int | 25 | Damage dealt to enemies within `blastKillRange` of the dive impact. |
| `blastRange` | float | 80 | Radius of the dive impact blast. Enemies inside it but beyond `blastKillRange` are only knocked back. |
| `blastKillRange` | float | 30 | Radius within which the dive impact blast damages enemies, up to `blastRange`. |
| `blastForce` | float | 300 | Knockback force pushing enemies away from the dive impact's center. The blast also knocks back other players' bros and other friendly units in range, but never your bro. |
| `blastYI` | float | 380 | Upward impulse added to the dive impact's knockback. |
| `blastGroundDamage` | int | 15 | Damage dealt to ground tiles on dive impact. |
| `blastGroundRange` | float | 36 | Diameter of the ground the dive impact damages, in world units. |
| `dashDamage` | float | 2 | Damage per hit dealt to enemies the bro touches through the whole dive, hang included. The fractional part is dropped, so 0.5 deals 0. |
| `dashDamageRate` | float | 0.025 | Seconds between the dive's damage ticks. |
| `dashDamageRange` | float | 9 | Radius of each of the dive's damage checks, in world units. |
| `suspendedAirdashDelayTime` | float | 0.45 | Maximum seconds the bro spends in the suspended hang before the dive commits on its own. 0 or below commits the dive right away. |
| `enableStampAnimation` | bool | true | When true, plays the stamp landing animation after a ground impact. |
| `stampAnimationRow` | int | 8 | Sprite sheet row of the stamp animation played after the dive lands. |
| `stampAnimationStartColumn` | int | 6 | Sprite sheet column of the stamp animation's first frame. |
| `stampAnimationFrameCount` | int | 4 | Number of stamp animation columns. Frames past the last column hold it. |
| `stampAnimationEndFrame` | int | 8 | The stamp animation ends when it reaches this frame, counting from -3 at the landing, so the last frame shown is the one before it. The animation stops at this frame or 0.6 seconds after landing, whichever comes first. |
| `stampFrameRate` | float | 0.09 | Seconds each stamp animation frame is held. |
| `dashBlastSoundVolume` | float | 0.5 | Volume of the dive impact sound, `special2Sounds`. |
| `airdashSoundVolume` | float | 0.5 | Volume of `specialAttackSounds`, played when the dive commits. |
| `jetpackLiftSound` | string | sourced from bro | Jetpack sound played from activation until the dive commits. |
| `jetpackDiveSound` | string | sourced from bro | Jetpack sound that replaces the lift sound when the dive commits. |
| `jetpackSideDirection` | Vector3 | (160, -330, 0) | Jetpack direction when jumping while holding left, with the x component negated when holding right. Set it in any [[Vector3 form\|Creating-a-Bro-Via-a-JSON-File#handled-types]]. It only aims the jetpack flames drawn while the dive hangs, and gives no thrust. With the `Brocketeer` passive, the passive's own `jetpackSideDirection` applies instead. |
| `special2Sounds` | string[] | sourced from bro | Sound played on dive impact. |

On a bro whose `characterPreset` is `"Brocketeer"`, only a dive that ends on the ground uses `blastDamage`, `blastRange`, `blastKillRange`, `blastForce`, `blastYI`, `blastGroundDamage`, `blastGroundRange`, `dashBlastSoundVolume` and `special2Sounds`. A dive that ends against a wall makes the game's own blast with its fixed values.

A fire press ends the dive on a bro whose `characterPreset` is `"BroctorDeath"`, `"BroLee"` or `"TheBrode"`.

## Animation defaults

This preset has no defaults for the common animation fields, since none of them apply to it. Once the dive commits, the game's own downward airdash animation hides the gun and draws columns 3 to 5 of row 8 of your bro's sprite sheet, or column 2 of row 6 on a bro whose `characterPreset` is `"BroLee"`. None of this preset's fields change those cells. With the [[BroLee airdash passive|Airdash-Passive#brolee]], the dive's fast fall draws that passive's `downDashColumn` on its `animationRow` instead, unless its `enableCustomAirdashAnimation` is false. After the dive lands on the ground, the stamp landing animation draws from `stampAnimationStartColumn` on `stampAnimationRow`, which is columns 6 to 9 of row 8 by default. The stamp fields in the table above move it, and setting `enableStampAnimation` to false turns it off.

The Brocketeer's own sheet has frames in these cells. If your sheet has nothing there, like Rambro's, your bro isn't drawn from the moment the dive commits until the stamp ends, and only the dive's smoke and flames show. To show your bro, paint dive frames into the cells the dive draws, and either paint stamp frames into the cells the stamp fields point at or set `enableStampAnimation` to false.
