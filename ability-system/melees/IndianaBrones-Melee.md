> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Indiana Brones
- **Preset for JSON:** `"IndianaBrones"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "IndianaBrones"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "IndianaBrones",
    "damage": 10,
    "wallHitVolume": 0.4
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `jumpingAnimationRow`, `jumpingAnimationColumn`, `hitFrameCounterDelay`, `attackOnFollowUpFrames` and `alternateMeleeHitSounds`, which this preset never reads. On `hitFrame` the pickaxe damages any ground its probes find just ahead of the bro, whatever `hitTerrain` is set to, and `hitTerrain` and `terrainDamage` only add an extra terrain hit on top of that. Fields unique to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `wallHitVolume` | float | 0.2 | Volume of `wallHitSounds` when the pickaxe strikes terrain on the hit frame. |
| `wallHitAnimationRow` | int | 1 | Gun sheet row the gun sprite switches to after the pickaxe strikes a wall ahead. |
| `meleeFrameRate` | float | 0.03334 | Seconds per frame of the pickaxe swing, which advances independently of the bro's animation. |
| `armlessMaterial` | Material |  | Body sprite sheet shown while the pickaxe swing plays. Its standing, running and jumping frames only have the waist and legs, because the gun sprite draws the head, torso and arms during the swing. If it's unset, the swing shows the bro's own [[armless sheet\|Variables#indiana-brones]] when your bro's `characterPreset` is `"IndianaBrones"`, and the vanilla Indiana Brones's armless sheet on any other bro. |
| `wallHitSounds` | string[] | sourced from bro | Sounds played when the pickaxe hits terrain. |
| `specialAttackSounds` | string[] | sourced from bro | Sounds played on the swing wind-up frame. |

On a bro whose `characterPreset` is `"MrAnderbro"`, [[the game switches the bro back to its own body sheet|Specials-&-Melees#character-preset]], so the swing never shows `armlessMaterial` or the vanilla Indiana Brones's armless sheet.

## Animation defaults

The pickaxe swing is drawn on the gun sprite, so `animationRow`, `animationColumn` and `animationFrameCount` index the gun sheet instead of the body sheet. If your bro's gun sheet has nothing in those cells, the swing shows only the armless sheet's waist and legs. `meleeFrameRate` times the swing's frames, so `frameRate` doesn't change how fast it plays.

| Field | Default |
|-------|---------|
| `animationRow` | 0 |
| `animationColumn` | 17 |
| `animationFrameCount` | 7 |
| `frameRate` | 0.0333 |
| `damage` | 4 |
| `damageType` | `"Blade"` |
| `hitRangeX` | 14 |
| `hitRangeY` | 24 |
| `hitOffsetX` | 8 |
| `hitOffsetY` | 8 |
| `knockbackX` | 170 |
| `knockbackY` | 300 |
| `hitFrame` | 3 |
| `restartFrame` | 3 |
| `endFrame` | 6 |
