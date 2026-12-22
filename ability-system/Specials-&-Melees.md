> This page describes BroMaker 2.7.0, which isn't released yet.

You can give a custom bro a vanilla special, melee, or passive ability from the preset tables, or [[one from another mod|Specials-&-Melees#presets-from-mods]], and mix abilities from different bros. The passives include [[the Brocketeer's jetpack|Brocketeer-Passive]], [[Mr. Anderbro's airdash|Airdash-Passive]], [[Seth Brondle's hover|SethBrondle-Passive]], [[Snake Broskin's glider|SnakeBroskin-Passive]], and [[Broden's teleport|Broden-Passive]]. You pick the abilities and override any fields you want in the bro's JSON, and BroMaker applies them when the bro spawns. This works on any bro whose `characterPreset` is a vanilla bro or [[an ability host|Vanilla-Bro-Presets#ability-hosts]], and on a [[programmed bro|Abilities-on-Programmed-Bros]] whose class hosts abilities.

## Reference pages

- [[Common Ability Options]] lists the fields every ability of a given type supports.
- [[Projectile Config]] covers the fields inside the `projectile` object on abilities that fire something.
- [[Grenade Config]] does the same for the `grenade` object on abilities that throw a grenade.
- [[Special Presets]], [[Melee Presets]] and [[Passive Presets]] are tables of all the specials, melees and passives, each one linking to that ability's reference page.

## JSON configuration

Abilities go at the top level of your bro's JSON file, next to `parameters` and the other top-level fields:

```json
{
  "name": "MyBro",
  "characterPreset": "Rambro",
  "special": {
    "preset": "BroHeart"
  },
  "melee": {
    "preset": "CherryBroling"
  },
  "passives": [
    {
      "preset": "Brocketeer"
    }
  ]
}
```

All three keys are optional. `"special"` takes one special and `"melee"` one melee, and `"passives"` takes zero or more passives. Each ability config needs a `"preset"` key with that ability's name, and every other key overrides a field on that ability. Anything you leave out keeps the ability's default value.

### Minimum configuration

The smallest valid JSON for a special is the preset on its own:

```json
"special": {
  "preset": "Rambro"
}
```

That attaches Rambro's special with its default values.

### Presets from mods

Mods can add their own specials, melees and passives, and [[Creating Custom Abilities]] explains how. In `preset` you can name one as `<mod Name>:<preset>`, using the `Name` from that mod's [[mod file|Creating-a-Mod-File]], or by the preset name alone:

```json
"special": {
  "preset": "Shockwave:Shockwave"
}
```

A qualified name always means that mod's preset. For a bare name, BroMaker looks for a preset by that name in your bro's own mod first, then in BroMaker's presets, then in the other installed mods, and it uses that one if only one of them has it. If two or more other mods have it, nothing gets attached and a Warning lists the qualified names you can use instead. A preset from a mod that isn't installed is skipped with a Warning. A bare name that resolves to a mod's preset counts as the same preset as that preset's qualified name.

### Overriding ability fields

You can override any field on an ability by adding it next to `preset`:

```json
"special": {
  "preset": "Rambro",
  "triggerFrame": 3,
  "instantUse": true
}
```

The fields available on every special and melee are documented on [[Common Ability Options]]. Abilities that fire a projectile or throw a grenade group those settings into a nested object:

```json
"special": {
  "preset": "Rambro",
  "grenade": {
    "name": "Cluster",
    "count": 2,
    "spread": 20
  }
}
```

[[Projectile Config]] and [[Grenade Config]] document the fields inside those objects.

### Starting ammo

Specials in the ability system don't have their own starting ammo field. You set your bro's starting special ammo with the `originalSpecialAmmo` [[variable|Variables]] in the bro's `beforeStart` section, since `afterStart` is too late to change it.

## Mixing abilities

The abilities are independent of each other, so you can combine them across bros:

```json
{
  "characterPreset": "Rambro",
  "special": {
    "preset": "BroLee"
  },
  "melee": {
    "preset": "Broden"
  },
  "passives": [
    {
      "preset": "Brocketeer"
    },
    {
      "preset": "MrAnderbro"
    }
  ]
}
```

That bro uses the Rambro base with Bro Lee's special, Broden's melee, and the Brocketeer and Mr. Anderbro passives.

### Character preset

Abilities only work when your `characterPreset`, the bro your custom bro is built on top of, hosts them. The [[vanilla presets|Vanilla Bro Presets]] host them, and so do [[the ability hosts|Vanilla-Bro-Presets#ability-hosts]], `"CustomAbilityHero"` and `"SwordAbilityHero"`. The `"CustomHero"` and `"SwordHero"` character presets don't accept abilities. A [[programmed bro|Abilities-on-Programmed-Bros]] gets them by deriving from a class that hosts abilities.

If your `characterPreset` is `"MrAnderbro"`, the game's code for Mr. Anderbro puts the bro back on its own body sheet every frame, or on its armless sheet while it fires. With `"IndianaBrones"`, the game's code for Indiana Brones puts the bro back on its own body sheet after a whip, or after a swing of its own melee or the `IndianaBrones` melee. In both cases that covers up any body sheet an ability shows in place of your bro's own.

A passive attached to the vanilla bro that already has that behavior built in, like the Brocketeer passive on a Brocketeer base, [[is skipped|Passive-Presets#redundancy]].

## Passive conflicts

Some passives [[conflict|Passive-Presets#conflicts]] with each other or with the base bro's own ability.
