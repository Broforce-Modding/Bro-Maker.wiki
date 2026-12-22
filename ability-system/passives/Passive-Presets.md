> This page describes BroMaker 2.7.0, which isn't released yet.

You can attach any of the vanilla passive abilities to a custom bro, or a passive [[from another mod|Specials-&-Melees#presets-from-mods]]. The passives are The Brocketeer's jetpack, Mr. Anderbro's airdash, Bro Lee's airdash, Seth Brondle's hover, Snake Broskin's glider and Broden's teleport.

## Usage

Add an entry to your bro's `"passives"` array, with `"preset"` set to a name from the table below:

```json
{
  "passives": [
    {
      "preset": "Brocketeer"
    }
  ]
}
```

Passives use the same [[JSON format|Specials-&-Melees]] as specials and melees, and the animation fields every passive has are on [[Common Ability Options]].

If you list a passive more than once, it's attached once and the later entries are skipped with a warning. A mod's passive listed once by its bare name and once by its [[qualified name|Specials-&-Melees#presets-from-mods]] counts as listed twice.

## Abilities

| Preset | Source Bro | Conflicts with |
|--------|------------|----------------|
| [[Broden\|Broden-Passive]] | Broden | `SnakeBroskin` |
| [[Brocketeer\|Brocketeer-Passive]] | The Brocketeer | `SethBrondle`, `SnakeBroskin` |
| [[BroLee\|Airdash-Passive]] | Bro Lee | `MrAnderbro` |
| [[MrAnderbro\|Airdash-Passive]] | Mr. Anderbro | `BroLee` |
| [[SethBrondle\|SethBrondle-Passive]] | Seth Brondle | `SnakeBroskin`, `Brocketeer` |
| [[SnakeBroskin\|SnakeBroskin-Passive]] | Snake Broskin | `SethBrondle`, `Brocketeer`, `Broden` |

## Redundancy

If you attach a passive to its own source bro, BroMaker skips it and logs a warning, since that bro already has the behavior built in.

## Conflicts

Five pairs of passives conflict with each other. Snake Broskin's airplane glider conflicts with Seth Brondle's hover and with Broden's teleport, the Brocketeer's jetpack conflicts with both the hover and the glider, and Mr. Anderbro's airdash conflicts with Bro Lee's airdash. The jetpack and the hover both control the bro's vertical speed during the same jump, so if you hold jump while hovering the bro climbs with the hover sprite and jetpack flames. With the glider, the jetpack's thrust and the teleport's lift both push the bro up under the glider's own gravity, so a running jump with either one keeps climbing. If you list two conflicting passives, only the first one is attached and the second is skipped with a warning. To get around a conflict, add `"allowConflict": true` to the passive that would be skipped, which is the one listed later. The flag only keeps the passive it's set on:

```json
"passives": [
  {
    "preset": "SnakeBroskin"
  },
  {
    "preset": "SethBrondle",
    "allowConflict": true
  }
]
```

That forces the SethBrondle passive through the conflict check. Two conflicting passives running at once behave unpredictably, but the flag is there if you want to experiment.

A passive is also skipped with a warning when the base bro has a conflicting ability built in. That happens with the `Brocketeer` passive on a Seth Brondle bro, the `SethBrondle` passive on a Brocketeer bro, the `Brocketeer` and `Broden` passives on a Snake Broskin bro, the `SnakeBroskin` passive on a Brocketeer or Broden bro, and the `MrAnderbro` and `BroLee` passives on a Brocketeer bro. The airdashes are skipped there because a Brocketeer can only airdash downward, which is its own dive. Setting `"allowConflict": true` on the skipped passive overrides this too. Other combinations of a passive with a base bro's own ability aren't skipped.

A passive from another mod can [[declare its own conflicts|Creating-Custom-Abilities#passive-conflicts]] with BroMaker's passives or other mods' passives, and those conflicts work the same way.
