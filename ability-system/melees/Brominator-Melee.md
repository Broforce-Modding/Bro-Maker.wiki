> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Brominator
- **Preset for JSON:** `"Brominator"`

## JSON

Minimum configuration, all defaults:

```json
{
  "melee": {
    "preset": "Brominator"
  }
}
```

With overrides:

```json
{
  "melee": {
    "preset": "Brominator",
    "upperCutDamage": 6,
    "smashExplodeRange": 80,
    "smashGroundWaveSize": 100
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] and [[the smash shared fields|Common-Ability-Options#smash-shared-fields]] apply to this preset as that section describes. This field is unique to it:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `alternatePunchAnimationRow` | int | 10 | A second punch sprite sheet row. Each punch picks it or `animationRow` at random. |

`missSounds` only play when the uppercut misses every unit, so a swing doesn't start with them. This preset plays `alternateMeleeMissSounds` when a punch misses on `hitFrame`, when the uppercut hits terrain, and once during the aerial smash. The aerial smash lands its hit on `smashHitFrame` only while the bro is still in the air.

## Animation defaults

| Field | Default |
|-------|---------|
| `attackOnFollowUpFrames` | false |

Its other animation defaults are [[the smash animation defaults|Common-Ability-Options#smash-animation-defaults]].
