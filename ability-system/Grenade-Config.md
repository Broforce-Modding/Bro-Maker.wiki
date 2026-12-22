> This page describes BroMaker 2.7.0, which isn't released yet.

# Grenade Config

Abilities that throw a grenade have a `grenade` object in their config, and you can set keys inside it to change what the ability throws and how:

```json
{
  "special": {
    "preset": "Rambro",
    "grenade": {
      "name": "Cluster",
      "damage": 30,
      "throwForceX": 260
    }
  }
}
```

Not every ability reads every field. A special that always throws exactly one grenade has no use for `count`, and one with no ducking throw ignores the `duck` fields. Each ability's page lists the defaults it uses and names the fields it ignores.

## Fields

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `name` | string | set by each ability | Grenade prefab to throw. [[Grenade Names]] lists the accepted values. |
| `damage` | int | the prefab's own damage | Damage each grenade deals. |
| `sprite` | string | the prefab's own sprite | Image file to swap onto the grenade, relative to your bro's folder. For an ability from a mod, BroMaker looks in that mod's folder for a file your bro's folder doesn't have. Use an image the same size as the prefab's own sprite, with its frames in the same places. |
| `count` | int | 1 | How many grenades are thrown per use. |
| `spread` | float | 0 | Total angle in degrees the grenades fan across when more than one is thrown. |
| `offsetX` | float | 8 | Horizontal spawn offset from your bro, in the direction they are facing. |
| `offsetY` | float | 8 | Vertical spawn offset from your bro. |
| `throwForceX` | float | 200 | Horizontal throw speed. |
| `throwForceY` | float | 150 | Vertical throw speed. |
| `duckOffsetX` | float | 6 | Horizontal spawn offset when throwing from a ducked position. |
| `duckOffsetY` | float | 3 | Vertical spawn offset when throwing from a ducked position. |
| `duckThrowForceX` | float | 30 | Horizontal throw speed when throwing from a ducked position. |
| `duckThrowForceY` | float | 70 | Vertical throw speed when throwing from a ducked position. |

The `duck` fields are absolute speeds and offsets of their own and don't scale with the standing ones. Changing `throwForceX` doesn't change the ducking throw.

## Where the defaults come from

`damage` and `sprite` default to the grenade prefab's own values. If you leave them unset, you get the vanilla grenade. An ability from a mod can set its own defaults for them. Each ability sets its own defaults for the other fields to match its vanilla behavior. The fields table above has the grenade-throw specials' values, and an ability that throws differently gives its own defaults on its page.

## Count and spread

`count` sets how many grenades are thrown per use, and `spread` sets the total angle in degrees they fan across, centered on the direction the ability would otherwise throw. For example, `"count": 3` with `"spread": 30` throws three grenades at -15, 0, and +15 degrees off that direction. `spread` does nothing when `count` is 1.

A `count` below 1 is raised to 1 and a warning is logged, since a count of zero would use up special ammo and throw nothing. A `count` above 100 is lowered to 100, also with a warning.

## Damage and sprite overrides

Setting `damage` or `sprite` gives your bro its own copy of the grenade prefab with the override applied, and the vanilla prefab doesn't change, so other bros throwing the same grenade aren't affected, even ones using the same ability without an override. Bros using the same prefab, the same `damage` and the same image file, or no `sprite`, share one copy. It's kept for the rest of the session.

If the sprite file can't be loaded, the grenade keeps the prefab's own sprite and the failure is logged. A `damage` override still applies in that case.

## JSON syntax

You can write the fields nested or as flat dot paths, and both give the same result:

```json
{
  "special": {
    "preset": "BroHard",
    "grenade": {
      "name": "FlashBang",
      "damage": 20,
      "throwForceX": 260
    }
  }
}
```

```json
{
  "special": {
    "preset": "BroHard",
    "grenade.name": "FlashBang",
    "grenade.damage": 20,
    "grenade.throwForceX": 260
  }
}
```

You can also mix the two. A bare prefab name (`"grenade": "FlashBang"`) doesn't work, the name has to go in `grenade.name`.

An ability that throws more than one kind of grenade has a separate object for each, under a different key. [[Double Bro Seven|DoubleBroSeven-Special]] uses `martiniGrenade` and `tearGasGrenade`, and each takes the same fields as above. Abilities that fire a projectile use a `projectile` object with [[its own set of fields|Projectile-Config]] instead.
