> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Desperabro
- **Preset for JSON:** `"Desperabro"`

## JSON

Minimum config, with every field left at its default:

```json
{
  "melee": {
    "preset": "Desperabro"
  }
}
```

With a couple of fields overridden:

```json
{
  "melee": {
    "preset": "Desperabro",
    "damage": 6,
    "knockbackX": 250
  }
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `alternateMeleeHitSounds`, which it never reads. Fields unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `kickDoorRange` | float | 24 | Range of the swing's door kick. |
| `hitSoundVolume` | float | 0.7 | Volume of the melee hit sound. |
| `missSoundVolume` | float | 0.7 | Volume of the miss sound played at the start of every swing. |

## Animation defaults

`frameRate` times frames 2 and 3 of the swing only. The other frames run at 0.025 seconds per frame.

| Field | Default |
|-------|---------|
| `animationRow` | 1 |
| `animationColumn` | 25 |
| `animationFrameCount` | 7 |
| `frameRate` | 0.0125 |
| `jumpingAnimationRow` | 6 |
| `jumpingAnimationColumn` | 17 |
| `hitFrame` | 3 |
| `hitFrameCounterDelay` | 0.066 |
| `restartFrame` | 3 |
| `endFrame` | 7 |
| `attackOnFollowUpFrames` | true |
