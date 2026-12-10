> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** The Brolander
- **Preset for JSON:** `"TheBrolander"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "TheBrolander"
  }
}
```

With overrides:

```json
{
  "special": {
    "preset": "TheBrolander",
    "zapRange": 150,
    "immortalDeathDuration": 3.5,
    "enemiesSlainPerPowerValue": 3
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `instantUse`, `triggerFrame` and `deactivateGun`, which have no effect because the special always plays its animation with the gun hidden, and zaps on the frames set by `zapStartFrame` and `zapFrameInterval`. The preset never plays `throwSounds` or `attackSounds` either. `animationRow` sets the row for both stages. `animationColumn` and `frameRate` only drive the wind-up stage, which lasts `loopStartFrame` frames, and `animationFrameCount` only caps the wind-up's sprite column. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `loopColumn` | int | 7 | Starting sprite sheet column of the looping stage, on `animationRow`. |
| `loopStartFrame` | int | 7 | Animation frame at which the wind-up stage ends and the loop begins. |
| `loopFrameCount` | int | 3 | Number of frames in the looping stage. A value below 1 counts as 1. |
| `loopFrameRate` | float | 0.025 | Seconds per frame during the looping stage. |
| `zapRange` | int | 100 | Reach of each lightning bolt in world units. It sets how far a bolt looks for an enemy and how far it reaches when it finds none. If you leave it at 100, the preset uses The Brolander's own value from the game. |
| `maxSpecialAmmo` | int | 5 | Special ammo cap. The leveled-up trail runs at this ammo level, and the near-full trail one below it. A bro whose `characterPreset` is `"TheBrolander"` keeps the game's own cap and trail levels instead. If you leave it at 5, the preset uses The Brolander's own value from the game. |
| `enemiesSlainPerPowerValue` | int | 5 | How many kills, weighted as described under this table, earn a point of special ammo, up to `maxSpecialAmmo`. The speed and jump boost counts each point of special ammo as this many kills, and each point the Quickening spends takes this many off the kill count. On a bro whose `characterPreset` is `"TheBrolander"`, the game's own value sets the ammo kills earn and the boost instead. If you leave it at 5, the preset uses The Brolander's own value from the game. |
| `immortalDeathDuration` | float | 2.6 | The bro stays "immortal dead" for 0.1 seconds less than this before it resurrects on its own, and each hit it takes while dead restarts the count. It resurrects 5 seconds after death at the latest, and only while it has at least 2 special ammo. |
| `zapsPerSpecialAmmo` | int | 15 | Number of zaps that consume one point of special ammo. A value below 1 counts as 1. |
| `zapInvulnerabilityDuration` | float | 0.45 | Invulnerability granted on each zap of the Quickening. |
| `zapStartFrame` | int | 4 | First animation frame on which the Quickening can zap. The first zap lands on the first multiple of `zapFrameInterval` from this frame on, which is frame 6 with the default values. |
| `zapFrameInterval` | int | 3 | Animation frames between successive zaps of the Quickening. The zaps land on the frames from `zapStartFrame` on that are multiples of this value. A value below 1 counts as 1. |
| `zapDamage` | int | 5 | Damage dealt by a single lightning bolt. |
| `zapSoundVolume` | float | 0.5 | Playback volume of the zap sound. |
| `zapHitDamage` | int | 2 | Damage dealt by the area hit that comes with every third zap, starting with the first. |
| `zapHitRangeX` | float | 20 | Horizontal range of the area hit that comes with every third zap. |
| `zapHitRangeY` | float | 16 | Vertical range of the area hit that comes with every third zap. |
| `levelUpInvulnerabilityDuration` | float | 0.25 | Invulnerability granted on each pulse of the level-up burst. |
| `levelUpZapSoundVolume` | float | 0.23 | Playback volume of the level-up burst sound. |
| `levelUpHitDamage` | int | 3 | Damage dealt by the area hit of the level-up burst and of the leveled-up and near-full trails. |
| `levelUpHitRangeX` | float | 14 | Horizontal range of the area hit of the level-up burst and of the leveled-up and near-full trails. |
| `levelUpHitRangeY` | float | 10 | Vertical range of the area hit of the level-up burst and of the leveled-up and near-full trails. |
| `resurrectInvulnerabilityDuration` | float | 0.5 | Invulnerability granted when resurrecting from the immortal death. |
| `leveledUpTrailInterval` | float | 0.045 | Seconds between trail after-images at full special ammo. |
| `leveledUpTrailSoundInterval` | int | 15 | Number of full-ammo trail after-images between accompanying bursts. A value below 1 counts as 1. |
| `nearLeveledUpTrailInterval` | float | 0.1 | Seconds between trail after-images one point below full special ammo. |
| `nearLeveledUpTrailSoundInterval` | int | 25 | Number of near-full trail after-images between accompanying bursts. A value below 1 counts as 1. |
| `leveledUpTrailSoundVolume` | float | 0.13 | Playback volume of the bursts accompanying the leveled-up and near-full trails. |
| `quickeningSound` | string | sourced from bro | Looping hum played while the Quickening is active, and while the bro lies dead waiting to resurrect. A bro whose `characterPreset` is `"TheBrolander"` plays its own hum instead while it lies dead. |

On a bro whose `characterPreset` isn't `"TheBrolander"`, any kill the game credits to your bro counts toward special ammo, whatever the weapon. Kills made while the bro lies dead, while the Quickening runs or during a melee don't count, and neither do kills by the level-up burst or the trails' area hits. The Brolander's sword also counts a hit on a big enemy or an alien that doesn't kill it, and hits on boss blocks, but on another bro neither counts. A kill is worth 3 if the unit had 10 or more maximum health, 20 if it had less and was on a player's side, and 1 otherwise, plus 2 more for an alien. Kills of bros don't count, and neither does the death of a mook your bro threw, which the game reports as a kill of the thrower. On a bro whose `characterPreset` is `"TheBrolander"`, only its sword's kills and hits count, as the game counts them.

If your bro's `characterPreset` is `"TheBrolander"`, the game runs the level-up burst and the leveled-up and near-full trails itself, with its own values. On that bro, `levelUpInvulnerabilityDuration`, `levelUpZapSoundVolume`, `levelUpHitDamage`, `levelUpHitRangeX`, `levelUpHitRangeY`, `leveledUpTrailInterval`, `leveledUpTrailSoundInterval`, `nearLeveledUpTrailInterval`, `nearLeveledUpTrailSoundInterval` and `leveledUpTrailSoundVolume` have no effect, and `zapDamage` doesn't change the bolts that strike while the bro lies dead. The game resurrects that bro too, with its own `immortalDeathDuration` of 2.6 and 0.5 seconds of invulnerability, and it checks before the special does. So only an `immortalDeathDuration` below 2.6 changes anything on that bro, and only then does `resurrectInvulnerabilityDuration` apply.

On any bro, a gib or a fall out of the level's bounds costs no life while the bro has 2 or more special ammo. So a bro that spawns with 2 or more special ammo has that protection from the start of each life. You set [[that starting ammo|Specials-&-Melees#starting-ammo]] on your bro.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 11 |
| `animationColumn` | 0 |
| `animationFrameCount` | 9 |
| `frameRate` | 0.045 |
