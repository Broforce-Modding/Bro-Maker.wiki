> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bronan
- **Preset for JSON:** `"Bronan"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "Bronan"
  }
}
```

The same special config with two overrides:

```json
{
  "special": {
    "preset": "Bronan",
    "shockwaveRange": 192,
    "jumpForceNormal": 250
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the shockwave shared fields|Common-Ability-Options#shockwave-shared-fields]] apply to this preset, but `instantUse`, `deactivateGun`, `frameRate`, `blockMovement`, `throwSounds` and `attackSounds` have no effect on it. It has no fields of its own.

Your bro doesn't grab ziplines during the special, whatever its `characterPreset` is.

## Animation defaults

This preset uses [[the shockwave animation defaults|Common-Ability-Options#shockwave-animation-defaults]].
