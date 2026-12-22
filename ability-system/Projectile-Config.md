> This page describes BroMaker 2.7.0, which isn't released yet.

# Projectile Config

Abilities that fire a projectile have a `projectile` object in their config. You can set keys inside it to change what the ability fires and how it comes out:

```json
{
  "special": {
    "preset": "Brommando",
    "projectile": {
      "damage": 12,
      "count": 3,
      "spread": 25
    }
  }
}
```

Not every ability reads every field. A special that fires a single steered rocket has no use for `count`, and one that works out its own launch angle ignores `speed`. Each ability's page lists the defaults it uses and names the fields it ignores.

## Fields

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `name` | string | set by each ability | Projectile prefab to fire. [[Projectile Names]] lists the accepted values. |
| `damage` | int | the prefab's own damage | Damage each projectile deals. |
| `sprite` | string | the prefab's own sprite | Image file to swap onto the projectile, relative to your bro's folder. For an ability from a mod, BroMaker looks in that mod's folder for a file your bro's folder doesn't have. Use an image the same size as the prefab's own sprite, with its frames in the same places. |
| `count` | int | 1 | How many projectiles spawn per use. |
| `spread` | float | 0 | Total angle in degrees the projectiles fan across when more than one spawns. |
| `speed` | float | set by each ability, else 0 | Horizontal launch speed. |
| `speedY` | float | set by each ability, else 0 | Vertical launch speed. |
| `offsetX` | float | set by each ability, else 0 | Horizontal spawn offset from your bro, applied in the direction the ability fires. |
| `offsetY` | float | set by each ability, else 0 | Vertical spawn offset from your bro. |

Some abilities fire a projectile that belongs to one specific bro, like Bro Dredd's remote rocket or The Brodator's shoulder cannon bullet. They leave `name` unset and use that bro's own prefab, but if you set `name` on one of them, the projectile you name replaces it.

## Where the defaults come from

`damage` and `sprite` default to the projectile prefab's own values. If you leave them unset, you get the vanilla projectile. An ability from a mod can set its own defaults for them. Each ability sets its own defaults for the other fields to match its vanilla behavior, and each ability's page lists them in its Fields table. A speed or offset the ability leaves unset is 0.

## Count and spread

`count` sets how many projectiles spawn per use, and `spread` sets the total angle in degrees they fan across, centered on the direction the ability would otherwise fire. For example, `"count": 5` with `"spread": 40` spawns five projectiles at -20, -10, 0, +10, and +20 degrees off that direction. `spread` does nothing when `count` is 1.

A `count` below 1 is raised to 1 and a warning is logged, since a count of zero would use up special ammo and fire nothing. The two knife-spray specials, [[Brochete|Brochete-Special]] and [[Lee Broxmas|LeeBroxmas-Special]], work differently. Their `count` is the number of extra spray passes after the first one, so `0` gives a single pass, and a `count` below 0 is raised to 0 and a warning is logged. [[An ability from a mod|Creating-Custom-Abilities#fields-a-bro-can-set]] can allow a lower `count`. A `count` above 100 is lowered to 100, also with a warning.

## Damage and sprite overrides

Setting `damage` or `sprite` gives your bro its own copy of the projectile prefab with the override applied. The vanilla prefab doesn't change, so other bros firing the same projectile aren't affected, even ones using the same ability without an override. Bros using the same prefab, the same `damage` and the same image file, or no `sprite`, share one copy. It's kept for the rest of the session.

If the sprite file can't be loaded, the projectile keeps the prefab's own sprite and the failure is logged. On a projectile with an animated sprite, an image narrower than one animation frame is refused with a warning, and the projectile keeps the prefab's own sprite. A `damage` override still applies in either case.

## JSON syntax

You can write the fields nested or as flat dot paths, and both give the same result:

```json
{
  "special": {
    "preset": "Brommando",
    "projectile": {
      "name": "Rocket",
      "damage": 12,
      "speed": 220
    }
  }
}
```

```json
{
  "special": {
    "preset": "Brommando",
    "projectile.name": "Rocket",
    "projectile.damage": 12,
    "projectile.speed": 220
  }
}
```

You can also mix the two. A bare prefab name (`"projectile": "Rocket"`) doesn't work, the name has to go in `projectile.name`. Grenade-throwing abilities use a `grenade` object with [[its own set of fields|Grenade-Config]] instead.
