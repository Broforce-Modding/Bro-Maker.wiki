> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brade
- **Preset for JSON:** `"KnifeThrowMelee"`

## JSON

Minimum configuration, everything at its default:

```json
{
  "melee": {
    "preset": "KnifeThrowMelee"
  }
}
```

With some overrides:

```json
{
  "melee": {
    "preset": "KnifeThrowMelee",
    "attackSounds": ["path/to/sound.wav"],
    "animationColumn": 20,
    "projectile": {
      "count": 3,
      "spread": 20
    }
  }
}
```

## Fields

On `hitFrame` this preset only throws `projectile`. [[All common ability options|Common-Ability-Options]] are supported except `damage`, `damageType`, `knockbackX`, `knockbackY`, `hitRangeX`, `hitRangeY`, `hitOffsetX`, `hitOffsetY`, `hitTerrain`, `terrainDamage`, `hitFrameCounterDelay`, `attackOnFollowUpFrames`, `jumpingAnimationRow`, `jumpingAnimationColumn`, `meleeHitSounds`, `missSounds`, `meleeHitTerrainSounds` and `alternateMeleeHitSounds`, which it never reads. The knife deals the projectile's own damage, and you can set that with `projectile.damage`. Fields unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `projectile` | [[ProjectileConfig\|Projectile-Config]] | see below | Knife thrown mid-swing. |
| `attackSounds` | string[] | sourced from bro | Sounds played when the knife is thrown. |
| `resetValuesOnFollowUp` | bool | true | Whether a combo follow-up clears the owner's melee hit and miss state. |

### Projectile defaults

| Field | Default |
|-------|---------|
| `projectile.speed` | 250 |
| `projectile.speedY` | 0 |
| `projectile.offsetX` | 16 |
| `projectile.offsetY` | 10 |

`projectile.name` is unset by default, which throws Brade's knife. You can set `projectile.name` to any value from [[Projectile Names]] to throw something else. The bro's horizontal momentum at the time of the throw gets added to `projectile.speed`.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 7 |
| `animationColumn` | 25 |
| `animationFrameCount` | 7 |
| `frameRate` | 0.025 |
| `hitFrame` | 3 |
| `restartFrame` | 3 |
| `endFrame` | 6 |
