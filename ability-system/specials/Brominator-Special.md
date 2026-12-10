> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brominator
- **Preset for JSON:** `"Brominator"`

## JSON

The minimum configuration, using the defaults for everything:

```json
{
  "special": {
    "preset": "Brominator"
  }
}
```

With a few values overridden:

```json
{
  "special": {
    "preset": "Brominator",
    "normalDuration": 7.0,
    "speedMultiplier": 0.6,
    "knockbackAbsorption": 0.05
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `throwSounds`, `attackSounds` and `specialAttackSounds`, which this preset never plays. The fields below are unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `normalDuration` | float | 5.5 | Duration of metal mode outside deathmatch and proc-gen levels. |
| `deathMatchDuration` | float | 4.5 | Duration of metal mode in deathmatch. |
| `procGenDuration` | float | 2 | Duration of metal mode in proc-gen levels. |
| `speedMultiplier` | float | 0.7 | Speed multiplier applied while in metal mode. |
| `knockbackAbsorption` | float | 0.1 | Fraction of incoming knockback force that still reaches the bro while in metal mode. It has no effect when your bro is a Brominator, which uses the game's fixed 0.1. |
| `blastSpeedClamp` | float | 0.12 | While in metal mode, blast knockback against the direction the bro is running is clamped to this fraction of the bro's speed. It has no effect when your bro is a Brominator, which uses the game's fixed 0.12. |
| `endInvulnerableTime` | float | 0.5 | Duration of the invulnerability window the bro gets when metal mode ends, except in deathmatch. On a bro whose `characterPreset` is `"Brominator"`, the game also grants its own 0.5 seconds, so a value below 0.5 still gives 0.5. |
| `metalBrominator` | Material | sourced from bro | Body sheet shown in place of your bro's own while in metal mode. It uses the same frame layout as your `Sprite` sheet. |
| `metalGunBrominator` | Material | sourced from bro | Gun sheet shown in place of your bro's own while in metal mode. It uses the same frame layout as the base bro's gun sheet. |
| `brominatorRobotAvatar` | Material | sourced from bro | HUD avatar shown in place of your `Avatar` while in metal mode. The image uses the same layout as your `Avatar` image. |

If you leave out the three `Material` fields, metal mode shows the vanilla Brominator's metal body, minigun and robot face, whatever your `Sprite`, `GunSprite` and `Avatar` are.

On a bro whose `characterPreset` is `"MrAnderbro"` or `"IndianaBrones"`, [[the game switches the bro back to its own body sheet|Specials-&-Melees#character-preset]]. So a `"MrAnderbro"` bro in metal mode shows the metal gun but never the metal body, and an `"IndianaBrones"` bro loses the metal body at the first switch back and doesn't get it back for the rest of metal mode.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |

`frameRate` is not set, so the [[common defaults|Common-Ability-Options#animation-all-abilities]] apply.
