> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brofessional
- **Preset for JSON:** `"TheBrofessional"`

## JSON

Minimum configuration, everything left at its default:

```json
{
  "special": {
    "preset": "TheBrofessional"
  }
}
```

With the spawn offsets overridden:

```json
{
  "special": {
    "preset": "TheBrofessional",
    "spawnOffsetX": 8,
    "spawnOffsetY": 12
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] work with this preset except `deactivateGun`, which has no effect because the special always hides the gun. The preset never plays `throwSounds`, `attackSounds` or `specialAttackSounds` either, and the frame at `triggerFrame` lasts 0.2 seconds longer than `frameRate`. The fields unique to it are below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `spawnOffsetX` | float | 5 | Horizontal spawn offset of the targeting wave from the bro. |
| `spawnOffsetY` | float | 9 | Vertical spawn offset of the targeting wave from the bro. |

The targeting wave isn't a projectile, so the preset has no `projectile` object. Its spawn position comes from the `spawnOffsetX` and `spawnOffsetY` fields.

When the special's animation ends, the special-ammo icons hide and the HUD face plays the 64-pixel-wide frames at 128, 192, 256, 320, 384 and 448 pixels from the left of your bro's avatar image. For those faces to show, your avatar needs the same layout as The Brofessional's. With any other layout the HUD shows whatever the image has at those positions, which can be an empty or wrong face, and the icons still hide. A bro whose `characterPreset` is `"TheBrofessional"` does the same with the game's own special.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 25 |
| `animationFrameCount` | 7 |
| `triggerFrame` | 4 |

`animationRow` and `frameRate` aren't set, so the [[common defaults|Common-Ability-Options#animation-all-abilities]] apply.
