> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

The names below are the ones you can use for the `characterPreset` field in a bro's JSON. The field picks the base bro type your custom bro uses. The individual abilities you can attach through the `special`, `melee`, and `passives` JSON fields are on [[Special Presets]], [[Melee Presets]], and [[Passive Presets]]. Other mods can add [[abilities of their own|Specials-&-Melees#presets-from-mods]] too.

## Usage

Set `characterPreset` to the vanilla bro your custom bro is based on:

```json
{
  "name": "MyBro",
  "characterPreset": "Rambro"
}
```

# Character presets
* AshBrolliams
* BaBroracus
* BoondockBros
* Brade
* Brobocop
* BroCeasar
* Brochete
* Brocketeer
* BroctorDeath
* Brodator
* BrodellWalker
* Broden
* BroDredd
* Broffy
* BroHard
* BroHeart
* BroInBlack
* BroLee
* BroMax
* Brominator
* Brommando
* Bronan
* BroneyRoss
* BroniversalSoldier
* BronnarJensen
* BroshipTrooper
* BurtBrommer
* CaseyBroback
* CherryBroling
* ChevBrolios
* ColonelJamesBroddock
* DemolitionBro
* Desperabro
* DirtyBrory
* DoubleBroSeven
* EllenRipbro
* IndianaBrones
* LeeBroxmas
* MacBrover
* MrAnderbro
* Rambro
* ScorpionBro
* SethBrondle
* SnakeBroskin
* TankBro
* TheBrode
* TheBrofessional
* TheBrolander
* TimeBro
* TollBroad
* TrentBroser
* VanDammeBro
* Xebro

# Ability hosts

`CustomAbilityHero` and `SwordAbilityHero` are character presets that accept your bro's `special`, `melee` and `passives` blocks without a vanilla bro's class underneath. A [[programmed bro|Abilities-on-Programmed-Bros]] derives from one of these to host abilities, and a JSON bro can also use one directly:

```json
{
  "name": "MyBro",
  "characterPreset": "CustomAbilityHero",
  "special": {
    "preset": "BroMax"
  }
}
```

`CustomAbilityHero` starts from the same vanilla bro as `CustomHero`, and `SwordAbilityHero` from the same one as `SwordHero`. [[Manual Setup|Manual-Setup#setting-up-your-bros-class]] covers which bros those are.
