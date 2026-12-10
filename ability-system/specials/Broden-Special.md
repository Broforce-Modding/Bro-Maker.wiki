> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Broden
- **Preset for JSON:** `"Broden"`

## JSON

Minimum configuration, with every field left at its default:

```json
{
  "special": {
    "preset": "Broden"
  }
}
```

An example with a few overrides:

```json
{
  "special": {
    "preset": "Broden",
    "dashSpeed": 300,
    "dashDuration": 0.4,
    "explosiveEndDamage": 20
  }
}
```

## Fields

All [[common ability options|Common-Ability-Options]] apply except `animationRow`, `animationColumn`, `animationFrameCount`, `frameRate`, `triggerFrame`, `instantUse`, `blockMovement` and `deactivateGun`, which have no effect because the special dashes as soon as you press it, without the standard special animation. It also never plays `throwSounds` or `attackSounds`. The fields unique to this preset are below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `dashSpeed` | float | 240 | Horizontal speed during the dash. |
| `dashDuration` | float | 0.5 | Longest the dash lasts in seconds. It ends sooner when it hits terrain after its first 0.2 seconds. |
| `dashCooldown` | float | 0.55 | Minimum seconds from the start of one dash to the start of the next, so a value below `dashDuration` lets a press restart the dash before it ends. |
| `specialSoundVolume` | float | 0.7 | Volume of the sound played when the dash starts. |
| `deflectRange` | float | 16 | Radius within which incoming projectiles are deflected during the dash. |
| `terrainDamage` | int | 3 | Damage dealt to terrain per dash tick. |
| `explosiveEndDamage` | int | 15 | Damage dealt to terrain by the explosion at the end of the dash. |
| `explosiveEndRange` | float | 24 | Diameter of the terrain the end-of-dash explosion damages, in world units. |
| `impaleRange` | float | 8 | Horizontal and vertical reach of the check for the next enemy to impale. |
| `impaleSearchAhead` | float | 12 | How far ahead of the bro the check for the next impale target looks. |
| `sliceVolume` | float | 0.7 | Volume of `special2Sounds` when the dash ends with at least one unit impaled. The sound plays at twice this value. |
| `special2Sounds` | string[] | sourced from bro | Sound played when the dash ends with at least one unit impaled. |
| `postDashXIBlast` | float | -170 | Horizontal push given to the bro when the dash ends, along its facing direction, so a negative value pushes it backward. |
| `postDashSpinUpTime` | float | 0.11 | Duration of the upward spin-up phase after the dash ends. |
| `spinSpriteColumn` | int | 11 | Sprite sheet column of the dash frame and of the leftmost frame of the airborne spin after the dash. |
| `spinSpriteRow` | int | 9 | Sprite sheet row of the single frame held during the dash. |
| `spinJumpSpriteRow` | int | 10 | Sprite sheet row for the airborne spin animation after the dash. |
| `spinFrameRate` | float | 0.025 | Seconds per frame of the airborne spin animation. |
| `spinFrameCount` | int | 10 | Number of frames in the airborne spin animation. |

## Animation defaults

This preset has no animation defaults, since none of the common animation fields apply to it. The dash and the spin after it take their frames from the spin fields in the table above. If your bro starts a teleport during the dash, from the `"Broden"` passive or on a bro whose `characterPreset` is `"Broden"`, the teleport draws its own frames until it ends, as Broden's does.
