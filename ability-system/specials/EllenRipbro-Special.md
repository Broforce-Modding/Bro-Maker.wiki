> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Ellen Ripbro
- **Preset for JSON:** `"EllenRipbro"`

## JSON

Minimum configuration, all defaults:

```json
{
  "special": {
    "preset": "EllenRipbro"
  }
}
```

And here it is with an override:

```json
{
  "special": {
    "preset": "EllenRipbro",
    "ammoDecrementDelay": 0.1
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `instantUse` and `deactivateGun`, which have no effect because the special always plays its animation with the gun hidden. The preset never plays `throwSounds`, `attackSounds` or `specialAttackSounds` either. The fields below only exist on this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `ammoDecrementDelay` | float | 0.2 | Seconds after a flame wave spawns before its special ammo is spent. At zero or below it's spent right away. If the latest wave has already ended by then, no ammo is spent. Throwing a wave before the delay runs out restarts it, so waves thrown that close together only cost one special ammo between them. |
| `spawnOffsetX` | float | 5 | Horizontal spawn offset of the flame wave from the bro. |
| `spawnOffsetY` | float | 9 | Vertical spawn offset of the flame wave from the bro. |

The flame wave isn't a projectile, so there's no `projectile` object on this preset. You set its spawn position with the `spawnOffsetX` and `spawnOffsetY` fields above instead.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 7 |
| `animationColumn` | 0 |
| `animationFrameCount` | 7 |
| `triggerFrame` | 3 |
| `frameRate` | 0.0334 |
