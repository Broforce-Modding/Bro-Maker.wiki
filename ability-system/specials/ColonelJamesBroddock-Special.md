> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Colonel James Broddock
- **Preset for JSON:** `"ColonelJamesBroddock"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "ColonelJamesBroddock"
  }
}
```

And with a few overrides:

```json
{
  "special": {
    "preset": "ColonelJamesBroddock",
    "grenade": {
      "throwForceX": 300,
      "throwForceY": 80
    },
    "momentumX": 0.6
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] work with this preset except `instantUse`, `deactivateGun`, `animationRow` and `animationColumn`, which have no effect because the special always plays its animation, and that animation only moves the gun sprite, with the gun shown. The preset never plays `throwSounds` or `specialAttackSounds` either. The fields unique to it are below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `grenade` | [[GrenadeConfig\|Grenade-Config]] | see below | Grenade launched during the special. |
| `momentumX` | float | 0.45 | Fraction of the bro's current horizontal velocity added to the throw speed. |
| `momentumY` | float | 0.3 | Fraction of the bro's current upward velocity added to the throw speed. |
| `attackSoundVolume` | float | 0.4 | Volume of the throw attack sound. |
| `pressGunFrame` | int | 4 | Gun sprite frame the gun's recoil counts down from, starting on the same press that starts the throw animation. |
| `throwGunColumn` | int | 5 | Gun sprite column the throw animation counts down from, one column per frame. |
| `throwGunRow` | int | 0 | Row of your bro's own gun sprite sheet the throw animation draws from, and the row of the recoil. On a bro whose `characterPreset` is `"ColonelJamesBroddock"`, the recoil plays on the first gun row whatever this is set to. |

Every step of the throw is drawn from row `throwGunRow` of your bro's own gun sprite sheet, which is row 0 unless you set it. The throw shows whatever that row holds, so on a sheet laid out like Xebro's, where the first row is his sword swing, the throw shows a sword swing. If your bro has its own gun art, add a row to its sheet for the throw and point `throwGunRow` at it. A copy of its resting cell in columns 0 to `throwGunColumn` is enough.

### Grenade defaults

| Field | Default |
|-------|---------|
| `grenade.name` | `"Cluster"` |
| `grenade.offsetX` | 6 |
| `grenade.offsetY` | 10 |
| `grenade.throwForceX` | 200 |
| `grenade.throwForceY` | 95 |
| `grenade.duckOffsetX` | 6 |
| `grenade.duckOffsetY` | 7 |
| `grenade.duckThrowForceX` | 60 |
| `grenade.duckThrowForceY` | 25 |

The ducking throw treats `grenade.duckThrowForceX` as an absolute speed. Raising `grenade.throwForceX` won't make the ducking throw travel any further.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationFrameCount` | 6 |
| `triggerFrame` | 0 |
| `frameRate` | 0.0334 |
