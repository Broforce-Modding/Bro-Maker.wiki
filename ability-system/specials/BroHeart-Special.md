> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bro Heart
- **Preset for JSON:** `"BroHeart"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BroHeart"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BroHeart",
    "heroBoostDuration": 8,
    "specialDuration": 9,
    "maxScareRadius": 128
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds`, `attackSounds` and `specialAttackSounds`, which this preset never plays. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `heroBoostDuration` | float | 5 | Length of the boost given to every living player's bro, counted at 1.2 times game time, or 1.4 times during slow motion. |
| `specialDuration` | float | 6.7 | Length of the freedom cry, counted in the bro's own time, which runs at 1.2 times game time while its own boost lasts, or 1.4 times during slow motion. |
| `initialScareRadius` | float | 24 | Starting radius of the enemy panic wave, centered on the bro of the first player still alive, which is your bro in single player. In deathmatch and Bro Down, each pulse also stuns the units the bro can damage, rival bros included, for 0.4 seconds. The stun reaches as far as the panic wave's radius after that pulse grows or shrinks it, centered on the bro itself. |
| `maxScareRadius` | float | 96 | Radius at which the panic wave stops growing. If the growth steps don't land on it exactly, the wave goes past it by less than `scareRadiusGrowth`. |
| `scareInterval` | float | 0.0667 | Time in seconds between successive panic pulses. |
| `scareRadiusGrowth` | float | 4 | Radius the panic wave grows by per pulse while expanding, and shrinks by while winding down. |
| `scareRadiusShrinkThreshold` | float | 2 | Remaining special time at which the panic radius starts shrinking instead of growing. |
| `shrinkRadius` | float | 32 | Radius the panic wave shrinks toward while it winds down. |
| `trailInterval` | float | 0.1 | Time in seconds between freedom-bubble trail effects. |
| `audioVolume` | float | 0.45 | Volume of the freedom cry audio source. |
| `audioPitch` | float | 0.87 | Pitch of the freedom cry at normal time scale. At any other time scale the pitch is this value plus 0.45 times the difference between `Time.timeScale` and 1. |
| `attack4SoundVolume` | float | 0.33 | Volume of the wind-down sound played `attack4SoundTime` before the freedom cry ends. |
| `attack4SoundPitch` | float | 0.9 | Pitch of the wind-down sound played `attack4SoundTime` before the freedom cry ends. |
| `attack4SoundTime` | float | 1.7 | Time before the end of the special at which the wind-down sound plays. |
| `bubbleLife` | float | 4 | Lifetime in seconds of the freedom bubble. |
| `attack4Sounds` | string[] | sourced from bro | Wind-down sounds played near the end of the special. |
| `special3Sounds` | string[] | sourced from bro | Freedom cry clips. One is picked at random when the bro spawns, and it plays once on each use. |

During the cry, the HUD face cycles through the frames at 128, 160, 192 and 224 pixels from the left of your bro's avatar image. Your avatar needs the vanilla Bro Heart's layout for those faces to show, otherwise the HUD shows whatever the image has at those positions, which can be an empty or wrong face. A bro whose `characterPreset` is `"BroHeart"` does the same with its own cry.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
