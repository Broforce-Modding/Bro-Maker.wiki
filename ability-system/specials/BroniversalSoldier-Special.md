> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Broniversal Soldier
- **Preset for JSON:** `"BroniversalSoldier"`

## JSON

With nothing overridden:

```json
{
  "special": {
    "preset": "BroniversalSoldier"
  }
}
```

And with a few of the serum fields changed:

```json
{
  "special": {
    "preset": "BroniversalSoldier",
    "serumDuration": 9,
    "reviveRadius": 25,
    "overkillThreshold": 50
  }
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `throwSounds`, `attackSounds` and `specialAttackSounds`, which it never plays. A press in the grace period after the bro dies uses the special at once, so `animationRow`, `animationColumn`, `animationFrameCount`, `frameRate`, `triggerFrame`, `instantUse`, `blockMovement` and `deactivateGun` only apply to presses while it's alive. Your bro uses the serum once per press and spends one special ammo, even when its `characterPreset` is `"BroniversalSoldier"`. The vanilla Broniversal Soldier, if he's standing still with fire held from before the press, uses it again after each shot until his special ammo runs out. The fields below only exist on this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `serumDuration` | float | 6.5 | Seconds the serum frenzy lasts after use. During it the bro can't gib or lose a life, and dead units nearby are revived on your side. |
| `deathGracePeriod` | float | 0.66 | Seconds after dying during which the bro still counts as alive and can press special to inject the serum. The serum gets it back up at once, or at the latest when this window ends. The press works until 1/30 of a second before the window ends. A bro whose `characterPreset` is `"BoondockBros"` can't do this, because its input stops when it dies. A bro killed while the serum is already active gets back up when this window ends, or sooner if a revive blast still reaches its body. Without the serum it dies for good. |
| `reviveRadius` | float | 15 | Radius within which dead units are revived on your side while serum frenzy is active, at most one per pulse. Dead bros aren't revived. |
| `reviveInterval` | float | 0.1 | Time in seconds between each revive pulse during serum frenzy. |
| `reviveSoundVolume` | float | 0.6 | Volume of the revive sound, played on each pulse that revives a unit. |
| `overkillThreshold` | int | 35 | Total damage the bro can take after death before the serum frenzy ends early. |
| `frenzyFireDelayMultiplier` | float | 0.33 | Multiplier on the time between the bro's shots while serum frenzy is active, applied through its `fireRate` and the fire delay its shot sets. On a bro whose own fire loop ignores `fireRate`, it only scales the fire delay its shot sets. It has no effect on a bro whose `characterPreset` is `"BroniversalSoldier"`, which uses the game's fixed 0.33. Separately from this multiplier, every landing and chimney flip during serum frenzy clears the fire delay on any bro, so even at 1 the bro can fire again on each hop. |
| `frenzyKickForceMultiplier` | float | 1.8 | Multiplier on kick force while serum frenzy is active, for the `SplitKickMelee` and `BroniversalSoldier` melees and for the game's own kick on a `"TimeBro"` or `"VanDammeBro"` `characterPreset`. Other melees aren't affected. It has no effect on a bro whose `characterPreset` is `"BroniversalSoldier"`, which uses the game's fixed 1.8. |
| `special4Sounds` | string[] | sourced from bro | Sound played when the serum is activated. |
| `reviveClips` | string[] | sourced from bro | Sounds played when a serum pulse revives a unit, at `reviveSoundVolume` with a pitch from 0.9 to 1.1. |

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |
