> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Boondock Bros
- **Preset for JSON:** `"BoondockBros"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "BoondockBros"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "BoondockBros",
    "enragedDuration": 4,
    "enragedSpeedMultiplier": 1.75,
    "enragedFireRateDivisor": 3
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds`, `attackSounds` and `specialAttackSounds`, which this preset never plays. The fields below are unique to this preset.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `enragedDuration` | float | 5.6 | Seconds the owner stays enraged after losing a companion. |
| `enragedSpeedMultiplier` | float | 1.5 | Speed multiplier applied to the owner while enraged. |
| `enragedFireRateDivisor` | float | 4 | Divisor applied to the owner's fire rate while enraged. |
| `enragedInvulnerableTime` | float | 1 | How long the owner is invulnerable when it becomes enraged outside deathmatch. |
| `enragedDeathMatchInvulnerableTime` | float | 0.01 | How long the owner is invulnerable when it becomes enraged in deathmatch. |
| `enragedShakeDuration` | float | 0.6 | Seconds at the start of the enraged state during which the owner shakes in place. |
| `enragedShakeRadius` | float | 1 | Radius of the enraged shake. |
| `enragedTintColor` | Color | (0.5, 0.1, 0.1, 1) | Tint applied to the owner while enraged. Its red channel pulses. Set it in any [[Color form\|Creating-a-Bro-Via-a-JSON-File#handled-types]]. |
| `enragedTintPulseAmount` | float | 0.33 | Amount the enraged tint's red channel pulses by. |
| `enragedTintPulseRate` | float | 25 | Speed of the enraged tint pulse. |
| `avatar1` | Material | sourced from bro | Your bro's HUD avatar in double-avatar mode, shown in place of your `Avatar`. The image uses the same layout as your `Avatar` image. |
| `avatar2` | Material | sourced from bro | The companion's HUD avatar, shown beside yours in double-avatar mode. The image uses the same layout as your `Avatar` image. |

If you leave out `avatar1` and `avatar2`, the HUD shows the vanilla Boondock Bros' faces in place of your `Avatar`. The companions themselves are always vanilla Boondock Bros.

On any owner other than a native Boondock Bro, the ability spawns the free trailing companion and switches the HUD to double-avatar mode as soon as it activates. A native Boondock Bro gets both from the game already. The first special press summons the Connolly companion, and if the trailing companion is ever lost, the next press brings it back instead. When either companion dies, the owner gets enraged for `enragedDuration` seconds. It moves and fires faster, is invulnerable for a moment and has a pulsing red tint, and it shakes in place for the first `enragedShakeDuration` seconds. A native Boondock Bro gets the game's own rage with fixed values instead, so none of the enraged fields in the table do anything there.

On any owner other than a native Boondock Bro, dying while the trailing companion is still alive switches you to that companion without costing a life. Falling out of the level's bounds doesn't switch you and costs a life as usual. Once you've switched, nothing that happens to the first bro's body costs a life, falling out of bounds included, unless a Broniversal Soldier revive blast brings it back as your bro. The blast only does that while you have no living bro. The companions also leave when the bro gets swapped out, as the game makes them do for a native Boondock Bro. On any bro, the companions ride ziplines and teleport with your bro on a level's Teleport Bros event.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `frameRate` | 0.0334 |
| `triggerFrame` | 4 |
