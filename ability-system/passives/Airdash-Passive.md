> This page describes BroMaker 2.7.0, which isn't released yet.

You can dash in a direction while you're in the air. This page covers two presets, `MrAnderbro` and `BroLee`. With either one you dash by pressing melee while holding a direction, and the two have different field values and animation. `MrAnderbro` can also dash when you press the dash button while holding a direction, or dash upward when you jump while holding a high five. You start a high five by pressing melee next to a villager or another player. `MrAnderbro`'s dash damages enemies along the way and explodes when it hits a wall, the ceiling or the ground, and the bro is invulnerable for a moment after a downward slam. `BroLee` doesn't do any of that. It shortens the upward dash, and on a bro whose `characterPreset` is `"BroctorDeath"` or `"TheBrode"` every dash lets the bro use its air attacks again, the same way Bro Lee's own dashes do. With either preset, pressing fire ends the dash on a bro whose `characterPreset` is `"BroctorDeath"`, `"BroLee"` or `"TheBrode"`. On a bro whose `characterPreset` is `"SnakeBroskin"` or `"SethBrondle"`, a dash closes the bro's own glider or ends its hover, the same as with the [[glider|SnakeBroskin-Passive]] and [[hover|SethBrondle-Passive]] passives.

## MrAnderbro

- **Source bro:** Mr. Anderbro
- **Preset for JSON:** `"MrAnderbro"`

### JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "MrAnderbro"
    }
  ]
}
```

With a couple of overrides:

```json
{
  "passives": [
    {
      "preset": "MrAnderbro",
      "airdashMaxTime": 0.4,
      "defaultAirdashDelay": 0.2
    }
  ]
}
```

### Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `animationColumn` and `animationFrameCount`, which do nothing here. The dash itself uses the game's airdash frames, so `animationRow` and `frameRate` only affect the landing stamp. These two timing fields are on both airdash presets:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `defaultAirdashDelay` | float | 0.15 | Seconds the bro hangs in the air charging up before a sideways airdash launches. |
| `airdashMaxTime` | float | 0.3 | How long a sideways airdash lasts, in seconds. An upward dash lasts 0.8 times this and a downward dash up to 5 times this. |

And these are this preset's other fields:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `horizontalDashDamage` | int | 1 | Damage dealt per tick during a sideways airdash. |
| `verticalDashDamage` | int | 3 | Damage dealt per tick during a downward airdash. An upward airdash only deals it while there are ticks left over from an earlier sideways or downward dash, and that only happens when that dash's frames ran longer than 1/30 of a second. |
| `dashDamageRange` | float | 9 | Hit radius of the per-tick dash damage, in world units. |
| `airdashFadeRate` | float | 0.05 | Minimum time between the fader trails spawned during a dash, in seconds. |
| `downSlamInvulnerabilityTime` | float | 0.36 | How long the bro is invulnerable after a downward dash slams into the ground, in seconds. |
| `enableStampAnimation` | bool | true | When true, landing from a downward airdash plays a stamp from row `animationRow`, using the stamp columns below. |
| `stampAnimationStartColumn` | int | 6 | Column on row `animationRow` where the landing stamp after a downward airdash starts. |
| `stampAnimationFrameCount` | int | 4 | Number of frames in the landing stamp. |
| `stampAnimationEndFrame` | int | 8 | Frame where the landing stamp ends and the idle animation takes over. Frames count from -3 at the landing, and the last stamp frame shown is the one before this. |
| `stampDuration` | float | 0.4 | Maximum time the landing stamp shows, in seconds. It ends sooner if it reaches frame `stampAnimationEndFrame`. |
| `blastDamage` | int | 25 | Damage dealt to enemies within `blastKillRange` of the dash impact. |
| `blastRange` | float | 64 | Radius of the dash impact blast. Enemies inside it but outside `blastKillRange` only get knocked back. |
| `blastKillRange` | float | 20 | Radius within which the dash impact blast damages enemies, up to `blastRange`. |
| `blastForce` | float | 300 | Knockback force pushing enemies away from the center of the dash impact. The blast also knocks back other players' bros and other friendly units in range, but never your bro. |
| `blastYI` | float | 240 | Upward impulse added to the dash impact's knockback. |
| `blastGroundRange` | float | 25 | Diameter of the ground the dash impact damages, in world units. |
| `blastGroundDamage` | int | 15 | Damage dealt to the terrain where the dash hits. |
| `specialAttackSounds` | string[] | sourced from bro | Sounds played when an airdash launches. An upward dash launches right away, a sideways dash after its charge-up, and a downward dash once its fall speed passes 50. |
| `panicSounds` | string[] | sourced from bro | Sounds played during the airdash charge-up. |

### Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `frameRate` | 0.066 |

## BroLee

- **Source bro:** Bro Lee
- **Preset for JSON:** `"BroLee"`

### JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "BroLee"
    }
  ]
}
```

With a couple of overrides:

```json
{
  "passives": [
    {
      "preset": "BroLee",
      "airdashMaxTime": 0.3,
      "upDashTimeMultiplier": 0.7
    }
  ]
}
```

### Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `animationColumn`, `animationFrameCount` and `frameRate`, which do nothing here. Here are the same two timing fields with Bro Lee's values:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `defaultAirdashDelay` | float | 0.075 | Seconds the bro hangs in the air charging up before a sideways airdash launches. |
| `airdashMaxTime` | float | 0.225 | How long a sideways airdash lasts, in seconds. An upward dash lasts `upDashTimeMultiplier` times this. |

And these are this preset's other fields:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `upDashTimeMultiplier` | float | 0.5 | Fraction of `airdashMaxTime` that an upward dash lasts. |
| `enableCustomAirdashAnimation` | bool | true | When true, the airdash uses Bro Lee's frames from row `animationRow`, at the dash columns below. When false it uses the game's own airdash frames. |
| `upDashColumn` | int | 1 | Column on `animationRow` shown during an upward airdash. |
| `downDashColumn` | int | 2 | Column of the stomp frame shown during a downward airdash. |
| `horizontalDashColumn` | int | 0 | Column shown during a sideways airdash once the charge-up is over. |
| `horizontalDashWindupColumn` | int | 18 | Column shown while a sideways airdash charges up. |
| `downDashSlowThreshold` | float | -50 | Vertical speed at or below which the custom down dash shows its stomp frame. Above it, the jumping frames show. |
| `specialAttackSounds` | string[] | sourced from bro | Sounds played when an airdash launches. An upward dash launches right away, a sideways dash after its charge-up, and a downward dash once its fall speed passes 50. |

### Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 6 |

## Conflicts

Both passives [[conflict with some passives and base bros|Passive-Presets#conflicts]].
