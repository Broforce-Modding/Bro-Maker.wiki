> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Ash Brolliams
- **Preset for JSON:** `"AshBrolliams"`

## JSON

Minimum configuration, with everything at its default:

```json
{
  "special": {
    "preset": "AshBrolliams"
  }
}
```

And with a few overrides:

```json
{
  "special": {
    "preset": "AshBrolliams",
    "rampageDuration": 7.0,
    "chainsawDamage": 2,
    "panicRange": 80
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] work on this preset except `throwSounds`, `attackSounds` and `specialAttackSounds`, which it never plays. The rampage shows the gun, so `deactivateGun` only hides it when there's no rampage running. These fields are specific to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `rampageDuration` | float | 5.5 | How long the rampage lasts in seconds. |
| `rampageDamageRate` | float | 0.03334 | Seconds between chainsaw damage ticks during the rampage. |
| `chainsawDamage` | int | 1 | Damage per chainsaw tick against units. |
| `chainsawRange` | float | 16 | Horizontal hit range of the chainsaw sweep. |
| `chainsawYRange` | float | 16 | Vertical hit range of the chainsaw sweep. |
| `chainsawHitXI` | float | 70 | Horizontal impulse applied to units hit by the chainsaw. |
| `chainsawHitYI` | float | 70 | Vertical impulse applied to units hit by the chainsaw. |
| `deflectRange` | float | 20 | Radius in which incoming projectiles get deflected during the rampage. |
| `panicRange` | float | 64 | Horizontal radius in which nearby enemies get panicked each tick. |
| `panicYRange` | float | 16 | Vertical radius in which nearby enemies get panicked each tick. |
| `panicDuration` | float | 0.5 | How long each panicked enemy stays panicked. |
| `groundDamage` | int | 3 | Damage dealt to terrain per chainsaw tick. |
| `doodadDamage` | int | 3 | Damage dealt to doodads per chainsaw tick. |
| `speedForwardMultiplier` | float | 1.6 | Speed multiplier while moving in the facing direction during the rampage. |
| `speedDefaultMultiplier` | float | 1.3 | Speed multiplier while no direction is held during the rampage, when the bro runs forward on its own. |
| `endInvulnerableTime` | float | 0.5 | How long the bro stays invulnerable once the rampage ends. |
| `bloodyAvatarThreshold` | int | 15 | The HUD avatar switches to the bloody sprite on red-blood chainsaw hit `bloodyAvatarThreshold` + 2, which is the 17th hit at the default. |
| `rampageGunColumn` | int | 11 | Sprite sheet column of the first rampage gun animation frame. |
| `rampageGunRow` | int | 0 | Sprite sheet row of the rampage gun animation. |
| `rampageGunHitOffset` | int | 3 | Column offset added to the rampage gun animation while the latest chainsaw damage tick hit a unit. |
| `rampageGunFrameCount` | int | 4 | Number of frames in the rampage gun animation. |
| `rampageGunFrameRate` | float | 0.02 | Delay before the rampage gun animation advances a frame. This delay only counts down on updates where the bro's own animation changes frame, so each gun frame lasts longer than this many seconds, and the gun never animates faster than the bro does. |
| `effortSounds` | string[] | sourced from bro | Effort sound played on each chainsaw damage tick that hits a unit. |
| `chainsawStart` | string | sourced from bro | Chainsaw start-up clip, played once when the rampage begins. |
| `chainsawSpin` | string | sourced from bro | Chainsaw running clip, looped from when `chainsawStart` finishes until the rampage ends. Its pitch rises while the chainsaw is hitting units. |
| `chainsawWindDown` | string | sourced from bro | Chainsaw wind-down clip, played once when the rampage ends if the running clip is still playing. |
| `bloodyAvatar` | Material | sourced from bro | Material the HUD avatar switches to after enough red-blood hits. |

On a bro whose `characterPreset` isn't `"AshBrolliams"`, the bro's own gun ignores the fire button for the whole rampage.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `frameRate` | 0.0334 |
| `triggerFrame` | 4 |
