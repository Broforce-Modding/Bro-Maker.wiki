> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Time Bro
- **Preset for JSON:** `"TimeBro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "TimeBro"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "TimeBro",
    "timeBoostDuration": 3,
    "timeScale": 0.25,
    "soundVolume": 0.9
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds`, `attackSounds` and `specialAttackSounds`, which this preset never plays. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `timeBoostDuration` | float | 2 | How many seconds of slowed game time the slow motion lasts. In real seconds that's about this value divided by `timeScale`. |
| `heroBoostDuration` | float | 2.3 | How long the other players' bros keep their pace through the slow motion, counted at 1.4 times the slowed game time. The owner always keeps its pace, so this does nothing in deathmatch and Bro Down, where only the owner gets the boost. |
| `colorShiftDuration` | float | 2.2 | How many seconds of slowed game time the color shift lasts, about this value divided by `timeScale` in real seconds. |
| `timeScale` | float | 0.35 | Time scale applied to the game during bullet time. |
| `soundPitch` | float | 0.5 | Audio pitch applied during bullet time. |
| `soundVolume` | float | 0.7 | Playback volume for the special activation sound. |
| `yeahSoundThreshold` | float | 6 | Remaining high-five boost time at which the "yeah" sound plays. |
| `yeahSoundVolume` | float | 0.4 | Playback volume for the "yeah" sound. |
| `special3Sounds` | string[] | sourced from bro | Sound played on special activation. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
