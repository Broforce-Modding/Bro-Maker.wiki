> This page describes BroMaker 2.7.0, which isn't released yet.

You can give a custom bro any of the vanilla melee abilities in the table below.

The last few entries in the table are shared implementations. They're `KnifeMelee`, `PunchMelee`, `PistolWhipMelee`, `RoundhouseKickMelee`, `SplitKickMelee` and `KnifeThrowMelee`. Lots of vanilla bros use `KnifeMelee`.

## Usage

Set the `"preset"` field in your bro's melee config to any name from the table below:

```json
{
  "melee": {
    "preset": "KnifeMelee"
  }
}
```

The rest of the `melee` block follows the [[JSON configuration format|Specials-&-Melees]], and every melee supports the [[common ability options|Common-Ability-Options]].

## Abilities

| Preset | Source Bro |
|--------|------------|
| [[AshBrolliams\|AshBrolliams-Melee]] | Ash Brolliams |
| [[BaBroracus\|BaBroracus-Melee]] | B.A. Broracus |
| [[BoondockBros\|BoondockBros-Melee]] | Boondock Bros |
| [[Brobocop\|Brobocop-Melee]] | Brobocop |
| [[Brocketeer\|Brocketeer-Melee]] | The Brocketeer |
| [[Brochete\|Brochete-Melee]] | Brochete |
| [[Broden\|Broden-Melee]] | Broden |
| [[BroDredd\|BroDredd-Melee]] | Bro Dredd |
| [[Broffy\|Broffy-Melee]] | Broffy |
| [[BroHeart\|BroHeart-Melee]] | Bro Heart |
| [[BroLee\|BroLee-Melee]] | Bro Lee |
| [[Brominator\|Brominator-Melee]] | Brominator |
| [[Bronan\|Bronan-Melee]] | Bronan the Brobarian |
| [[BroniversalSoldier\|BroniversalSoldier-Melee]] | Broniversal Soldier |
| [[BurtBrommer\|BurtBrommer-Melee]] | Burt Brommer |
| [[CaseyBroback\|CaseyBroback-Melee]] | Casey Broback |
| [[CherryBroling\|CherryBroling-Melee]] | Cherry Broling |
| [[Desperabro\|Desperabro-Melee]] | Desperabro |
| [[DirtyBrory\|DirtyBrory-Melee]] | Dirty Brory |
| [[IndianaBrones\|IndianaBrones-Melee]] | Indiana Brones |
| [[LeeBroxmas\|LeeBroxmas-Melee]] | Lee Broxmas |
| [[SnakeBroskin\|SnakeBroskin-Melee]] | Snake Broskin |
| [[TankBro\|TankBro-Melee]] | Tank Bro |
| [[TheBrode\|TheBrode-Melee]] | The Brode |
| [[TheBrofessional\|TheBrofessional-Melee]] | The Brofessional |
| [[TheBrolander\|TheBrolander-Melee]] | The Brolander |
| [[Xebro\|Xebro-Melee]] | Xebro |
| [[KnifeMelee\|KnifeMelee-Melee]] | Rambro (shared base, used by many bros, extended by BroLee and LeeBroxmas) |
| [[KnifeThrowMelee\|KnifeThrowMelee-Melee]] | Brade (shared base, extended by TheBrode) |
| [[PistolWhipMelee\|PistolWhipMelee-Melee]] | Bro Hard (shared base, extended by BoondockBros) |
| [[PunchMelee\|PunchMelee-Melee]] | Bro Max (shared base, also used by MacBrover, Double Bro Seven and Xebro, extended by BurtBrommer, TheBrolander, BroHeart and DirtyBrory) |
| [[RoundhouseKickMelee\|RoundhouseKickMelee-Melee]] | Brodell Walker (shared base, also used by Colonel James Broddock) |
| [[SplitKickMelee\|SplitKickMelee-Melee]] | Time Bro (shared base, extended by BroniversalSoldier) |
