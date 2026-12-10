> This page describes BroMaker 2.7.0, which isn't released yet.

If you keep holding jump after a jump or wall jump, the bro hovers with a jetpack.

- **Source bro:** The Brocketeer
- **Preset for JSON:** `"Brocketeer"`

## JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "Brocketeer"
    }
  ]
}
```

With a couple of overrides:

```json
{
  "passives": [
    {
      "preset": "Brocketeer",
      "hoverDuration": 3,
      "enableBlastOffExplosion": false
    }
  ]
}
```

## Fields

The [[common ability options|Common-Ability-Options]] don't do anything on this preset. These are its own fields:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `hoverDuration` | float | 2.2 | Seconds of jetpack thrust you get from each jump while holding jump. It resets on every jump and wall jump. |
| `defaultHoverForce` | float | 0.09 | Base lift per jetpack tick, scaled by the vertical part of the jetpack direction. It applies while the bro's vertical speed is below 30. |
| `hoverSinForce` | float | 0.08 | Strength of the sine wobble added to `defaultHoverForce` while hovering. |
| `hoverSinStart` | float | 20 | Phase the hover wobble starts at on takeoff. It counts down toward 0 while hovering. |
| `hoverSinSpeed` | float | 12 | How fast the hover wobble's phase counts down while hovering. |
| `jetPackRate` | float | 0.04 | Time between jetpack thrust ticks. The ticks come faster while more hover time is left. |
| `blastOffYBoost` | float | 100 | Upward speed added when the `Brocketeer` special lifts the bro off the ground. An ordinary jump sets its own speed, so this doesn't affect it. |
| `enableBlastOffExplosion` | bool | true | When true, takeoff spawns a FlameWallExplosion at the bro's feet. |
| `jetpackSideDirection` | Vector3 | (160, -330, 0) | Jetpack direction while holding left. Holding right flips the sign of its x component. It takes any [[Vector3 form\|Creating-a-Bro-Via-a-JSON-File#handled-types]]. |
| `jetpackDownDirection` | Vector3 | (0, -370, 0) | Jetpack direction while holding neither left nor right. It takes the same forms as `jetpackSideDirection`. |
| `jetpackLiftSound` | string | sourced from bro | Looping sound played while the jetpack fires. |

## Animation defaults

This preset doesn't set or use any animation values.

## Conflicts

This passive [[conflicts with some passives and base bros|Passive-Presets#conflicts]].
