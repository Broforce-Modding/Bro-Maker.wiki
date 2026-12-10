> This page describes BroMaker 2.7.0, which isn't released yet.

Double-tap down to teleport the bro to a nearby enemy. If there's no enemy in range, the bro teleports a short way forward instead.

- **Source bro:** Broden
- **Preset for JSON:** `"Broden"`

## JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "Broden"
    }
  ]
}
```

With a couple of overrides:

```json
{
  "passives": [
    {
      "preset": "Broden",
      "doubleTapWindow": 0.25,
      "alertSuppressionTime": 1.0
    }
  ]
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]]. The forward half of the teleport shows `forwardFrameCount` columns starting at `animationColumn`. The reverse half ignores `animationColumn` and counts down from `reverseAnimationColumn`. `animationFrameCount` is the step the teleport ends on, and it's never earlier than the midpoint. The `midAnimationFrameSkip` steps skipped at the midpoint count toward it. With the defaults the reverse half ends on column 0, so if you lower `forwardFrameCount`, lower `animationFrameCount` by the same amount to keep it ending there. These fields are specific to this passive:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `doubleTapWindow` | float | 0.2 | Longest gap between two down presses that still counts as a double-tap, in seconds. |
| `teleportYBoost` | float | 160 | Upward speed the bro is set to at the midpoint of the teleport. |
| `reverseAnimationColumn` | int | 12 | Column the reverse half of the teleport counts down from. Its first `midAnimationFrameSkip` columns are skipped. |
| `forwardFrameCount` | int | 12 | Number of frames in the forward half of the teleport animation. |
| `midAnimationFrameSkip` | int | 5 | Number of frames skipped at the midpoint of the teleport animation. |
| `searchRangeNear` | float | 32 | How far ahead, and how far up or down, the close-range search looks for a mook to teleport to, in world units from a point 7 units ahead of the bro. A mook is also skipped when its distance ahead plus its distance up or down reaches this value plus 1, so the farther ahead a mook is, the closer it has to be to the bro's height. |
| `searchRangeFarX` | float | 90 | How far ahead the far-range search looks for a mook to teleport to, in world units from a point 7 units ahead of the bro. A mook is also skipped when its distance ahead plus its distance up or down reaches 1 more than the larger of this and `searchRangeFarY`. |
| `searchRangeFarY` | float | 44 | How far up or down the far-range search looks for a mook to teleport to, in world units from the bro's height. As long as it stays at or below `searchRangeFarX`, raising it doesn't change the cutoff on distance ahead plus distance up or down. |
| `alertSuppressionTime` | float | 0.5 | How long nearby mooks aren't alerted after a teleport, in seconds. |
| `teleportSounds` | string[] | sourced from bro | Sounds played when the teleport starts and when it ends. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 13 |
| `animationColumn` | 1 |
| `animationFrameCount` | 25 |
| `frameRate` | 0.025 |

## Conflicts

This passive [[conflicts with some passives and base bros|Passive-Presets#conflicts]].
