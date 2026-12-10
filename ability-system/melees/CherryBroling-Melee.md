> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Cherry Broling
- **Preset for JSON:** `"CherryBroling"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "CherryBroling"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "CherryBroling",
    "enableSomersault": false,
    "damage": 10
  }
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `jumpingAnimationRow`, `jumpingAnimationColumn`, `hitFrameCounterDelay`, `attackOnFollowUpFrames`, `meleeHitSounds`, `missSounds` and `meleeHitTerrainSounds`, which it never reads. If your bro's `characterPreset` is `"CherryBroling"` and your bro doesn't have a Cherry Broling special attached, a kick that connects restarts the bro's own somersault, so `somersaultAnimationRow`, `somersaultAnimationColumn`, `somersaultFrameCount` and `somersaultFrameRate` don't do anything on that bro. In the air the kick holds on frame `endFrame` until the bro lands, which means `endFrame` only ends the melee on the ground. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternateMeleeMissSounds` | string[] | sourced from bro | Sounds played on each frame of the kick's hit window (`hitFrame` up to the frame before `endFrame`) that hits nothing. |
| `enableSomersault` | bool | true | Whether a successful kick triggers the airborne somersault animation. |
| `somersaultAnimationRow` | int | 8 | Sprite sheet row for the somersault animation. |
| `somersaultAnimationColumn` | int | 0 | Starting column of the somersault animation. |
| `somersaultFrameCount` | int | 11 | Number of somersault animation frames played. |
| `somersaultFrameRate` | float | 0.04 | Seconds per somersault frame. |

## Animation defaults

`frameRate` times the frames from `hitFrame` up to the frame before `endFrame` until the kick connects. The other frames run at 0.025 seconds per frame.

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 18 |
| `animationFrameCount` | 12 |
| `frameRate` | 0.0167 |
| `damage` | 8 |
| `damageType` | `"Knifed"` |
| `hitRangeX` | 10 |
| `hitRangeY` | 24 |
| `hitOffsetX` | 8 |
| `hitOffsetY` | 8 |
| `knockbackX` | 200 |
| `knockbackY` | 500 |
| `hitFrame` | 9 |
| `restartFrame` | 10 |
| `endFrame` | 14 |
