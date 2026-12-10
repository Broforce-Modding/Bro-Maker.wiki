> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Seth Brondle
- **Preset for JSON:** `"SethBrondle"`

## JSON

Minimal config, all fields defaulted:

```json
{
  "special": {
    "preset": "SethBrondle"
  }
}
```

With a few fields overridden:

```json
{
  "special": {
    "preset": "SethBrondle",
    "targetRange": 120,
    "cooldownTime": 0.2,
    "jumpYI": 150
  }
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `throwSounds`, `attackSounds` and `specialAttackSounds`, which it never plays. Only your bro's own client runs the telefrag. There, a press with special ammo outside the cooldown ends the animation on `triggerFrame`, while other players still see the whole animation. So `animationFrameCount` only matters for other presses and for what other players see. These fields are unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `cooldownTime` | float | 0.12 | Minimum time in seconds between successive teleport uses. |
| `targetRange` | float | 80 | Half-width of the square around the bro searched for an enemy to telefrag, and the distance along the held or facing direction that a teleport with no enemy targeted tries first. |
| `maxTargetAngle` | float | 50 | Maximum angle in degrees from the input direction when targeting an enemy. |
| `secondarySearchRange` | float | 32 | Radius of a second enemy scan around the resolved target position. That scan runs when the first search finds none. |
| `teleportMinDistance` | float | 16 | Special ammo is used only by a teleport that moves the bro more than this distance along either axis. |
| `teleportSoundVolume` | float | 0.5 | Volume of the teleport sound effect. |
| `camLerpSpeed` | float | 2 | How fast the camera lerps from where the bro was to where it teleported. |
| `satanDamage` | int | 50 | Damage dealt to the Satan miniboss on a telefrag (regular enemies are one-shot). |
| `jumpYI` | float | 120 | Vertical velocity applied when teleporting while holding up. |
| `teleportSound` | string | sourced from bro | Sound played on each teleport, at `teleportSoundVolume` and a random pitch from 0.8 to 1.2. |
| `coveredInBloodMaterial` | Material | sourced from bro | Body sheet that replaces your bro's own from its first telefrag that hits an enemy until the end of that life, and on its dead body. It uses the same frame layout as your `Sprite` sheet. On a bro whose `characterPreset` is `"SethBrondle"`, each shot shows the bro's own open-mouth sheet for a moment instead. |

If you leave out `coveredInBloodMaterial`, your bro looks like the blood-covered vanilla Seth Brondle from its first telefrag that hits an enemy, and its dead body does too. On a `"SethBrondle"` bro, the open-mouth sheet each shot shows is its `openMouthMaterial`, then its `openMouthBloodyMaterial` from that first telefrag on. Both are [[fields of your bro|Variables#seth-brondle]] that you set in `afterAwake`. The teleport animations come from the vanilla Seth Brondle and can't be set.

On a bro whose `characterPreset` is `"MrAnderbro"` or `"IndianaBrones"`, [[the game switches the bro back to its own body sheet|Specials-&-Melees#character-preset]]. So the blood-covered sheet never shows on a `"MrAnderbro"` bro, and on an `"IndianaBrones"` bro it stays off from each switch back until its next telefrag that hits an enemy.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationColumn` | 17 |
| `animationRow` | 5 |
| `animationFrameCount` | 8 |
| `frameRate` | 0.0334 |
| `triggerFrame` | 4 |
