> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Cherry Broling
- **Preset for JSON:** `"CherryBroling"`

## JSON

Minimum configuration, all fields at their defaults:

```json
{
  "special": {
    "preset": "CherryBroling"
  }
}
```

The same thing with a few values overridden:

```json
{
  "special": {
    "preset": "CherryBroling",
    "duckingSpeedX": 500,
    "duckingRecoilX": 80,
    "projectile": {
      "damage": 25,
      "count": 2,
      "spread": 20
    }
  }
}
```

## Fields

All [[common ability options|Common-Ability-Options]] apply except `triggerFrame`, `instantUse`, `blockMovement` and `deactivateGun`, which have no effect because the special acts on press without the standard animation. The animation fields drive the somersault after the jump instead. The preset never plays `attackSounds` or `specialAttackSounds`. The table below covers the fields that only this preset has.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Rocket fired by the special. |
| `duckingSpeedX` | float | 400 | Horizontal rocket speed when fired while ducking on the ground. |
| `duckingRecoilX` | float | 60 | Horizontal blast-back applied to the bro when firing the ducking rocket. |
| `fireLeftDirection` | Vector3 | (-160, -330, 0) | Rocket direction when firing while holding right. Set it in any [[Vector3 form\|Creating-a-Bro-Via-a-JSON-File#handled-types]]. |
| `fireDownDirection` | Vector3 | (0, -370, 0) | Rocket direction when firing while holding neither left nor right. Takes the same forms as `fireLeftDirection`. |
| `fireRightDirection` | Vector3 | (160, -330, 0) | Rocket direction when firing while holding left. Takes the same forms as `fireLeftDirection`. |
| `knockHoverTime` | float | 1 | Seconds after a knock during which the bro's fire timers run faster by `hoverFireRateBonus`. |
| `hoverFireRateBonus` | float | 0.2 | Fraction the bro's fire timers run faster during the `knockHoverTime` window. |
| `knockSpeedClamp` | float | 200 | Cap on the horizontal speed and blast a knock can give the bro. |
| `knockMinYSpeed` | float | -20000 | Lowest vertical speed a knock can leave the bro at. |
| `knockMaxYSpeed` | float | 400 | Highest vertical speed a knock can leave the bro at. |

If your bro's `characterPreset` is `"CherryBroling"`, the game's own knock handling runs instead, so `knockHoverTime`, `knockSpeedClamp`, `knockMinYSpeed` and `knockMaxYSpeed` have no effect. `hoverFireRateBonus` then only speeds up the fire delay during the somersault, and only for one second after an explosion or a hit knocks the bro.

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.offsetX` | 10 |
| `projectile.offsetY` | 6 |

`projectile.name` is unset, so the special fires Cherry Broling's own rocket prefab. You can set it to any value from [[Projectile Names]] to fire a different projectile.

Rocket speed comes from `duckingSpeedX` and the fire direction fields above, so `projectile.speed` and `projectile.speedY` have no effect on this preset.

`projectile.offsetX` and `projectile.offsetY` apply to the ducking rocket only. The airborne rocket always fires from 4 units above the bro's position.

## Animation defaults

These fields drive the somersault after the jump.

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `animationColumn` | 0 |
| `animationFrameCount` | 11 |
| `frameRate` | 0.04 |
