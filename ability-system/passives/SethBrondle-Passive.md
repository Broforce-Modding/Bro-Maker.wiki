> This page describes BroMaker 2.7.0, which isn't released yet.

Press jump again in the air to start hovering, and press it once more to stop. After a hover ends you can't start another one until you land, slide down a wall, grab a ladder, hang from a ceiling or do a chimney flip. An airdash ends the hover, and you can't start a hover during a dash. Both hold for the bro's own airdash and for an [[airdash passive|Airdash-Passive]], whether that passive comes before or after this one in `passives`.

- **Source bro:** Seth Brondle
- **Preset for JSON:** `"SethBrondle"`

## JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "SethBrondle"
    }
  ]
}
```

With a couple of overrides:

```json
{
  "passives": [
    {
      "preset": "SethBrondle",
      "hoverDuration": 6,
      "expireYBoost": 80
    }
  ]
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]]. These fields are specific to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `hoverDuration` | float | 4 | Total hover time you get per jump, in seconds. |
| `yDampingRate` | float | 12 | How fast vertical speed decays while hovering. Each frame scales it by one minus this times the frame's length in seconds. |
| `xDampingIdle` | float | 5 | How fast horizontal speed is damped while hovering with no direction held. |
| `xDampingMoving` | float | 3 | How fast horizontal speed is damped while hovering with a direction held. |
| `initialYDampen` | float | 0.4 | Fraction of vertical speed kept when a hover starts while the bro is moving down. |
| `expireYBoost` | float | 40 | Upward speed added when a hover runs out of time, or when a stun or chimney flip ends it. |
| `cancelYBoost` | float | 90 | Upward speed added when you cancel the hover by pressing jump again. |
| `hoverClip` | string | sourced from bro | Looping sound played while hovering. Its pitch rises with horizontal speed. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 7 |
| `animationColumn` | 23 |
| `animationFrameCount` | 6 |
| `frameRate` | 0.033 |

If `animationFrameCount` is 0, it's raised to 6 with a warning, since the hover would have no frames to show.

## Conflicts

This passive [[conflicts with some passives and base bros|Passive-Presets#conflicts]].
